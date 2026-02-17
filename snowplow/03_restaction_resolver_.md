# Chapter 3: RESTAction Resolver

In the previous chapter, [Dynamic Kubernetes Client](02_dynamic_kubernetes_client_.md), we learned how Snowplow can fetch any resource that lives *inside* your Kubernetes cluster.

But what if the data you need lives **outside** the cluster? Or what if you need to chain multiple requests together, like getting a User ID first, and then using that ID to fetch their recent orders?

For this, we use the **RESTAction Resolver**.

## The Motivation: The Executive Assistant

Imagine you are an executive. You need a report. You don't just say "Get me file X." You say:
1.  "Call the HR department and get the employee ID for 'John'."
2.  "**Then**, use that ID to call the Finance department and get his payroll history."
3.  "Compile it into one document."

The **Dynamic Client** (Chapter 2) is good at "Get file X".
The **RESTAction Resolver** is the **Executive Assistant**. It can follow a list of instructions, wait for one task to finish before starting the next, and combine all the results.

## Use Case: Chained API Calls

Let's look at a concrete scenario. We want to display a user's profile and their repositories from GitHub.

1.  **Step A:** Call GitHub to get user details (`/users/krateoplatformops`).
2.  **Step B:** Use the data from Step A to get the repos (`/users/krateoplatformops/repos`).

We define this workflow in a Custom Resource called `RESTAction`.

```yaml
apiVersion: templates.krateo.io/v1alpha1
kind: RESTAction
metadata:
  name: github-profile
spec:
  api:
    - name: userProfile
      endpointRef: { name: github-api }
      path: /users/krateoplatformops
    - name: userRepos
      endpointRef: { name: github-api }
      path: /users/krateoplatformops/repos
      dependsOn: 
        name: userProfile # <--- This is the magic link!
```

Snowplow needs a way to read this list, figure out the order, execute the calls, and return the data. That is the job of the Resolver.

## Key Concepts

To understand the code, we need to grasp three concepts:

### 1. The Dependency Graph (Topological Sort)
In the example above, `userRepos` depends on `userProfile`. If we run them at the same time, it might fail. If we run `userRepos` first, it might fail.
The Resolver must mathematically calculate the correct order. This is called a **Topological Sort**. Think of it like putting on socks before shoes.

### 2. The Context (The Mixing Bowl)
As the Resolver executes steps, it needs a place to store results.
*   It runs Step A -> puts result in the Bowl.
*   It runs Step B -> looks in the Bowl for data from A, then adds its own result to the Bowl.

### 3. Result Aggregation
At the end, the Resolver takes the entire contents of the "Mixing Bowl" and saves it into the `status` field of the `RESTAction` resource.

## High-Level Logic

Here is the flow of the Resolver:

```mermaid
sequenceDiagram
    participant User
    participant Resolver
    participant Sorter as Topological Sorter
    participant API as External API
    participant Dict as Shared Memory

    User->>Resolver: Resolve(RESTAction)
    Resolver->>Sorter: Sort API steps by dependency
    Sorter-->>Resolver: Order: [Step A, Step B]
    
    loop For each Step
        Resolver->>API: HTTP Request (Step A)
        API-->>Resolver: JSON Result
        Resolver->>Dict: Save result under "Step A"
        
        Resolver->>API: HTTP Request (Step B)
        API-->>Resolver: JSON Result
        Resolver->>Dict: Save result under "Step B"
    end
    
    Resolver->>User: Return Combined Dictionary
```

## Internal Implementation

Let's dive into the code. The main entry point is `internal/resolvers/restactions/restactions.go`.

### 1. The Entry Point

The `Resolve` function takes the `RESTAction` object (the CRD) and orchestrates the process.

```go
// internal/resolvers/restactions/restactions.go

func Resolve(ctx context.Context, opts ResolveOptions) (*templates.RESTAction, error) {
    // 1. Call the internal API resolver logic
    dict := api.Resolve(ctx, api.ResolveOptions{
        Items:   opts.In.Spec.API, // The list of API steps
        Extras:  opts.Extras,      // Query params/inputs
        // ... other options
    })

    // 2. Convert the resulting map (dict) into JSON bytes
    raw, _ := json.Marshal(dict)

    // 3. Store the result in the object's Status
    opts.In.Status = &runtime.RawExtension{
        Raw: raw,
    }

    return opts.In, nil
}
```
*Explanation:* This function is the bridge. It delegates the hard work to `api.Resolve`, takes the result map (`dict`), and saves it into the Kubernetes object so the user can see it.

### 2. The Orchestrator

The heavy lifting happens in `internal/resolvers/restactions/api/resolve.go`.

First, it must figure out the execution order using **Topological Sort**.

```go
// internal/resolvers/restactions/api/resolve.go

func Resolve(ctx context.Context, opts ResolveOptions) map[string]any {
    // 1. Sort the list of APIs so dependencies run first
    names, err := topologicalSort(opts.Items)
    if err != nil {
        // Log error and return empty...
        return map[string]any{}
    }
    
    // 2. Prepare the "Mixing Bowl" (dict) with initial inputs
    dict := map[string]any{}
    if opts.Extras != nil {
        dict = maps.DeepCopyJSON(opts.Extras)
    }
```
*Explanation:* `topologicalSort` ensures we have a list like `["userProfile", "userRepos"]` even if the user wrote them in the wrong order in the YAML. `dict` is our shared memory.

### 3. The Execution Loop

Now we loop through the sorted names and execute them one by one.

```go
    // ... inside api.Resolve

    for _, id := range names {
        // Retrieve the API definition
        apiCall := apiMap[id]

        // Resolve the URL (e.g., turn "github-api" into "https://api.github.com")
        ep, _ := mapper.resolveOne(ctx, apiCall.EndpointRef)

        // Prepare the HTTP call options
        // We pass 'dict' so we can use variables from previous steps!
        tmp := createRequestOptions(log, apiCall, dict)

        // ... (continued below)
```
*Explanation:* For every step, we look up where to send the request (`mapper.resolveOne`). Crucially, we pass `dict` into `createRequestOptions`. This allows Step B to use variables like `${userProfile.id}` found in the results of Step A.

### 4. Performing the Request & Storing Results

Finally, we perform the HTTP request and save the output.

```go
        // ... inside the loop
        
        // Define how to handle the response
        call.ResponseHandler = jsonHandler(ctx, jsonHandlerOptions{
            key: id,    // Save result under the step name (e.g., "userProfile")
            out: dict,  // The shared memory map
        })

        // Execute the HTTP Request
        res := httpcall.Do(ctx, call)

        // Log success
        log.Info("api successfully resolved", slog.String("name", id))
    }
    
    return dict
}
```
*Explanation:* `httpcall.Do` sends the request. The `jsonHandler` is a helper that takes the JSON response from the server and merges it into our `dict` map.

### 5. Dependency Resolution (The Math)

You might be wondering how `topologicalSort` works. It's in `internal/resolvers/restactions/api/sort.go`.

It builds a graph where nodes are API steps and edges are dependencies.

```go
// internal/resolvers/restactions/api/sort.go

func topologicalSort(items []*templates.API) ([]string, error) {
    // 1. Build a dependency graph
    graph := make(map[string][]string)
    inDegree := make(map[string]int) // How many things does X depend on?

    for _, item := range items {
        if dep := item.DependsOn.Name; len(dep) > 0 {
            graph[dep] = append(graph[dep], item.Name)
            inDegree[item.Name]++
        }
    }
    
    // 2. Find items with NO dependencies (start points)
    // 3. Process them and unlock dependent items
    // ... (standard algorithm implementation)
}
```
*Explanation:* This algorithm ensures that if A depends on B, B is always in the list before A. If there is a cycle (A depends on B, B depends on A), it returns an error because that's impossible to solve.

## Conclusion

The **RESTAction Resolver** turns Snowplow into a powerful workflow engine.

1.  It reads a list of API steps.
2.  It sorts them so dependencies are respected.
3.  It executes them sequentially.
4.  It aggregates all data into a single result.

However, sometimes the data returned by an API is messy or huge. You might need to transform that data (e.g., rename fields, calculate totals) before giving it to the user.

For that, Snowplow integrates a powerful transformation tool called **JQ**.

[Next Chapter: JQ Transformation Engine](04_jq_transformation_engine_.md)

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)