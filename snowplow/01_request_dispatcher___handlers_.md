# Chapter 1: Request Dispatcher & Handlers

Welcome to the **Snowplow** project! 

In this first chapter, we are going to explore the front door of our application. Before we dive into complex logic like Kubernetes clients or JQ transformations, we need to understand how Snowplow receives a request and decides who should handle it.

We call this mechanism the **Request Dispatcher**.

## The Motivation: The Grand Hotel Receptionist

Imagine Snowplow is a Grand Hotel. Guests (HTTP requests) arrive constantly. 
*   Some guests want to check into a room (Standard API calls).
*   Some guests are here for a specific conference (Widget requests).
*   Some guests need the maintenance crew (RESTAction requests).

If every guest just wandered around the hallways looking for what they needed, it would be chaos. Instead, we have a **Receptionist (The Dispatcher)** at the front desk.

1.  The guest arrives.
2.  The receptionist asks: *"What is the nature of your visit?"* (Checks Query Parameters).
3.  The receptionist points them to the correct elevator (Routes the request).

In Snowplow, this ensures that a request for a "Widget" goes to the code that knows how to build Widgets, while a generic request just gets passed along to the default processor.

## Use Case: Routing by Resource

Let's look at a concrete example. Snowplow exposes a single main endpoint: `/call`. 

However, the behavior changes completely based on the **Query Parameters** you provide.

**Scenario A: Fetching a Widget**
```http
GET /call?apiVersion=widgets.templates.krateo.io/v1alpha1&resource=widgets
```
*   **Intent:** The user wants a UI element (Widget).
*   **Action:** The Dispatcher sees `resource=widgets` and the `widgets...` group. It routes this to the **Widget Handler**.

**Scenario B: Listing Pods (Generic Call)**
```http
GET /call?apiVersion=v1&resource=pods
```
*   **Intent:** The user just wants to talk to Kubernetes standard APIs.
*   **Action:** The Dispatcher sees `resource=pods`. It doesn't have a special handler for "pods", so it passes it to the **Default Handler**.

## High-Level Logic

The system is designed as a "Middleware" or a Proxy. It sits in front of the application's core logic.

Here is what happens when a request hits the server:

```mermaid
sequenceDiagram
    participant User
    participant Dispatcher as Request Dispatcher
    participant WidgetH as Widget Handler
    participant RESTH as RESTAction Handler
    participant DefaultH as Default Call Handler

    User->>Dispatcher: GET /call?resource=...
    Dispatcher->>Dispatcher: Check Query Params (apiVersion, resource)
    
    alt is Widget Resource
        Dispatcher->>WidgetH: Forward Request
        WidgetH-->>User: Return Widget JSON
    else is RESTAction Resource
        Dispatcher->>RESTH: Forward Request
        RESTH-->>User: Return Action Result
    else Unknown/Generic Resource
        Dispatcher->>DefaultH: Forward Request
        DefaultH-->>User: Return Kubernetes Data
    end
```

## Internal Implementation

Let's look at the code that makes this happen. The logic is split into three main parts:
1.  **The Dispatcher Middleware:** Catches the request.
2.  **The Handler Map:** A list of "VIP" resources that need special attention.
3.  **The Default Handler:** The fallback for everything else.

### 1. The Dispatcher Middleware

Located in `internal/handlers/proxy.go`, this function wraps the standard handler. It acts like a filter.

```go
// Dispatcher returns a middleware that routes requests based on query params
func Dispatcher(handlers map[string]http.Handler) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(wri http.ResponseWriter, req *http.Request) {
            // Only intercept GET requests for routing
            if req.Method != http.MethodGet {
                next.ServeHTTP(wri, req)
                return
            }
            // ... (continued below)
```

First, we ensure we only look at `GET` requests for this specific routing logic. If it's not a GET, we just pass it to `next` (the default handler).

Next, we extract the "ID cards" of the request: `apiVersion` and `resource`.

```go
            // inside Dispatcher function...
            api := req.URL.Query().Get("apiVersion")
            res := req.URL.Query().Get("resource")

            // Parse the Group (e.g., "widgets.templates.krateo.io")
            gv, _ := schema.ParseGroupVersion(api)
            
            // The routing key is usually the API Group
            key := gv.Group
```

Now comes the decision moment. Do we have a special handler for this key?

```go
            // Check if a special handler exists for this key
            h, ok := handlers[key]
            
            if !ok {
                // No special handler found? Go to Default (next)
                next.ServeHTTP(wri, req)
            } else {
                // Found one! Let the special handler take over.
                h.ServeHTTP(wri, req)
            }
        })
    }
}
```
*Explanation:* If `handlers[key]` exists, we execute `h.ServeHTTP`. The request stops here and doesn't go to the default handler.

### 2. The Handler Map

Where does that `handlers` map come from? It's defined in `internal/handlers/dispatchers/dispatchers.go`. This is our directory of special services.

```go
package dispatchers

import "net/http"

func All() map[string]http.Handler {
    return map[string]http.Handler{
        // If the group is restactions..., use the RESTAction handler
        "restactions.templates.krateo.io": RESTAction(),
        
        // If the group is widgets..., use the Widgets handler
        "widgets.templates.krateo.io":     Widgets(),
    }
}
```

This map tells the dispatcher: "If you see a request for `widgets.templates.krateo.io`, don't treat it like a normal Kubernetes object. Send it to the specialized Widget logic."

### 3. The Specialized Handlers

If the Dispatcher routes a request to `Widgets()`, it lands in `internal/handlers/dispatchers/widgets.go`. 

This handler doesn't just return raw data; it performs complex logic to "resolve" the widget.

```go
func (r *widgetsHandler) ServeHTTP(wri http.ResponseWriter, req *http.Request) {
    // 1. Parse extra options from the request
    extras, _ := util.ParseExtras(req)

    // 2. Fetch the raw object definition from the cluster
    got := fetchObject(req)

    // 3. Call the specialized Resolver logic
    // (We will cover this in Chapter 5!)
    res, err := widgets.Resolve(ctx, widgets.ResolveOptions{
        In:      got.Unstructured,
        Extras:  extras,
        // ...
    })
    
    // 4. Send the result back as JSON
    json.NewEncoder(wri).Encode(res)
}
```

*Note:* The actual logic of *how* a widget is resolved is deep, involving templates and data fetching. We will cover that in [Widget Resolver](05_widget_resolver_.md).

### 4. The Default Handler (The Generic Call)

If the Dispatcher finds no match in the map, it calls `next.ServeHTTP`. In our setup, this corresponds to the `Call()` function in `internal/handlers/call.go`.

This generic handler acts as a proxy. It prepares a request to be sent directly to the Kubernetes API.

```go
func (r *callHandler) ServeHTTP(wri http.ResponseWriter, req *http.Request) {
    // Validate inputs (apiVersion, namespace, name, etc.)
    opts, err := r.validateRequest(req)
    
    // Build the URL to talk to the Kubernetes API
    uri, _ := buildURIPath(opts)

    // Perform the request to the backend (Dynamic Client)
    rt := request.Do(req.Context(), callOptions{
        RequestInfo: request.RequestInfo{ Path: uri },
        // ...
    })
    
    // Return the raw Kubernetes response
    response.Encode(wri, rt)
}
```

This default handler relies heavily on the **Dynamic Kubernetes Client**, which is the topic of our next chapter.

## Conclusion

You've just learned how Snowplow acts as a smart traffic controller!

1.  **Request Dispatcher:** Intercepts traffic at `/call`.
2.  **Routing Logic:** Inspects `apiVersion` and `resource`.
3.  **Handlers:** 
    *   **Specialized:** For Widgets and RESTActions.
    *   **Generic:** For standard Kubernetes resources.

Now that we know how requests are routed, we need to understand the tool Snowplow uses to actually talk to the Kubernetes cluster when those requests need data.

[Next Chapter: Dynamic Kubernetes Client](02_dynamic_kubernetes_client_.md)

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)