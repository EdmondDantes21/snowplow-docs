# Chapter 4: JQ Transformation Engine

In the previous chapter, [RESTAction Resolver](03_restaction_resolver_.md), we learned how to fetch data from external APIs (like GitHub or generic HTTP services) and aggregate it into a "Mixing Bowl" (context).

However, raw data from APIs is often messy. It might have 100 fields when you only need 2, or the dates might be in the wrong format.

To solve this, Snowplow integrates **JQ**, a powerful lightweight query language for JSON. It acts as the "Transformation Engine" allowing you to slice, dice, and reshape data on the fly.

## The Motivation: The Universal Translator

Imagine you are a chef.
*   **Dynamic Client** and **RESTAction Resolver** are your **Shoppers**. They go out and bring back bags of groceries (Raw Data).
*   However, you cannot put a raw, unpeeled potato directly on the dinner plate.
*   **JQ** is your **Prep Station**. It peels, chops, and arranges the ingredients so they are ready to be served.

Without JQ, Snowplow would just pass massive, ugly blobs of JSON to the user. With JQ, we can pick exactly what we want.

## Use Case: Cleaning up a Profile

Let's say our **RESTAction** fetched a GitHub profile. The raw JSON from GitHub is huge:

```json
{
  "login": "octocat",
  "id": 1,
  "node_id": "MDQ6VXNlcjE=",
  "avatar_url": "https://github.com/images/error/octocat_happy.gif",
  "gravatar_id": "",
  "url": "https://api.github.com/users/octocat",
  "...": "hundreds of other fields..."
}
```

We don't want to show all that complexity to the user. We just want a simple object.

**The JQ Query:**
```jq
{ name: .login, image: .avatar_url }
```

**The Transformation Result:**
```json
{
  "name": "octocat",
  "image": "https://github.com/images/error/octocat_happy.gif"
}
```

Snowplow uses this logic everywhere: in templates, in API calls, and in Widget definitions.

## Key Concepts

To understand how Snowplow uses JQ, we need to understand three simple concepts.

### 1. The Query
This is the instruction string. In Snowplow, if a string starts with `${` and ends with `}`, it is treated as a JQ query.
*   Example: `${ .metadata.name }` means "Look at the input and give me the name."

### 2. The Context (Input)
This is the data the query runs against. In the previous chapters, we talked about the "Mixing Bowl" (the dictionary of results). That entire dictionary is the input for JQ.

### 3. The Iterator
Sometimes, you have a list of items (e.g., 5 repositories) and you want to do something for *each* of them. Snowplow uses JQ to split a list into individual items so the code can loop over them.

## Internal Implementation

How does Snowplow actually run these queries? Let's look at the implementation.

### High-Level Flow

Snowplow uses a library (`github.com/itchyny/gojq`) to run JQ directly inside the Go code, without needing to install the command-line tool.

```mermaid
sequenceDiagram
    participant User
    participant Handler as API Handler
    participant JQ as JQ Engine
    participant Loader as Module Loader

    User->>Handler: POST /jq (Query + Data)
    Handler->>Loader: Load custom modules (optional)
    Handler->>JQ: Eval(Query, Data)
    JQ-->>Handler: Result (New JSON)
    Handler-->>User: Return Formatted JSON
```

### 1. The JQ Debug Endpoint

Snowplow includes a handy endpoint `POST /jq` located in `internal/handlers/jq.go`. This allows developers to test their queries against data to see if they work.

```go
// internal/handlers/jq.go

func JQ() http.HandlerFunc {
    return func(wri http.ResponseWriter, req *http.Request) {
        // 1. Decode the incoming JSON (Query + Data)
        in := &jqin{}
        json.NewDecoder(req.Body).Decode(in)

        // 2. Evaluate the JQ Query
        res, err := jqutil.Eval(req.Context(), jqutil.EvalOptions{
            Query:        in.Query,
            Data:         in.Data,
            ModuleLoader: jqsupport.ModuleLoader(),
        })

        // 3. Send back the result
        json.NewEncoder(wri).Encode(&res)
    }
}
```

*Explanation:* This handler acts like a calculator. You send `query` and `data`, and it calculates the result using `jqutil.Eval`.

### 2. The Embedded Helper (`evalJQ`)

Most of the time, JQ isn't called via the API. It is called internally when resolving templates. This logic is found in `internal/resolvers/restactions/api/setup.go`.

```go
// internal/resolvers/restactions/api/setup.go

func evalJQ(q string, ds any) string {
    // 1. Check if the string looks like a query (starts with ${)
    q, ok := jqutil.MaybeQuery(q)
    if !ok {
        return q // It's just a normal string, return as is.
    }

    // 2. It is a query! Run it against the dataset (ds)
    out, err := jqutil.Eval(context.TODO(), jqutil.EvalOptions{
            Query:   q,
            Unquote: true,
            Data:    ds,
            // ...
        })

    // 3. Return the calculated string
    return out
}
```

*Explanation:* 
1. `jqutil.MaybeQuery` checks: Does this string look like `${ .some.value }`? 
2. If yes, it strips the `${ }` and runs the inner part as JQ code.
3. If no, it just returns the string (e.g., "static-value").

### 3. Iterating Over Lists

One of the most powerful features is using JQ to loop. This is used when a RESTAction needs to make a dynamic number of calls. This is also in `internal/resolvers/restactions/api/setup.go`.

```go
// internal/resolvers/restactions/api/setup.go

func createRequestOptions(log *slog.Logger, in *templates.API, dict map[string]any) []httpcall.RequestOptions {
    // Get the iterator query (e.g., ".items[]")
    it := ptr.Deref(in.DependsOn.Iterator, "")

    // Define what to do for EACH item found
    action := func(item any) error {
        // Create a request using this specific item
        el := createRequestOption(in, item) 
        all = append(all, el)
        return nil
    }

    // Run the loop
    jqutil.ForEach(context.TODO(), jqutil.EvalOptions{
        Query: it, 
        Data: dict,
    }, action)
    
    return all
}
```

*Explanation:*
1. The user provides an iterator query (e.g., `.github.repos[]`).
2. `jqutil.ForEach` runs that query. It expects a list.
3. For every item in that list, it calls the `action` function.
4. This allows Snowplow to dynamically generate 10 API calls if the JQ query returns 10 items.

### 4. Custom Modules

Finally, specialized environments often need reusable functions. `internal/support/jq/modules.go` allows loading `.jq` files from the filesystem.

```go
// internal/support/jq/modules.go

func ModuleLoader() gojq.ModuleLoader {
    // Check if the environment variable is set
    basePath, ok := os.LookupEnv("JQ_MODULES_PATH")
    
    // Create a loader that reads files from that directory
    return jqutil.DirModuleLoader(basePath)
}
```

*Explanation:* If you set `JQ_MODULES_PATH`, you can write a file `utils.jq` and import it in your queries inside Snowplow templates.

## Conclusion

You now understand the **JQ Transformation Engine**.

1.  **It cleans data:** Turning massive API responses into clean JSON.
2.  **It creates dynamic logic:** Interpolating values (`${ .id }`) into strings.
3.  **It powers loops:** Iterating over lists to perform bulk actions.

This engine is the "glue" that holds the data pipeline together.

Now that we have fetched data (RESTActions) and cleaned it (JQ), we are ready to present it to the user. How do we define what the user actually *sees*?

[Next Chapter: Widget Resolver](05_widget_resolver_.md)

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)