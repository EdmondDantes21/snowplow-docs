# Chapter 2: Dynamic Kubernetes Client

In the previous chapter, [Request Dispatcher & Handlers](01_request_dispatcher___handlers_.md), we learned how Snowplow receives HTTP requests and decides which part of the code should handle them.

Now we face a challenge. Snowplow is designed to work with **any** Kubernetes resource—even Custom Resource Definitions (CRDs) that might not have existed when Snowplow was compiled.

How do we write Go code to interact with a data type that we don't know about yet? We use the **Dynamic Kubernetes Client**.

## The Motivation: The Universal Remote

Standard Kubernetes clients in Go act like **specific TV remotes**.
*   To change a `Pod`, you import the `Pod` struct definition.
*   To change a `Service`, you import the `Service` struct definition.

If you try to control a device the code doesn't know about (like a custom `Widget`), the compiler complains. It doesn't have the "buttons" (struct fields) for it.

The **Dynamic Client** is like a **Universal Remote**.
*   It doesn't care if the device is a Pod, a Secret, or a custom Widget.
*   It doesn't use strict buttons (structs).
*   It treats everything as a generic bag of data (JSON/Map).

This allows Snowplow to serve as a universal gateway for your cluster.

## Key Concepts

Before looking at the code, we need to understand two concepts that make this work.

### 1. GVR (The Address)
To find a resource dynamically, we can't use Go types. We use coordinates called **GVR**:
*   **Group:** The family name (e.g., `apps`, `widgets.templates.krateo.io`).
*   **Version:** The generation (e.g., `v1`, `v1alpha1`).
*   **Resource:** The plural name of the object (e.g., `pods`, `widgets`).

### 2. Unstructured Data (The Payload)
Since we don't have a `struct Widget {}`, the Dynamic Client returns data as **Unstructured**.
Think of Unstructured data as a standard JSON object or a `Map` in programming:

```json
{
  "apiVersion": "widgets.../v1alpha1",
  "kind": "Widget",
  "metadata": { "name": "my-widget" },
  "spec": { "color": "blue" }
}
```

## Internal Implementation

The Dynamic Client implementation is located in `internal/dynamic/client.go`. It wraps the official Kubernetes `client-go/dynamic` package to make it easier to use.

### High-Level Flow

Here is what happens when Snowplow needs to fetch a resource dynamically:

```mermaid
sequenceDiagram
    participant Handler as Logic Handler
    participant Client as Dynamic Client Wrapper
    participant Mapper as REST Mapper
    participant K8s as Kubernetes API

    Handler->>Client: Get "my-widget" (Group: widgets..., Resource: widgets)
    Client->>Mapper: Where do "widgets" live?
    Mapper-->>Client: They are at /apis/widgets.../v1alpha1/widgets
    Client->>K8s: HTTP GET /apis/widgets.../v1alpha1/widgets/my-widget
    K8s-->>Client: Return JSON JSON Payload
    Client-->>Handler: Return Unstructured Object
```

### The Interface

We defined a simple interface to interact with the cluster. This looks very similar to standard Kubernetes clients, but note the input/output types.

```go
// internal/dynamic/client.go

type Client interface {
    // Note: It returns *unstructured.Unstructured, not a specific type like *Pod
    Get(ctx context.Context, name string, opts Options) (*unstructured.Unstructured, error)
    
    List(ctx context.Context, opts Options) (*unstructured.UnstructuredList, error)
    
    Create(ctx context.Context, obj *unstructured.Unstructured, opts Options) (*unstructured.Unstructured, error)
    
    Delete(ctx context.Context, name string, opts Options) error
    // ...
}
```

### The "Get" Implementation

Let's look at how the `Get` function works under the hood. It's surprisingly simple because it delegates the heavy lifting to the underlying library.

```go
// internal/dynamic/client.go

func (uc *unstructuredClient) Get(ctx context.Context, name string, opts Options) (*unstructured.Unstructured, error) {
    // 1. Prepare the interface for the specific resource (GVR)
    ri, err := uc.resourceInterfaceFor(opts)
    if err != nil {
        return nil, err
    }

    // 2. Perform the actual GET request
    return ri.Get(ctx, name, metav1.GetOptions{})
}
```

The magic happens in `resourceInterfaceFor`. This helper function figures out exactly which URL path to use based on the **GVR** (Group-Version-Resource) provided in `opts`.

```go
// internal/dynamic/client.go

func (uc *unstructuredClient) resourceInterfaceFor(opts Options) (dynamic.ResourceInterface, error) {
    // Identify the REST mapping (URL path) for the requested resource
    restMapping, err := uc.mapper.RESTMapping(opts.GVK.GroupKind(), opts.GVK.Version)
    if err != nil {
        return nil, err
    }

    // Return a client specifically configured for this URL
    return uc.dynamicClient.Resource(restMapping.Resource).Namespace(opts.Namespace), nil
}
```

*Explanation:* 
1. The **Mapper** (`uc.mapper`) acts like a phone book. We give it a name ("Widget"), and it gives us the connection details.
2. We then ask `uc.dynamicClient` to give us a "line" (`ResourceInterface`) specifically for talking to Widgets in a specific namespace.

## Real-World Usage

How is this actually used in Snowplow? Let's look at `internal/objects/get.go`. This is the code executed when the **Default Handler** (from Chapter 1) receives a request.

### Step 1: Parsing the Request
First, we need to convert the strings we got from the URL (like `apiVersion` and `resource`) into a format the client understands.

```go
// internal/objects/get.go

func Get(ctx context.Context, ref templatesv1.ObjectReference) (res Result) {
    // Parse the API Version string (e.g., "v1" or "apps/v1")
    gv, err := schema.ParseGroupVersion(ref.APIVersion)
    
    // Combine Group/Version with the Resource name (e.g., "pods")
    // This creates our GVR "Coordinates"
    res.GVR = gv.WithResource(ref.Resource)
    
    // ... (continued)
```

### Step 2: Creating the Client
Next, we create an instance of our dynamic client.

```go
    // ... (inside Get function)

    // Create the client using the user's config
    cli, err := dynamic.NewClient(rc)
    if err != nil {
        // Handle error...
        return
    }
```

### Step 3: Fetching the Object
Finally, we call `.Get()` passing the name and the GVR coordinates we calculated.

```go
    // ... (inside Get function)

    // Call the Dynamic Client
    uns, err := cli.Get(context.Background(), ref.Name, dynamic.Options{
        Namespace: ref.Namespace,
        GVR:       res.GVR, // Pass the coordinates
    })
    
    // Store the result (The Unstructured object)
    res.Unstructured = uns
    return
}
```

## Helper Utilities

Because generic maps (Unstructured data) can be annoying to work with (e.g., `obj["metadata"]["name"]`), Snowplow provides helper functions in `internal/dynamic/dynamic.go` to safely extract common fields.

```go
// internal/dynamic/dynamic.go

func GetNamespace(obj map[string]any) string {
    return getNestedString(obj, "metadata", "namespace")
}

func GetName(obj map[string]any) string {
    return getNestedString(obj, "metadata", "name")
}
```
These helpers prevent the code from crashing if a field is missing or isn't a string.

## Conclusion

You have now learned how Snowplow talks to the Kubernetes cluster.
*   **Dynamic Client:** Acts as a "Universal Remote" for any Kubernetes resource.
*   **GVR:** The coordinates used to locate resources without compiled types.
*   **Unstructured:** The generic data format (JSON/Map) returned by the client.

This ability to fetch *any* resource is powerful. But what happens if fetching the resource isn't enough? What if we need to perform a specific *action* defined inside that resource?

For that, we need to resolve specific actions.

[Next Chapter: RESTAction Resolver](03_restaction_resolver_.md)

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)