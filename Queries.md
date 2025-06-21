**Queries are how your application enforces access control.** With an [authorization model](Models) and [relationship tuples](Tuples) in place, it's time to put them to use.


<p><br /></p>

## Prerequisites

Before diving into the examples, make sure you have the necessary setup:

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

## Queries

Queries let you ask OpenFGA about permissions. There are four types:

- **Check permissions**<br />
  "Can Alice edit this document?"
- **List accessible objects**<br />
  "What documents can Alice edit?"
- **Find users with permission**<br />
  "Who can edit this document?"
- **Expand relationships**<br />
  "How does Alice have edit access?"


<br />

### Check permissions

This is the query your application will make most often. Use the `allowed` [helper](../Features-Helpers) to check permissions and return a boolean value:

<!-- ERROR: Snippet file not found: examples/snippets/queries-check.php:16-32 -->
```php
// Snippet file not found: queries-check.php:16-32
```

> The `allowed` helper wraps the Client `check` method, and is intended for situations where graceful degradation is preferred over exception handling. It will silently ignore errors and return `false` if the request fails.

<details>
<summary>Use the Client <code>check</code> method if you need more control over the operation…</summary>

<!-- ERROR: Snippet file not found: examples/snippets/queries-check.php:34-52 -->
```php
// Snippet file not found: queries-check.php:34-52
```

</details>


<br />

#### Check multiple permissions at once

Use the `checks` helper to check multiple permissions at once:

<!-- ERROR: Snippet file not found: examples/snippets/queries-batch-check.php:16-48 -->
```php
// Snippet file not found: queries-batch-check.php:16-48
```

> The `checks` helper wraps the Client `batchCheck` method, and is intended for situations where graceful degradation is preferred over exception handling. It will silently ignore errors.

<details>
<summary>Use the Client <code>batchCheck</code> method directly if you need more control over the operation…</summary>

<!-- ERROR: Snippet file not found: examples/snippets/queries-batch-check.php:51-90 -->
```php
// Snippet file not found: queries-batch-check.php:51-90
```

</details>


<br />

### List accessible objects

Use the `objects` helper to retrieve a list of objects a user can access.

<!-- ERROR: Snippet file not found: examples/snippets/queries-list-objects.php:16-32 -->
```php
// Snippet file not found: queries-list-objects.php:16-32
```

> The `objects` helper wraps the Client `streamedListObjects` method and is intended for situations where graceful degradation is preferred over exception handling. It will silently ignore errors.

<details>
<summary>Use the Client <code>streamedListObjects</code> or <code>listObjects</code> methods directly if you need more control over the operation…</summary>

<!-- ERROR: Snippet file not found: examples/snippets/queries-list-objects.php:49-70 -->
```php
// Snippet file not found: queries-list-objects.php:49-70
```

</details>


<br />

### Find users with permission

Use the `users` helper to retrieve a list of users who have a specific permission on an object.

<!-- ERROR: Snippet file not found: examples/snippets/queries-list-users.php:16-35 -->
```php
// Snippet file not found: queries-list-users.php:16-35
```

> The `users` helper wraps the Client `listUsers` method and is intended for situations where graceful degradation is preferred over exception handling. It will silently ignore errors.

<details>
<summary>Use the Client <code>listUsers</code> method directly if you need more control over the operation…</summary>

<!-- ERROR: Snippet file not found: examples/snippets/queries-list-users.php:38-64 -->
```php
// Snippet file not found: queries-list-users.php:38-64
```

</details>


<br />

### Expand relationships

When permissions aren't working as expected, use the Client `expand` method to discover why. It returns the complete relationship tree, and is useful for debugging complex permission structures or understanding why a user has (or doesn't have) access.

<!-- ERROR: Snippet file not found: examples/snippets/queries-expand.php:16-30 -->
```php
// Snippet file not found: queries-expand.php:16-30
```


<p><br /></p>

## Advanced patterns

### Contextual tuples

Test "what-if" scenarios without permanently saving relationships. Perfect for previewing permission changes.

<!-- ERROR: Snippet file not found: examples/snippets/queries-contextual.php:16-33 -->
```php
// Snippet file not found: queries-contextual.php:16-33
```


<br />

### Consistency levels

For read-after-write scenarios, you might need stronger consistency:

<!-- ERROR: Snippet file not found: examples/snippets/queries-consistency.php:16-34 -->
```php
// Snippet file not found: queries-consistency.php:16-34
```


<br />

#### Advanced error handling

Use enum-based exceptions for more precise error handling with i18n support:

<!-- ERROR: Snippet file not found: examples/snippets/queries-advanced.php:16-121 -->
```php
// Snippet file not found: queries-advanced.php:16-121
```


<p><br /></p>

## Common Query Patterns

### Permission gates for routes

<!-- ERROR: Snippet file not found: examples/snippets/queries-advanced.php:124-165 -->
```php
// Snippet file not found: queries-advanced.php:124-165
```


<br />

### Efficient data filtering

<!-- ERROR: Snippet file not found: examples/snippets/queries-advanced.php:168-195 -->
```php
// Snippet file not found: queries-advanced.php:168-195
```


<br />

### Debugging permission issues

<!-- ERROR: Snippet file not found: examples/snippets/queries-advanced.php:198-272 -->
```php
// Snippet file not found: queries-advanced.php:198-272
```
