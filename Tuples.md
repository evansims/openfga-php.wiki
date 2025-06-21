**Relationship tuples are where the rubber meets the road.** They're the actual permissions in your system - they define who can do what to which resource.


<p><br /></p>

## Prerequisites

The examples in this guide assume you have the following setup:

<!-- ERROR: Snippet file not found: examples/snippets/ -->
```
// Snippet file not found: 
```


<p><br /></p>

## Granting Permissions

Use the `write` helper to give someone access:

<!-- ERROR: Snippet file not found: examples/snippets/ -->
```
// Snippet file not found: 
```


<p><br /></p>

## Removing Permissions

Use the `delete` helper to take away access:

<!-- ERROR: Snippet file not found: examples/snippets/ -->
```
// Snippet file not found: 
```


<p><br /></p>

## Bulk Operations

Use the `writes` helper to handle multiple permission changes in one transaction:

<!-- ERROR: Snippet file not found: examples/snippets/ -->
```
// Snippet file not found: 
```


<p><br /></p>

## Reading Existing Permissions

Use the `read` [helper](../Features-Helpers) to check what permissions exist:

<!-- ERROR: Snippet file not found: examples/snippets/ -->
```
// Snippet file not found: 
```

Alternatively, use the Client's `readTuples` method for more control:

<!-- ERROR: Snippet file not found: examples/snippets/ -->
```
// Snippet file not found: 
```

<!-- ERROR: Snippet file not found: examples/snippets/ -->
```
// Snippet file not found: 
```


<p><br /></p>

## Advanced Patterns

### Conditional Tuples

Use conditions to make permissions context-dependent:

<!-- ERROR: Snippet file not found: examples/snippets/ -->
```
// Snippet file not found: 
```


<br />

### Auditing Changes

Monitor permission changes over time for auditing:

<!-- ERROR: Snippet file not found: examples/snippets/ -->
```
// Snippet file not found: 
```


<br />

### Working with Groups

Use the `write` helper to grant permissions to groups instead of individual users:

<!-- ERROR: Snippet file not found: examples/snippets/ -->
```
// Snippet file not found: 
```

Now Anne can edit the technical specs because she's a member of the engineering team.

For checking permissions and querying relationships, see [Queries](Queries).


<p><br /></p>

## Error Handling with Tuples

The SDK has a powerful enum-based exception handling system that allows you to handle errors in a type-safe way.

<!-- ERROR: Snippet file not found: examples/snippets/ -->
```
// Snippet file not found: 
```


<br />

### Supporting Multiple Languages

The error messages from tuple operations will automatically use the language configured in your client:

<!-- ERROR: Snippet file not found: examples/snippets/ -->
```
// Snippet file not found: 
```


<p><br /></p>

## What's Next?

After writing tuples to grant permissions, you'll want to verify those permissions are working correctly. The [Queries](Queries) guide covers how to check permissions, list user access, and discover relationships using the tuples you've created.
