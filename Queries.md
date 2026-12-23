**Queries are how your application enforces access control.** With an [authorization model](Models) and [relationship tuples](Tuples) in place, it's time to put them to use.


<p><br /></p>

## Prerequisites

Before diving into the examples, make sure you have the necessary setup:

```php
<?php

declare(strict_types=1);

use OpenFGA\Client;

$client = new Client(
    url: getenv('FGA_API_URL') ?: 'http://localhost:8080',
);

$storeId = getenv('FGA_STORE_ID') ?: throw new RuntimeException('Set FGA_STORE_ID to your store ID.');
$modelId = getenv('FGA_MODEL_ID') ?: throw new RuntimeException('Set FGA_MODEL_ID to your model ID.');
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

This is the query your application will make most often. Use the `allowed` [helper](Helpers) to check permissions and return a boolean value:

```php
use function OpenFGA\{allowed, tuple};

// Using the allowed() helper for simple checks
$canView = allowed(
    client: $client,
    store: $storeId,
    model: $modelId,
    user: 'user:anne',
    relation: 'viewer',
    object: 'document:budget',
);

if ($canView) {
    echo "Anne can view the budget document\n";
} else {
    echo "Anne can't view the budget document, or the check failed\n";
}
```

> The `allowed` helper wraps the Client `check` method and never throws. It returns `false` when the user has no access, and also when the check itself fails, for example because the store ID is wrong, the relation doesn't exist, or the server is down. Treat its `false` as a reason to refuse access, not as proof that access was denied.

<details>
<summary>Use the Client <code>check</code> method when you need to tell a denial from a failed check…</summary>

```php
// The check() method tells a denial apart from a failed check
$result = $client->check(
    store: $storeId,
    model: $modelId,
    tuple: tuple('user:anne', 'viewer', 'document:roadmap'),
);

if ($result->failed()) {
    echo "Couldn't check Anne's access: {$result->err()->getMessage()}\n";
} elseif ($result->unwrap()->getAllowed()) {
    echo "Anne can view the roadmap\n";
} else {
    echo "Anne can't view the roadmap\n";
}
```

</details>


<br />

#### Check multiple permissions at once

Use the `checks` helper to check multiple permissions at once. It takes the client, store, and model first, then any number of `check()` items, so pass those three by position:

```php
use OpenFGA\Models\Collections\BatchCheckItems;

use function OpenFGA\{check, checks};

// Check multiple permissions using the checks() helper
$permissions = checks(
    $client,
    $storeId,
    $modelId,
    check(
        correlation: 'alice_budget_viewer',
        user: 'user:alice',
        relation: 'viewer',
        object: 'document:budget',
    ),
    check(
        correlation: 'alice_budget_editor',
        user: 'user:alice',
        relation: 'editor',
        object: 'document:budget',
    ),
    check(
        correlation: 'bob_report_editor',
        user: 'user:bob',
        relation: 'editor',
        object: 'document:report',
    ),
);

// Process results
foreach ($permissions as $key => $allowed) {
    echo "{$key}: allowed = " . ($allowed ? 'true' : 'false') . "\n";
}
```

> The `checks` helper wraps the Client `batchCheck` method and returns an array of correlation ID to boolean. It throws when the whole request fails. A single check the server couldn't evaluate, such as one naming a relation the model doesn't define, comes back as `false`. Items with the same correlation ID and the same check are sent once, and one correlation ID given to two different checks throws before anything is sent, as [Helpers](Helpers#batch-authorization-checks) explains.

<details>
<summary>Use the Client <code>batchCheck</code> method to see each check's error…</summary>

```php
// Batch check using client directly
$result = $client->batchCheck(
    store: $storeId,
    model: $modelId,
    checks: new BatchCheckItems([
        check(
            correlation: 'bob-strategy-viewer',
            user: 'user:bob',
            relation: 'viewer',
            object: 'document:strategy',
        ),
        check(
            correlation: 'bob-strategy-editor',
            user: 'user:bob',
            relation: 'editor',
            object: 'document:strategy',
        ),
        check(
            correlation: 'bob-strategy-owner',
            user: 'user:bob',
            relation: 'owner',
            object: 'document:strategy',
        ),
        check(
            correlation: 'bob-roadmap-viewer',
            user: 'user:bob',
            relation: 'viewer',
            object: 'document:roadmap',
        ),
    ]),
);

if ($result->succeeded()) {
    $response = $result->unwrap();
    $results = $response->getResult();

    foreach ($results as $correlationId => $checkResult) {
        $id = json_encode(substr((string) $correlationId, 0, 1_000), JSON_INVALID_UTF8_SUBSTITUTE);
        $error = $checkResult->getError();

        if (null !== $error) {
            $message = json_encode(substr($error->getMessage() ?? '', 0, 1_000), JSON_INVALID_UTF8_SUBSTITUTE);
            echo "Check {$id} failed: {$message}\n";
        } else {
            $allowed = $checkResult->getAllowed();
            echo "Check {$id}: " . ($allowed ? 'allowed' : 'denied') . "\n";
        }
    }
}
```

A check's error message is the server's text exactly as sent, so cut and escape it, as here, before you print or log it.

</details>


<br />

### List accessible objects

Use the `objects` helper to retrieve a list of objects a user can access.

```php
use function OpenFGA\objects;

// List the documents Anne can view
$documents = objects(
    type: 'document',
    relation: 'viewer',
    user: 'user:anne',
    client: $client,
    store: $storeId,
    model: $modelId,
);

echo "Documents Anne can view:\n";

foreach ($documents as $document) {
    echo "- {$document}\n";
}
```

> The `objects` helper wraps the Client `streamedListObjects` method and collects the results into an array. It throws when the request fails or the stream breaks part-way, so an empty array always means the user can access nothing.

<details>
<summary>Use the Client <code>streamedListObjects</code> or <code>listObjects</code> methods directly if you need more control over the operation…</summary>

```php
// List objects using the client directly
$result = $client->streamedListObjects(
    store: $storeId,
    model: $modelId,
    user: 'user:bob',
    relation: 'owner',
    type: 'document',
);

if ($result->failed()) {
    echo "Couldn't list Bob's documents: {$result->err()->getMessage()}\n";
} else {
    $owned = [];

    foreach ($result->unwrap() as $streamedResponse) {
        $owned[] = $streamedResponse->getObject();
    }

    echo "Documents Bob owns:\n";

    foreach ($owned as $document) {
        echo "- {$document}\n";
    }
}
```

</details>


<br />

### Find users with permission

Use the `users` helper to retrieve a list of users who have a specific permission on an object.

```php
use function OpenFGA\{filter, users};

// Find users with permission using the helper
$viewers = users(
    object: 'document:budget',
    relation: 'viewer',
    filters: filter('user'),
    client: $client,
    store: $storeId,
    model: $modelId,
);

echo "Users who can view document:budget:\n";

foreach ($viewers as $user) {
    echo "- {$user}\n";
}
```

> The `users` helper wraps the Client `listUsers` method and returns the matching users as an array of strings: `type:id` for an object, `type:*` for a wildcard such as `user:*`, and `type:id#relation` for a userset such as `team:finance#member`. It throws when the request fails instead of returning an empty array. OpenFGA v1.23.1 accepts exactly one user type filter per request.

<details>
<summary>Use the Client <code>listUsers</code> method to read each user's type, ID, and relation separately…</summary>

```php
use OpenFGA\Models\Collections\UserTypeFilters;
use OpenFGA\Models\UserTypeFilter;

// Find the teams whose members can edit, using the client directly
$result = $client->listUsers(
    store: $storeId,
    model: $modelId,
    object: 'document:budget',
    relation: 'editor',
    userFilters: new UserTypeFilters([
        new UserTypeFilter('team', 'member'),
    ]),
);

if ($result->failed()) {
    echo "Couldn't list the budget's editors: {$result->err()->getMessage()}\n";
} else {
    echo "Teams whose members can edit document:budget:\n";

    foreach ($result->unwrap()->getUsers() as $user) {
        $userset = $user->getUserset();

        if (null !== $userset) {
            echo "- {$userset->getType()}:{$userset->getId()}#{$userset->getRelation()}\n";
        }
    }
}
```

</details>


<br />

### Expand relationships

When permissions aren't working as expected, use the Client `expand` method to discover why. It returns one level of the relationship tree: the users assigned the relation directly, and the other relations that grant it, such as `document:budget#editor`. Expand those in turn to go deeper.

```php
use OpenFGA\Models\{NodeInterface, NodeUnionInterface};

use function OpenFGA\tuple;

function printTree(NodeInterface $node, string $indent = '  '): void
{
    $leaf = $node->getLeaf();

    foreach ($leaf?->getUsers() ?? [] as $user) {
        echo "{$indent}- {$user->getUser()}\n";
    }

    $computed = $leaf?->getComputed();

    if (null !== $computed) {
        echo "{$indent}- everyone with {$computed->getUserset()}\n";
    }

    $union = $node->getUnion();

    if ($union instanceof NodeUnionInterface) {
        foreach ($union->getNodes() as $child) {
            printTree($child, $indent);
        }
    }
}

// expand() sends only the relation and the object, so the user is left empty
$result = $client->expand(
    store: $storeId,
    model: $modelId,
    tuple: tuple(user: '', relation: 'viewer', object: 'document:budget'),
);

if ($result->failed()) {
    echo "Couldn't expand: {$result->err()->getMessage()}\n";
} else {
    $tree = $result->unwrap()->getTree();

    echo "Who can view document:budget:\n";

    if (null !== $tree) {
        printTree($tree->getRoot());
    }
}
```


<p><br /></p>

## Choosing the model

Every query runs against one authorization model. The helpers pick it in this order:

1. The `model` you pass.
2. The model set by the [`context()`](Helpers#context-helper) helper around the call.
3. The store's latest model, chosen by the server.

On the Client's `check`, `batchCheck`, `listObjects`, `streamedListObjects` and `listUsers` methods, `model` has no default: pass a model ID, or pass `model: null` for the store's latest model. On `expand`, it defaults to `null`. An empty model ID isn't the same as `null`: it fails with a `ClientException` of kind `ClientError::Validation`, and `allowed()` returns `false`.

This example also calls `allowed()` and `tuple()`, imported in the [Check permissions](#check-permissions) example:

```php
use function OpenFGA\context;

// Inside context(), helpers use its client, store and model
$canEdit = context(
    fn (): bool => allowed(user: 'user:anne', relation: 'editor', object: 'document:budget'),
    client: $client,
    store: $storeId,
    model: $modelId,
);

echo $canEdit
    ? "Pinned model: Anne can edit the budget\n"
    : "Pinned model: Anne can't edit the budget, or the check failed\n";

// model: null asks the server to use the store's latest model
$latest = $client->check(
    store: $storeId,
    model: null,
    tuple: tuple('user:anne', 'viewer', 'document:budget'),
)->unwrap();

echo $latest->getAllowed()
    ? "Latest model: Anne can view the budget\n"
    : "Latest model: Anne can't view the budget\n";
```

Pin the model in production. The store's latest model changes as soon as anyone writes a new one, and a check against it can then fail or answer differently. OpenFGA also recommends passing the model ID for better performance.


<p><br /></p>

## Advanced patterns

### Contextual tuples

Contextual tuples count as stored for one query, and are never saved. Use them to preview a change, such as "could Anne view the report if she joined the engineering team?"

```php
use function OpenFGA\{tuple, tuples};

// What if Anne joined the engineering team?
$result = $client->check(
    store: $storeId,
    model: $modelId,
    tuple: tuple('user:anne', 'viewer', 'document:report'),
    contextualTuples: tuples(
        tuple('user:anne', 'member', 'team:engineering'),
    ),
);

if ($result->failed()) {
    echo "Couldn't check: {$result->err()->getMessage()}\n";
} elseif ($result->unwrap()->getAllowed()) {
    echo "Anne would have viewer access through team membership\n";
} else {
    echo "Anne would not have viewer access through team membership\n";
}
```


<br />

### Consistency levels

OpenFGA can cache query results for a short time, so a check right after a write may not see it. Pass `consistency: Consistency::HIGHER_CONSISTENCY` when you need the freshest answer and can accept a slower one:

```php
use OpenFGA\Models\Enums\Consistency;

use function OpenFGA\{allowed, tuple, write};

write(
    tuples: tuple('user:anne', 'owner', 'document:report'),
    client: $client,
    store: $storeId,
    model: $modelId,
);

// Right after a change, ask for the freshest answer
$ownsReport = allowed(
    client: $client,
    store: $storeId,
    model: $modelId,
    tuple: tuple('user:anne', 'owner', 'document:report'),
    consistency: Consistency::HIGHER_CONSISTENCY,
);

echo $ownsReport
    ? "Anne owns the report\n"
    : "Anne doesn't own the report, or the check failed\n";

// Everyday checks can take a faster, possibly cached answer (the server's default)
$canView = allowed(
    client: $client,
    store: $storeId,
    model: $modelId,
    tuple: tuple('user:anne', 'viewer', 'document:report'),
    consistency: Consistency::MINIMIZE_LATENCY,
);

echo $canView
    ? "Anne can view the report\n"
    : "Anne can't view the report, or the check failed\n";
```

Leaving `consistency` out, or passing `UNSPECIFIED`, behaves like `MINIMIZE_LATENCY`, the server's default. The Client's `check`, `batchCheck`, `expand`, `listObjects`, `streamedListObjects`, `listUsers` and `readTuples` methods take `consistency`, and so do the `allowed`, `objects`, `users` and `read` helpers. The `checks` helper doesn't; call `batchCheck` to set it for a batch.


<br />

### Handling failed checks

A check can fail for reasons that have nothing to do with the user: the server is down, a credential expired, or the relation doesn't exist. Decide up front what each failure means. This service denies access when the answer is unknown, but rethrows a rejected credential, an `AuthenticationException` or a 401 or 403 from the server, which needs fixing rather than a denial:

```php
use OpenFGA\Exceptions\{AuthenticationException, NetworkError, NetworkException};

use function OpenFGA\{objects, tuple};

// Fail closed: deny when the answer is unknown, but never hide a broken credential
final class PermissionService
{
    public function __construct(
        private Client $client,
        private string $storeId,
        private string $modelId,
    ) {
    }

    public function canAccess(string $user, string $relation, string $object): bool
    {
        $result = $this->client->check(
            store: $this->storeId,
            model: $this->modelId,
            tuple: tuple($user, $relation, $object),
        );

        if ($result->succeeded()) {
            return $result->unwrap()->getAllowed() ?? false;
        }

        $error = $result->err();
        $kind = $error instanceof NetworkException ? $error->kind() : null;

        if ($error instanceof AuthenticationException
            || NetworkError::Unauthenticated === $kind
            || NetworkError::Forbidden === $kind) {
            throw $error;
        }

        $reason = match ($kind) {
            NetworkError::Invalid => 'invalid check',
            NetworkError::Request, NetworkError::Server => 'OpenFGA unavailable',
            default => 'check failed',
        };

        error_log("{$reason} for {$user} {$relation} {$object}: {$error->getMessage()}");

        return false;
    }
}
```


<p><br /></p>

## Common query patterns

### Permission gates for routes

Map each request to a relation and refuse anything you can't map, so an unexpected HTTP method never falls through to access:

```php
// Map each HTTP method to a relation, then deny unless it's allowed
function authorizeRequest(PermissionService $permissions, string $userId, string $method, string $documentId): void
{
    $relation = match ($method) {
        'GET' => 'viewer',
        'PUT', 'PATCH' => 'editor',
        'DELETE' => 'owner',
        default => throw new InvalidArgumentException("Unsupported method: {$method}"),
    };

    if (! $permissions->canAccess("user:{$userId}", $relation, "document:{$documentId}")) {
        throw new RuntimeException("user:{$userId} may not {$method} document:{$documentId}");
    }
}

$permissions = new PermissionService($client, $storeId, $modelId);

foreach ([['alice', 'GET', 'sensitive'], ['bob', 'DELETE', 'public']] as [$userId, $method, $documentId]) {
    try {
        authorizeRequest($permissions, $userId, $method, $documentId);

        echo "✓ user:{$userId} may {$method} document:{$documentId}\n";
    } catch (RuntimeException $denied) {
        echo "✗ Denied: {$denied->getMessage()}\n";
    }
}
```


<br />

### Efficient data filtering

Ask OpenFGA which objects a user can access, then load only those from your database. `objects()` throws when the request fails, so an empty list really means no access. It's imported with `tuple()` in the [Handling failed checks](#handling-failed-checks) example:

```php
// Ask OpenFGA which documents to load, then query only those
function editableDocumentIds(Client $client, string $storeId, string $modelId, string $userId): array
{
    $documents = objects(
        type: 'document',
        relation: 'editor',
        user: "user:{$userId}",
        client: $client,
        store: $storeId,
        model: $modelId,
    );

    return array_map(
        static fn (string $document): string => substr($document, strlen('document:')),
        $documents,
    );
}

$editable = editableDocumentIds($client, $storeId, $modelId, 'alice');

echo 'Alice can edit: ' . implode(', ', $editable) . "\n";
```


<br />

### Debugging permission issues

Combine `expand` calls to trace how a user reached a relation. This version follows direct assignments and relations that grant other relations; extend it for groups, such as `team#member`, if your model uses them. It uses `tuple()`, imported in the [Handling failed checks](#handling-failed-checks) example, and the `Client` from the prerequisites:

```php
use OpenFGA\Models\NodeUnionInterface;

// Follow expand() through relations that grant other relations, down to the user
function accessPath(Client $client, string $storeId, string $modelId, string $user, string $userset): ?array
{
    [$object, $relation] = explode('#', $userset, 2);

    $tree = $client->expand(
        store: $storeId,
        model: $modelId,
        tuple: tuple(user: '', relation: $relation, object: $object),
    )->unwrap()->getTree();

    if (null === $tree) {
        return null;
    }

    $root = $tree->getRoot();
    $union = $root->getUnion();
    $nodes = $union instanceof NodeUnionInterface ? $union->getNodes() : [$root];

    foreach ($nodes as $node) {
        $leaf = $node->getLeaf();

        foreach ($leaf?->getUsers() ?? [] as $direct) {
            if ($direct->getUser() === $user) {
                return [$userset, $user];
            }
        }

        $computed = $leaf?->getComputed()?->getUserset();

        if (null !== $computed) {
            $path = accessPath($client, $storeId, $modelId, $user, $computed);

            if (null !== $path) {
                return [$userset, ...$path];
            }
        }
    }

    return null;
}

$path = accessPath($client, $storeId, $modelId, 'user:alice', 'document:sensitive#viewer');

echo null === $path
    ? "No path found for user:alice\n"
    : 'Access path: ' . implode(' → ', $path) . "\n";
```
