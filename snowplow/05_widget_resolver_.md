# Chapter 5: Widget Resolver

In the previous chapters, we built the foundation for fetching and processing data:
*   [RESTAction Resolver](03_restaction_resolver_.md) taught us how to fetch raw data from external APIs.
*   [JQ Transformation Engine](04_jq_transformation_engine_.md) taught us how to clean and shape that data.

Now, we are ready to build the **User Interface**. 

In Krateo, the UI is built using **Widgets**. A Widget is a Kubernetes resource that defines a visual card (like a chart, a list, or a status badge). However, a Widget definition is static. It says "Show the temperature here," but it doesn't know what the temperature *is*.

The **Widget Resolver** is the bridge. It takes the static definition, fetches the live data, and combines them into a final object ready for the frontend to display.

## The Motivation: The "Backend for Frontend"

Think of a **Static Widget** like a **Form Letter** (or a template):

> "Dear **[Name]**, your bank balance is **[Amount]**."

If you send this to the frontend, the user sees placeholders. Not very useful.

The **Widget Resolver** acts as the mail merge system. It:
1.  Looks up the **[Name]** and **[Amount]** (using **RESTActions**).
2.  Pastes them into the correct spots (using **JQ**).
3.  Delivers the final letter: *"Dear Alice, your bank balance is $500."*

In technical terms, the Widget Resolver acts as an Aggregator or a **Backend for Frontend (BFF)**. It centralizes all the complexity so the UI stays simple.

## Use Case: The Weather Card

Let's imagine we want to show a simple card with the current weather.

**1. The Static Widget (The Template)**
The developer writes a YAML file defining the widget. It has empty slots for data.

```yaml
kind: Widget
metadata:
  name: weather-card
spec:
  apiRef:
    name: weather-api # Reference to a RESTAction
  widgetDataTemplate:
    - forPath: .spec.title
      expression: .location.name
    - forPath: .spec.temperature
      expression: .current.temp_c
```

**2. The Data (From RESTAction)**
The API returns: `{ "location": { "name": "London" }, "current": { "temp_c": 15 } }`

**3. The Resolved Output**
The Resolver combines them. The frontend receives:
```json
{
  "spec": {
    "title": "London",
    "temperature": 15
  }
}
```

## High-Level Flow

Here is how the Resolver assembles the data:

```mermaid
sequenceDiagram
    participant User
    participant WR as Widget Resolver
    participant RA as RESTAction Resolver
    participant JQ as JQ Engine

    User->>WR: Resolve(Widget)
    
    note over WR: Step 1: Fetch Data
    WR->>RA: Execute "weather-api"
    RA-->>WR: Return { "temp": 15, "city": "London" }

    note over WR: Step 2: Map Data
    WR->>JQ: Run ".current.temp_c" on Data
    JQ-->>WR: Result: 15
    WR->>WR: Inject 15 into ".spec.temperature"

    note over WR: Step 3: Finalize
    WR-->>User: Return Fully Populated Widget
```

## Internal Implementation

The logic resides in `internal/resolvers/widgets/resolve.go`. The process is broken down into three main phases.

### Phase 1: Fetching the Data (`apiRef`)

First, the widget tells us *where* to get the data via the `apiRef` field. The resolver looks for a `RESTAction` with that name and executes it.

```go
// internal/resolvers/widgets/resolve.go

func resolveApiRef(ctx context.Context, opts ResolveOptions) (map[string]any, error) {
    // 1. Read the 'apiRef' field from the Widget YAML
    apiRef, err := GetApiRef(opts.In.Object)
    
    // 2. Call the RESTAction Resolver (Chapter 3)
    // This fetches the actual data from the external API
    return apiref.Resolve(ctx, apiref.ResolveOptions{
        ApiRef:  apiRef,
        // ... options
    })
}
```
*Explanation:* This function delegates the hard work of HTTP requests to the [RESTAction Resolver](03_restaction_resolver_.md). It returns a `map[string]any` containing the raw data (our "Data Source").

### Phase 2: Mapping Data to Fields (`widgetData`)

Now we have the raw data, but it's not in the right format. We need to map it into the widget's structure. We use the `widgetDataTemplate` list to do this.

```go
// internal/resolvers/widgets/resolve.go

func resolveWidgetData(ctx context.Context, obj *Widget, ds map[string]any) (map[string]any, error) {
    // 1. Get the list of mapping instructions
    wdt, _ := GetWidgetDataTemplate(obj.Object)

    // 2. Calculate values using JQ (Chapter 4)
    evals, _ := widgetdatatemplate.Resolve(ctx, widgetdatatemplate.ResolveOptions{
        Items:      wdt,
        DataSource: ds, // The raw data from Phase 1
    })

    // ... (continued below)
```

The `evals` variable now holds a list of calculated values (e.g., `Path: .spec.temperature`, `Value: 15`). The next step is to actually insert them into the object.

```go
    // ... inside resolveWidgetData
    
    // 3. Loop through results and inject them into the Widget
    src := GetWidgetData(obj.Object) // Current widget data
    
    for _, el := range evals {
        // Parse the target path (e.g., "spec", "temperature")
        fields := maps.ParsePath(el.Path)
        
        // Set the value inside the map
        maps.SetNestedValue(src, fields, el.Value)
    }

    return src, nil
}
```
*Explanation:* We iterate through every calculation result. `SetNestedValue` is a helper that safely writes data into a complex JSON structure, creating sub-objects if they don't exist.

### Phase 3: Calculating Resource Actions (`resourcesRefs`)

Sometimes, a Widget isn't just for looking; it's for acting. For example, a list of "Pods" might allow you to "Delete" a pod.

The Widget definition can include `resourcesRefs`. These are templates that resolve to other Kubernetes objects related to this widget.

```go
// internal/resolvers/widgets/resolve.go

func resolveResourceRefs(ctx context.Context, obj *Widget, ds map[string]any) ([]v1.ResourceRefResult, error) {
    // 1. Get static references
    all := []v1.ResourceRef{}
    resrefs, _ := GetResourcesRefs(obj.Object)
    all = append(all, resrefs...)

    // 2. Resolve dynamic references using JQ
    // (e.g., Generate a link for every item in a list)
    resrefstpl, _ := GetResourcesRefsTemplate(obj.Object)
    
    // ... resolve templates and append to 'all'
    
    return resourcesrefs.Resolve(ctx, all)
}
```
*Explanation:* This builds a list of "Allowed Actions" or "Related Links". It tells the frontend: "If the user clicks this row, here is the Kubernetes resource they are interacting with."

### The Main Orchestrator

Finally, the `Resolve` function ties it all together.

```go
// internal/resolvers/widgets/resolve.go

func Resolve(ctx context.Context, opts ResolveOptions) (*Widget, error) {
    // 1. Fetch Data (Phase 1)
    ds, err := resolveApiRef(ctx, opts)

    // 2. Map Data to Widget fields (Phase 2)
    widgetData, err := resolveWidgetData(ctx, opts.In, ds)
    
    // 3. Save the result into the object's Status
    maps.SetNestedField(opts.In.Object, widgetData, "status", "widgetData")

    // 4. Resolve Actions (Phase 3)
    // ... resolveResourceRefs ...

    return opts.In, nil
}
```

## Conclusion

The **Widget Resolver** is the assembly line of Snowplow.
1.  It pulls raw materials (Data via **RESTAction**).
2.  It shapes them (Transformation via **JQ**).
3.  It packages them into a format the UI understands (**Widget Data**).

At this point, we have a fully populated Widget. But wait—just because we *can* show data, *should* we? Does the user have permission to see this widget? Does the user have permission to click that "Delete" button we calculated in Phase 3?

For that, we need to enforce security.

[Next Chapter: Resource Access Control (RBAC)](06_resource_access_control__rbac__.md)

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)