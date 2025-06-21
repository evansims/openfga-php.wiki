**Relationship tuples are where the rubber meets the road.** They're the actual permissions in your system - they define who can do what to which resource.


<p><br /></p>

## Prerequisites

The examples in this guide assume you have the following setup:

```php
<?php

declare(strict_types=1);

use OpenFGA\Client;

$client = new Client(
    url: $_ENV['FGA_API_URL'] ?? 'http://localhost:8080',
);

$storeId = $_ENV['FGA_STORE_ID'];
$modelId = $_ENV['FGA_MODEL_ID'];
```


<p><br /></p>

## Granting Permissions

Use the `write` helper to give someone access:

<!-- ERROR: Snippet file not found: examples/snippets/tuples-basic.php:18-37 -->
```php
// Snippet file not found: tuples-basic.php:18-37
```


<p><br /></p>

## Removing Permissions

Use the `delete` helper to take away access:

<!-- ERROR: Snippet file not found: examples/snippets/tuples-basic.php:39-58 -->
```php
// Snippet file not found: tuples-basic.php:39-58
```


<p><br /></p>

## Bulk Operations

Use the `writes` helper to handle multiple permission changes in one transaction:

<!-- ERROR: Snippet file not found: examples/snippets/tuples-bulk.php:18-33 -->
```php
// Snippet file not found: tuples-bulk.php:18-33
```


<p><br /></p>

## Reading Existing Permissions

Use the `read` [helper](../Features-Helpers) to check what permissions exist:

<!-- ERROR: Snippet file not found: examples/snippets/tuples-reading.php:16-30 -->
```php
// Snippet file not found: tuples-reading.php:16-30
```

Alternatively, use the Client's `readTuples` method for more control:

<!-- ERROR: Snippet file not found: examples/snippets/tuples-reading.php:32-47 -->
```php
// Snippet file not found: tuples-reading.php:32-47
```

<!-- ERROR: Snippet file not found: examples/snippets/tuples-reading.php:49-66 -->
```php
// Snippet file not found: tuples-reading.php:49-66
```


<p><br /></p>

## Advanced Patterns

### Conditional Tuples

Use conditions to make permissions context-dependent:

<!-- ERROR: Snippet file not found: examples/snippets/tuples-conditions.php:21-44 -->
```php
// Snippet file not found: tuples-conditions.php:21-44
```


<br />

### Auditing Changes

Monitor permission changes over time for auditing:

<!-- ERROR: Snippet file not found: examples/snippets/tuples-auditing.php:16-38 -->
```php
// Snippet file not found: tuples-auditing.php:16-38
```


<br />

### Working with Groups

Use the `write` helper to grant permissions to groups instead of individual users:

<!-- ERROR: Snippet file not found: examples/snippets/tuples-groups.php:19-32 -->
```php
// Snippet file not found: tuples-groups.php:19-32
```

Now Anne can edit the technical specs because she's a member of the engineering team.

For checking permissions and querying relationships, see [Queries](Queries).


<p><br /></p>

## Error Handling with Tuples

The SDK has a powerful enum-based exception handling system that allows you to handle errors in a type-safe way.

<!-- ERROR: Snippet file not found: examples/snippets/tuples-error-handling.php:19-51 -->
```php
// Snippet file not found: tuples-error-handling.php:19-51
```


<br />

### Supporting Multiple Languages

The error messages from tuple operations will automatically use the language configured in your client:

<!-- ERROR: Snippet file not found: examples/snippets/tuples-multilang.php:20-32 -->
```php
// Snippet file not found: tuples-multilang.php:20-32
```


<p><br /></p>

## What's Next?

After writing tuples to grant permissions, you'll want to verify those permissions are working correctly. The [Queries](Queries) guide covers how to check permissions, list user access, and discover relationships using the tuples you've created.
