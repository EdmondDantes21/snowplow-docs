# Chapter 6: Resource Access Control (RBAC)

In the previous chapter, [Widget Resolver](05_widget_resolver_.md), we learned how to build rich UI elements (Widgets) by fetching data and resolving templates. We ended up with a Widget that might contain buttons like "Delete Pod" or "Restart Service".

But here lies a danger. 

Just because a template *defines* a "Delete" button, it doesn't mean the user viewing the dashboard *should be allowed* to press it. You don't want an intern accidentally deleting the production database just because the button was there!

In this chapter, we will implement **Resource Access Control (RBAC)** to secure our Widgets.

## The Motivation: The Bouncer

Imagine your application is a VIP Nightclub.
*   **The Widget:** This is the menu of services available (Drinks, VIP Room, DJ Booth).
*   **The User:** The guest trying to order a service.
*   **The Problem:** If a regular guest asks to enter the DJ Booth, we need to say "No".

Snowplow needs a **Bouncer**. Before it sends the Widget data to the frontend, it needs to check every possible action (link/button) inside that widget and ask: *"Is this specific user allowed to do this?"*

If the answer is **No**, we simply tell the frontend: `allowed: false`. The frontend can then disable or hide that button.

## The Mechanism: "Mother, May I?"

Kubernetes has a built-in mechanism for this called **SelfSubjectAccessReview**. It is essentially a formal way of playing the children's game "Mother, May I?".

1.  **Snowplow asks Kubernetes:** *"Can the user 'john' perform the verb 'delete' on the resource 'pods'?"*
2.  **Kubernetes checks its RBAC policies.**
3.  **Kubernetes replies:** `Allowed: true` or `Allowed: false`.

We don't need to write our own permission logic. We just leverage the cluster's existing security.

## Use Case: The "Delete" Button

Let's say we have a Widget displaying a list of **Pods**. The widget template defines an action to delete a pod.

**The Input (Widget Template):**
```yaml
resourcesRefs:
  - name: my-pod
    resource: pods
    verb: delete
```

**The Process:**
Snowplow checks the user's permission for `delete pods`.

**The Output (JSON to Frontend):**
```json
{
  "id": "action-1",
  "verb": "delete",
  "allowed": false  // <--- The Magic Flag
}
```
Because `allowed` is false, the frontend renders a greyed-out button.

## High-Level Flow

Here is how Snowplow determines if an action is allowed:

```mermaid
sequenceDiagram
    participant User
    participant WR as Widget Resolver
    participant RBAC as RBAC Checker
    participant K8s as Kubernetes API

    User->>WR: Get Widget
    WR->>WR: Calculate "Delete Pod" Action
    
    WR->>RBAC: UserCan(verb="delete", resource="pods")?
    RBAC->>K8s: POST SelfSubjectAccessReview
    K8s-->>RBAC: { allowed: true }
    
    RBAC-->>WR: True
    WR-->>User: Return Widget (allowed: true)
```

## Internal Implementation

The implementation is split into two parts: the **Checker** (the bouncer) and the **Integrator** (the widget logic using the bouncer).

### 1. The RBAC Checker

The core logic lives in `internal/rbac/rbac.go`. Its job is to construct the "Mother, May I?" request.

#### Step A: Prepare the Request
We define a struct that represents the question we want to ask Kubernetes.

```go
// internal/rbac/rbac.go

// We create a "SelfSubjectAccessReview" object
selfCheck := authv1.SelfSubjectAccessReview{
    Spec: authv1.SelfSubjectAccessReviewSpec{
        ResourceAttributes: &authv1.ResourceAttributes{
            Group:     opts.GroupResource.Group,    // e.g., "" (core)
            Resource:  opts.GroupResource.Resource, // e.g., "pods"
            Namespace: opts.Namespace,              // e.g., "default"
            Verb:      opts.Verb,                   // e.g., "delete"
        },
    },
}
```
*Explanation:* This object doesn't change anything in the cluster. It is purely a query. We are asking: "If I *tried* to do this, would you let me?"

#### Step B: Send the Request
We send this object to the Kubernetes API using the user's credentials.

```go
// internal/rbac/rbac.go

// Send the check to the API
resp, err := clientset.AuthorizationV1().SelfSubjectAccessReviews().
    Create(context.TODO(), &selfCheck, metav1.CreateOptions{})

if err != nil {
    // If we can't check, assume it's forbidden for safety
    return false
}

// Return the verdict
return resp.Status.Allowed
```
*Explanation:* `resp.Status.Allowed` is a simple boolean (`true`/`false`). This is the only thing we care about.

### 2. The Integration (Widget Resolver)

Now, let's see how this is used inside the Widget Resolver. This happens in `internal/resolvers/widgets/resourcesrefs/resolve.go`.

When resolving the list of actions (`resourcesRefs`) for a widget, we loop through every definition.

#### Step A: Map the Verb
Sometimes a template asks for a complex action, but in Kubernetes terms, it maps to a standard HTTP verb.

```go
// internal/resolvers/widgets/resourcesrefs/resolve.go

// Loop through the requested verbs (e.g., "delete")
for _, verb := range verbs {
    
    // Create the result object
    el := templatesv1.ResourceRefResult{
        ID:   in.ID,
        Verb: kubeToREST[verb], // Map "delete" to HTTP "DELETE"
    }

    // ... (Check permission in next step)
}
```

#### Step B: Call the RBAC Checker
Inside the loop, we call the `UserCan` function we defined earlier.

```go
    // ... inside the loop

    // Ask: Can the user perform this verb on this resource?
    el.Allowed = rbac.UserCan(ctx, rbac.UserCanOptions{
        Verb:          verb,
        GroupResource: gvr.GroupResource(),
        Namespace:     in.Namespace,
    })

    // Log a warning if it's not allowed (helpful for debugging)
    if !el.Allowed {
        log.Warn("resource ref action not allowed", slog.String("verb", verb))
    }
```
*Explanation:* We populate the `.Allowed` field. This boolean is what eventually gets sent to the frontend JSON.

#### Step C: Build the Payload
If the user *is* allowed, we calculate the URL path they need to call to execute the action.

```go
    // ... inside the loop

    // Calculate the API path (e.g. /call?resource=pods&name=my-pod...)
    el.Path = buildPath(gvr, in)

    // Add to the list of results
    all = append(all, el)
```

## Why This Matters

This architecture is powerful because it keeps the frontend "dumb" and the backend secure.

1.  **Security is Centralized:** We don't write `if user == "admin"` statements. We rely on Kubernetes' battle-tested RBAC system.
2.  **Dynamic UI:** The UI adapts automatically. If you give a user more permissions in Kubernetes, the buttons in Snowplow simply "light up" (become enabled) the next time they refresh.
3.  **No Secrets:** We aren't leaking sensitive administrative URLs to users who shouldn't see them.

## Conclusion

You have now added a crucial security layer to your application. 
*   **RBAC Checker:** Asks Kubernetes if an action is permitted.
*   **Widget Integration:** Marks specific buttons as `allowed: true/false`.

We have covered how to dispatch requests, fetch data, transform it, resolve widgets, and secure them.

However, all these Custom Resources (Widgets, RESTActions) rely on a specific structure (YAML schema). How do we ensure that the YAML the developer writes is valid and follows the rules?

[Next Chapter: CRD Schema Validator](07_crd_schema_validator_.md)

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)