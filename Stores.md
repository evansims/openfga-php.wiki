**Stores can be thought of as your authorization database.** They contain your permission rules, user relationships, and everything needed to answer "can this user do that?" Every OpenFGA operation happens within a store, making them the foundation of your authorization system.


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
```


<p><br /></p>

## Single application setup

For a typical application, create one store per environment:

<!-- ERROR: Snippet file not found: examples/snippets/stores-basic.php:11-26 -->
```php
// Snippet file not found: stores-basic.php:11-26
```

Save the store ID in your environment configuration. You'll need it for future API calls.


<p><br /></p>

## Multi-tenant patterns

For SaaS applications, create a store per customer to ensure complete data isolation:

<!-- ERROR: Snippet file not found: examples/snippets/stores-multi-tenant.php:11-34 -->
```php
// Snippet file not found: stores-multi-tenant.php:11-34
```


<p><br /></p>

## Environment separation

Keep your environments completely isolated:

<!-- ERROR: Snippet file not found: examples/snippets/stores-management.php:11-28 -->
```php
// Snippet file not found: stores-management.php:11-28
```


<p><br /></p>

## Store management

Finding and managing existing stores:

<!-- ERROR: Snippet file not found: examples/snippets/stores-management.php:31-43 -->
```php
// Snippet file not found: stores-management.php:31-43
```

For pagination with many stores:

<!-- ERROR: Snippet file not found: examples/snippets/stores-management.php:45-67 -->
```php
// Snippet file not found: stores-management.php:45-67
```


<p><br /></p>

## Best practices

**When to use multiple stores:**

- Different environments (dev/staging/production)
- Different customers in SaaS apps
- Different applications with no shared permissions
- Compliance requirements

**When to use a single store:**

- Different user roles (use authorization models instead)
- Different features in the same app (use object types)
- A/B testing (use different object IDs)

**Pro tips:**

- Start with one store per environment
- Save store IDs in your configuration
- Test your app works with store switching
- Document which team owns each store
