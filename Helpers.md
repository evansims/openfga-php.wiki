The OpenFGA PHP SDK provides a collection of helper functions that dramatically simplify common authorization operations. These helpers reduce boilerplate code and make your authorization logic more readable and maintainable.


<p><br /></p>

## Prerequisites

All examples in this guide assume the following setup:

```php
<?php

declare(strict_types=1);

use OpenFGA\Client;

$client = new Client(
    url: $_ENV['FGA_API_URL'] ?? 'http://localhost:8080',
);
```


<p><br /></p>

## Model helpers

### Creating tuples

The `tuple()` helper simplifies creating relationship tuples:

```php
use function OpenFGA\tuple;

$tuple = tuple(
    user: 'user:anne',
    relation: 'viewer',
    object: 'document:budget',
);
```

With conditions:

```php
use OpenFGA\Models\Condition;
use function OpenFGA\tuple;

$tuple = tuple(
    user: 'user:anne',
    relation: 'viewer',
    object: 'document:budget',
    condition: new Condition(name: 'in_office_hours', expression: /* ... */),
);
```


<br />

### Creating tuple collections

The `tuples()` helper creates collections for batch operations:

```php
use function OpenFGA\{tuple, tuples};

$tupleCollection = tuples(
    tuple(
        user: 'user:anne',
        relation: 'viewer',
        object: 'document:budget',
    ),
    tuple(
        user: 'user:bob',
        relation: 'editor',
        object: 'document:budget',
    ),
    tuple(
        user: 'user:charlie',
        relation: 'owner',
        object: 'document:budget',
    ),
);
```


<br />

### Creating batch check items

The `check()` helper creates BatchCheckItem instances for batch authorization checks:

```php
use function OpenFGA\{check, tuple};

$checkItem = check(
    tuple: tuple(
        user: 'user:anne',
        relation: 'viewer',
        object: 'document:budget',
    ),
    // correlation: 'anne-budget-check', // Optional
);
```

If no correlation ID is provided, one is automatically generated based on the tuple key.


<br />

### Creating stores

The `store()` helper creates a store and returns its ID directly:

```php
use function OpenFGA\store;

$storeId = store(
    name: 'my-application-store',
    client: $client,
);
```


<br />

### Creating authorization models from DSL

The `dsl()` helper transforms DSL strings into authorization models:

```yaml
model
schema 1.1
type user
type document
relations
    define viewer: [user]
    define editor: [user]
    define owner: [user]
```

```php
use function OpenFGA\dsl;

$model = dsl(
    dsl: file_get_contents('path/to/dsl.fga')
    client: $client,
);
```


<br />

### Creating models in a store

The `model()` helper creates an authorization model and returns its ID:

```php
use function OpenFGA\model;

$modelId = model(
    model: $model,
    client: $client,
    store: $storeId,
);
```


<p><br /></p>

## Request helpers

### Writing tuples

The `write()` helper provides the simplest way to write a tuple:

```php
use function OpenFGA\{tuple, write};

write(
    client: $client,
    store: $storeId,
    model: $modelId,
    tuples: tuple(
        user: 'user:anne',
        relation: 'viewer',
        object: 'document:budget',
    ),
);
```

The helper also supports writing multiple tuples at once:

```php
use function OpenFGA\{tuple, tuples, write};

write(
    client: $client,
    store: $storeId,
    model: $modelId,
    tuples: tuples(
        tuple(
            user: 'user:anne',
            relation: 'viewer',
            object: 'document:budget',
        ),
        tuple(
            user: 'user:bob',
            relation: 'editor',
            object: 'document:forecast',
        ),
    ),
);
```


<br />

### Deleting tuples

The `delete()` helper simplifies tuple deletion:

```php
use function OpenFGA\{tuple, delete};

delete(
    client: $client,
    store: $storeId,
    model: $modelId,
    tuples: tuple(
        user: 'user:anne',
        relation: 'viewer',
        object: 'document:budget',
    ),
);
```


<br />

### Checking permissions

The `allowed()` helper returns a boolean directly with guaranteed error-safe behavior. It will return true only when explicitly allowed, and false when denied or any error occurs.

```php
use function OpenFGA\{tuple, allowed};

if (allowed(
    client: $client,
    store: $storeId,
    model: $modelId,
    user: 'user:anne',
    relation: 'viewer',
    object: 'document:budget',
)) {
    // User has access
}
```

The helper supports a number of options:

```php
use OpenFGA\Models\Enums\Consistency;
use function OpenFGA\{tuple, allowed};

if (allowed(
    client: $client,
    store: $storeId,
    model: $modelId,
    tuple: tuple(
        user: 'user:anne',
        relation: 'viewer',
        object: 'document:budget',
    ),
    context: (object)['time' => '2024-01-15T10:00:00Z'],
    contextualTuples: tuples(
        tuple(
            user: 'user:anne',
            relation: 'member',
            object: 'team:engineering',
        )
    ),
    consistency: Consistency::HIGHER_CONSISTENCY
)) {
    // User has access
}
```


<br />

### Finding accessible objects

The `objects()` helper simplifies finding all objects a user has access to with guaranteed error-safe behavior. It returns an empty array on any error.

```php
use function OpenFGA\objects;

$documents = objects(
    type: 'document',
    relation: 'viewer',
    user: 'user:anne',
    client: $client,
    store: $storeId,
    model: $modelId,
);

// Returns array of accessible documents or [] on any error
```

The helper supports a number of options:

```php
use function OpenFGA\{objects, tuple, tuples};

$documents = objects(
    type: 'document',
    relation: 'viewer',
    user: 'user:anne',
    client: $client,
    store: $storeId,
    model: $modelId,
    context: (object)['department' => 'engineering'],
    contextualTuples: tuples(
        tuple(
            user: 'user:anne',
            relation: 'member',
            object: 'team:engineering',
        )
    ),
    consistency: Consistency::HIGHER_CONSISTENCY
);
```


<br />

### Listing authorization models

The `models()` helper simplifies retrieving authorization models with automatic pagination:

```php
use function OpenFGA\models;

$models = models(
    client: $client,
    store: $storeId,
);

foreach ($models as $model) {
    echo "Model: {$model->getId()}\n";
}
```


<br />

### Batch write operations

The `writes()` helper handles large tuple operations with automatic chunking:

```php
use function OpenFGA\{tuple, tuples, writes};

$result = writes(
    client: $client,
    store: $storeId,
    model: $modelId,
    writes: tuples(
        tuple(
            user: 'user:anne',
            relation: 'viewer',
            object: 'document:1',
        ),
        tuple(
            user: 'user:bob',
            relation: 'viewer',
            object: 'document:2',
        ),
        // ...
    ),
    maxParallelRequests: 10,
    maxTuplesPerChunk: 100,
    maxRetries: 3,
    stopOnFirstError: false
);

echo "Success rate: " . ($result->getSuccessRate() * 100) . "%\n";
```


<br />

### Batch authorization checks

The `checks()` helper simplifies performing multiple authorization checks in a single request:

```php
use function OpenFGA\{checks, check};

$results = checks(
    client: $client,
    store: $storeId,
    model: $modelId,
    check(user: 'user:anne', relation: 'viewer', object: 'document:budget'),
    check(user: 'user:bob', relation: 'editor', object: 'document:budget'),
    check(user: 'user:charlie', relation: 'owner', object: 'document:budget')
);

foreach ($results as $correlationId => $allowed) {
    echo "$correlationId: " . ($allowed ? 'allowed' : 'denied') . "\n";
}
```


<p><br /></p>

## Result helpers

### Creating results

```php
use function OpenFGA\{ok, err};

// Create a Success
$success = ok('Operation completed');

// Create a Failure
$failure = err(new Exception('Operation failed'));
```


<br />

### Working with results

The `result()` helper provides unified handling:

```php
use function OpenFGA\result;

// Execute a closure safely
$result = result(function () {
    // Some operation that might throw
    return performRiskyOperation();
});

// Unwrap a Result
$value = result($someResult);
```


<br />

### Handling success and failure

**Helper usage:**

```php
use function OpenFGA\{success, failure, unwrap};

// Handle success
success($result, function ($value) {
    echo "Success: $value\n";
});

// Handle failure
failure($result, function ($error) {
    echo "Error: " . $error->getMessage() . "\n";
});

// Unwrap with fallback
$value = unwrap($result, fn() => 'default value');
```


<p><br /></p>

## Next steps

- Explore the Tuples Guide for more details on relationship tuples
- Learn about Batch Operations for handling large datasets
- Understand Result Patterns for robust error handling
- See Integration Examples for real-world usage patterns
