**Relationship tuples are where the rubber meets the road.** They're the actual permissions in your system - they define who can do what to which resource.


<p><br /></p>

## Prerequisites

The examples in this guide assume you have the following setup:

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

## Granting permissions

Use the `write` helper to give someone access:

```php
use function OpenFGA\{delete, tuple, tuples, write};

// Granting permissions using the write() helper
write(
    tuples: tuple('user:anne', 'viewer', 'document:planning-doc'),
    client: $client,
    store: $storeId,
    model: $modelId,
);

echo "✓ Anne can now view the planning document\n";

// Grant multiple permissions at once
write(
    tuples: tuples(
        tuple('user:bob', 'editor', 'document:planning-doc'),
        tuple('user:charlie', 'viewer', 'document:planning-doc'),
    ),
    client: $client,
    store: $storeId,
    model: $modelId,
);
```

Passing `model` checks the tuples against that model. Leave it out, and the server uses the store's latest model.


<p><br /></p>

## Removing permissions

Use the `delete` helper to take away access:

```php
// Removing permissions using the delete() helper
delete(
    tuples: tuple('user:anne', 'viewer', 'document:planning-doc'),
    client: $client,
    store: $storeId,
    model: $modelId,
);

echo "✓ Anne's view access has been revoked\n";

// Remove multiple permissions
delete(
    tuples: tuples(
        tuple('user:bob', 'editor', 'document:planning-doc'),
        tuple('user:charlie', 'viewer', 'document:planning-doc'),
    ),
    client: $client,
    store: $storeId,
    model: $modelId,
);
```


<p><br /></p>

## Writing the same tuple twice

By default, the server refuses a write of a tuple that's already stored, and a delete of a tuple that doesn't exist. A transactional write, the default, then fails as a whole, so none of its tuples are written. That's a safe default, but it gets in the way when your code can't know what's stored, such as a sync job that runs again after a crash.

Pass `onDuplicateWrites: OnDuplicateWrites::IGNORE` to skip tuples that are already stored, and `onMissingDeletes: OnMissingDeletes::IGNORE` to skip deletes of tuples that are already gone:

```php
use OpenFGA\Models\Enums\{OnDuplicateWrites, OnMissingDeletes};

// A nightly sync can grant and revoke the same access again without failing
foreach (['first', 'second'] as $run) {
    write(
        tuples: tuple('user:anne', 'viewer', 'document:planning-doc'),
        client: $client,
        store: $storeId,
        model: $modelId,
        onDuplicateWrites: OnDuplicateWrites::IGNORE,
    );

    echo "✓ Anne can view the planning document ({$run} sync)\n";
}

foreach (['first', 'second'] as $run) {
    delete(
        tuples: tuple('user:anne', 'viewer', 'document:planning-doc'),
        client: $client,
        store: $storeId,
        model: $modelId,
        onMissingDeletes: OnMissingDeletes::IGNORE,
    );

    echo "✓ Anne's view access is revoked ({$run} sync)\n";
}
```

`IGNORE` skips a stored tuple only when its condition matches. If the stored tuple has a different condition, or one has a condition and the other doesn't, the write still fails, with a `NetworkException` of kind `NetworkError::Conflict` (409). To change a tuple's condition, delete it in one request and write it with the new condition in the next.

`write()` and `grant()` take `onDuplicateWrites`, `delete()` and `revoke()` take `onMissingDeletes`, and `writes()` and the Client's `writeTuples` method take both. Leaving them out, or passing `ERROR`, keeps the default.


<p><br /></p>

## Bulk operations

Use the `writes` helper to send many permission changes in chunks of up to 100 tuples:

```php
use function OpenFGA\{tuple, tuples, writes};

// Bulk operations using the writes() helper
$response = writes(
    client: $client,
    store: $storeId,
    model: $modelId,
    writes: tuples(
        tuple('user:anne', 'viewer', 'document:roadmap'),
        tuple('user:bob', 'editor', 'document:roadmap'),
        tuple('user:alice', 'owner', 'document:roadmap'),
    ),
);

echo "✓ Wrote {$response->getSuccessfulChunks()} of {$response->getTotalChunks()} chunks\n";

foreach ($response->getErrors() as $error) {
    echo "✗ A chunk failed: {$error->getMessage()}\n";
}
```

The chunks are not one transaction. `writes()` returns the response as long as the server confirmed at least one chunk, `getFailedChunks()` gives the number of failed chunks, and `getErrors()` gives their errors. When no chunk was confirmed, it throws. An authentication failure part-way through also throws, even though earlier chunks may already have been written. Every chunk carries the `onDuplicateWrites` and `onMissingDeletes` settings you pass.


<p><br /></p>

## Reading existing permissions

Use the `read` [helper](Helpers) to check what permissions exist. It follows every page for you, or stops at the `maxItems` you pass, and returns the tuples as an array:

```php
use function OpenFGA\{read, tuple};

// Every tuple on one object, across all pages
$tuples = read(
    client: $client,
    store: $storeId,
    tuple: tuple(user: '', relation: '', object: 'document:planning-doc'),
);

echo "Permissions for planning-doc:\n";

foreach ($tuples as $tuple) {
    echo "- {$tuple->getUser()} has {$tuple->getRelation()} access\n";
}
```

The `tuple` filter needs an object. Give a whole object, such as `document:planning-doc`, to read every tuple on it, or a user with an object type, such as `user:anne` and `document:`, to read that user's tuples on that type. Leave the filter out to read every tuple in the store.

Use the Client's `readTuples` method to read one page at a time:

```php
// One user's tuples on one object type, a page at a time
$continuationToken = null;

echo "\nAnne's documents:\n";

do {
    $page = $client->readTuples(
        store: $storeId,
        tuple: tuple(user: 'user:anne', relation: '', object: 'document:'),
        pageSize: 50,
        continuationToken: $continuationToken,
    )->unwrap();

    foreach ($page->getTuples() as $tuple) {
        echo "- {$tuple->getKey()->getRelation()} on {$tuple->getKey()->getObject()}\n";
    }

    $continuationToken = $page->getContinuationToken();
} while (null !== $continuationToken);
```

Pass each page's `getContinuationToken()` back to get the next one. On the last page it returns `null`.


<p><br /></p>

## Advanced patterns

### Conditional tuples

Use conditions to make permissions context-dependent. First, define the condition in your model:

```php
use function OpenFGA\{dsl, model};

$model = dsl(
    dsl: <<<'DSL'
        model
          schema 1.1

        type user

        type document
          relations
            define viewer: [user, user with business_hours]

        condition business_hours(current_time: timestamp, timezone: string, start_hour: int, end_hour: int) {
          current_time.getHours(timezone) >= start_hour && current_time.getHours(timezone) < end_hour
        }
        DSL,
    client: $client,
);

$modelId = model(
    model: $model,
    client: $client,
    store: $storeId,
);
```

Then attach the condition to the tuple with a `RelationshipCondition`, giving it the values you know when you grant access:

```php
use OpenFGA\Models\RelationshipCondition;

use function OpenFGA\{tuple, tuples};

$client->writeTuples(
    store: $storeId,
    model: $modelId,
    writes: tuples(
        tuple(
            'user:contractor',
            'viewer',
            'document:confidential-report',
            new RelationshipCondition(
                name: 'business_hours',
                context: [
                    'timezone' => 'America/New_York',
                    'start_hour' => 9,
                    'end_hour' => 17,
                ],
            ),
        ),
    ),
)->unwrap();

echo "✓ Contractor can view the confidential report during business hours\n";
```

When you check, pass the rest of the values as the check's `context`. The tuple you check carries no condition; the server finds the stored one.

```php
$afternoon = new DateTimeImmutable('2026-12-15 14:30', new DateTimeZone('America/New_York'));

foreach (['2:30 PM' => $afternoon, '8:00 PM' => $afternoon->setTime(20, 0)] as $label => $time) {
    $allowed = $client->check(
        store: $storeId,
        model: $modelId,
        tuple: tuple('user:contractor', 'viewer', 'document:confidential-report'),
        context: (object) ['current_time' => $time->format(DATE_RFC3339)],
    )->unwrap()->getAllowed();

    echo $allowed
        ? "✓ Access granted at {$label} New York time\n"
        : "✗ Access denied at {$label} New York time\n";
}
```

For the condition syntax and parameter types, see [Conditions in the DSL](Models#conditions-in-the-dsl).


<br />

### Auditing changes

Use the `changes` helper to see who was granted or lost access, and when. It reads every page of the store's change log, oldest first, or stops at the `maxItems` you pass:

```php
use function OpenFGA\changes;

// Every change to documents in the last 24 hours, oldest first
$recentChanges = changes(
    client: $client,
    store: $storeId,
    type: 'document',
    startTime: new DateTimeImmutable('-24 hours'),
);

echo "Permission changes in the last 24 hours:\n";

foreach ($recentChanges as $change) {
    $tuple = $change->getTupleKey();
    $timestamp = $change->getTimestamp()->format('Y-m-d H:i:s');
    $operation = $change->getOperation()->value;

    echo "[{$timestamp}] {$operation}: {$tuple->getUser()} {$tuple->getRelation()} {$tuple->getObject()}\n";
}

if ([] === $recentChanges) {
    echo "No changes found.\n";
}
```


<br />

### Working with groups

Use the `write` helper to grant permissions to groups instead of individual users:

```php
use function OpenFGA\{allowed, tuple, tuples, write};

// Working with groups using write() helper
write(
    tuples: tuples(
        // Add user to a group
        tuple('user:anne', 'member', 'team:engineering'),
        // Grant permission to the entire group
        tuple('team:engineering#member', 'editor', 'document:technical-specs'),
    ),
    client: $client,
    store: $storeId,
    model: $modelId,
);

echo "✓ Anne added to engineering team\n";
echo "✓ Engineering team granted editor access to technical specs\n";

// Anne can now edit the technical specs because she's a member of the engineering team
$canEdit = allowed(
    client: $client,
    store: $storeId,
    model: $modelId,
    tuple: tuple('user:anne', 'editor', 'document:technical-specs'),
);

if ($canEdit) {
    echo "✓ Confirmed: Anne can edit technical-specs through team membership\n";
} else {
    echo "✗ Anne can't edit technical-specs, or the check failed\n";
}
```

Now Anne can edit the technical specs because she's a member of the engineering team. `allowed()` returns `false` both when access is denied and when the check itself fails, which is why the example's message says so. See [Check permissions](Queries#check-permissions) for how to tell the two apart.

For checking permissions and querying relationships, see [Queries](Queries).


<p><br /></p>

## Error handling with tuples

A refused write never passes silently. `write()`, `grant()`, `delete()` and `revoke()` throw, and the Client's `writeTuples` method returns a `Failure`. With `transactional: false`, `writeTuples` returns a `Failure` only when no chunk was confirmed; otherwise check the response's `getFailedChunks()`.

The server refuses a duplicate write or a missing delete (unless you set `IGNORE`), and an unknown type or relation. Those arrive as a `NetworkException` of kind `NetworkError::Invalid` (400). `getMessage()` is the generic status line. The server's explanation, such as `cannot write a tuple which already exists`, is in the exception's `context()['error']`, and its error code, such as `write_failed_due_to_invalid_input`, in `context()['code']`.

```php
use OpenFGA\Exceptions\{NetworkError, NetworkException};

use function OpenFGA\{tuple, tuples};

// Granting the same access twice: the second write is refused
foreach (['first', 'second'] as $attempt) {
    $client->writeTuples(
        store: $storeId,
        model: $modelId,
        writes: tuples(tuple('user:anne', 'editor', 'document:budget-2024')),
    )
        ->success(function () use ($attempt): void {
            echo "✓ Anne can edit budget-2024 ({$attempt} attempt)\n";
        })
        ->failure(function (Throwable $error) use ($attempt): void {
            if (! $error instanceof NetworkException) {
                echo "✗ The write wasn't sent ({$attempt} attempt): {$error->getMessage()}\n";

                return;
            }

            $reason = match ($error->kind()) {
                NetworkError::Invalid => 'the server refused the request',
                NetworkError::Conflict => 'it conflicts with a tuple already stored',
                default => $error->getMessage(),
            };

            echo "✗ Couldn't grant access ({$attempt} attempt): {$reason}\n";
            echo '  ' . ($error->context()['error'] ?? 'No details from the server') . "\n";
        });
}
```

The SDK refuses some requests before sending them, such as one that writes the same tuple twice with different conditions. Those fail with a `ClientException` of kind `ClientError::Validation`.


<br />

### Supporting multiple languages

The SDK's own messages follow the language you give the client, while the error kind stays the same, so your handling code works in every language:

```php
<?php

declare(strict_types=1);

use OpenFGA\{Client, Language};
use OpenFGA\Exceptions\{NetworkError, NetworkException};

use function OpenFGA\{tuple, tuples};

$storeId = getenv('FGA_STORE_ID') ?: throw new RuntimeException('Set FGA_STORE_ID to your store ID.');
$modelId = getenv('FGA_MODEL_ID') ?: throw new RuntimeException('Set FGA_MODEL_ID to your model ID.');

// A client whose messages are in Spanish
$client = new Client(
    url: getenv('FGA_API_URL') ?: 'http://localhost:8080',
    language: Language::Spanish,
);

$grant = tuples(tuple('user:anne', 'viewer', 'document:report'));

$client->writeTuples(store: $storeId, model: $modelId, writes: $grant)->unwrap();

// Writing the same tuple again is refused
$client->writeTuples(store: $storeId, model: $modelId, writes: $grant)
    ->failure(function (Throwable $error): void {
        echo "Error (Spanish): {$error->getMessage()}\n";

        // The error kind is the same in every language
        if ($error instanceof NetworkException && NetworkError::Invalid === $error->kind()) {
            echo "✓ Duplicate write detected\n";
        }
    });

// The same refusal from a client that speaks French
$frenchClient = new Client(
    url: getenv('FGA_API_URL') ?: 'http://localhost:8080',
    language: Language::French,
);

$frenchClient->writeTuples(store: $storeId, model: $modelId, writes: $grant)
    ->failure(function (Throwable $error): void {
        echo "Error (French): {$error->getMessage()}\n";
    });
```

The client's language applies during that client's calls. The server's explanation stays in English, and an exception thrown outside a client call, such as by `tuple()`, uses the default language.


<p><br /></p>

## What's next

After writing tuples to grant permissions, you'll want to verify those permissions are working correctly. The [Queries](Queries) guide covers how to check permissions, list user access, and discover relationships using the tuples you've created.
