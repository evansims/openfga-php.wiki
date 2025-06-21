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

```php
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
        tuple('user:anne', 'viewer', 'document:planning-doc'),
        tuple('user:bob', 'editor', 'document:planning-doc'),
    ),
    client: $client,
    store: $storeId,
    model: $modelId,
);
```


<p><br /></p>

## Removing Permissions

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
        tuple('user:anne', 'viewer', 'document:planning-doc'),
        tuple('user:bob', 'editor', 'document:planning-doc'),
    ),
    client: $client,
    store: $storeId,
    model: $modelId,
);
```


<p><br /></p>

## Bulk Operations

Use the `writes` helper to handle multiple permission changes in one transaction:

```php
// Bulk operations using the writes() helper
writes(
    $client,
    writes: tuples(
        // Add anne as viewer
        tuple('user:anne', 'viewer', 'document:roadmap'),
        // Add bob as editor
        tuple('user:bob', 'editor', 'document:roadmap'),
        // Make alice the owner
        tuple('user:alice', 'owner', 'document:roadmap'),
    ),
    store: $storeId,
    model: $modelId,
);

echo "✓ Bulk write completed successfully\n";
```


<p><br /></p>

## Reading Existing Permissions

Use the `read` [helper](../Features-Helpers) to check what permissions exist:

```php
use function OpenFGA\{read};

// Reading all tuples for a specific object
$tuples = read(
    client: $client,
    store: $storeId,
);

echo "Permissions for planning-doc:\n";

foreach ($tuples as $tuple) {
    if ('document:planning-doc' === $tuple->getObject()) {
        echo "- {$tuple->getUser()} has {$tuple->getRelation()} access\n";
    }
}
```

Alternatively, use the Client's `readTuples` method for more control:

```php
// Reading permissions by user
$userResult = $client->readTuples(
    store: $storeId,
);

echo "\nAnne's permissions:\n";

if ($userResult->succeeded()) {
    $response = $userResult->unwrap();

    foreach ($response->getTuples() as $tuple) {
        if ('user:anne' === $tuple->getKey()->getUser()) {
            echo "- {$tuple->getKey()->getRelation()} on {$tuple->getKey()->getObject()}\n";
        }
    }
}
```

```php
// Find all documents a user can edit
$editableResult = $client->readTuples(
    store: $storeId,
);

echo "\nDocuments Bob can edit:\n";

if ($editableResult->succeeded()) {
    $response = $editableResult->unwrap();

    foreach ($response->getTuples() as $tuple) {
        if ('user:bob' === $tuple->getKey()->getUser()
            && 'editor' === $tuple->getKey()->getRelation()
            && str_starts_with($tuple->getKey()->getObject(), 'document:')) {
            echo "- {$tuple->getKey()->getObject()}\n";
        }
    }
}
```


<p><br /></p>

## Advanced Patterns

### Conditional Tuples

Use conditions to make permissions context-dependent:

```php
$result = $client->writeTuples(
    store: $storeId,
    model: $modelId,
    writes: tuples(
        tuple(
            'user:contractor',
            'viewer',
            'document:confidential-report',
            new Condition(
                name: 'business_hours',
                expression: '', // Expression is defined in the model
                context: [
                    'timezone' => 'America/New_York',
                    'start_hour' => 9,
                    'end_hour' => 17,
                ],
            ),
        ),
    ),
);

if ($result->succeeded()) {
    echo "✓ Contractor can view confidential report during business hours\n";
}
```


<br />

### Auditing Changes

Monitor permission changes over time for auditing:

```php
echo "Recent permission changes:\n";

// Use the client directly to avoid potential issues with the helper
$result = $client->listTupleChanges(
    store: $storeId,
    pageSize: 2, // Very small page size
);

if ($result->succeeded()) {
    $response = $result->unwrap();
    $changes = $response->getChanges();

    if (0 < count($changes)) {
        foreach ($changes as $change) {
            $tuple = $change->getTupleKey();
            $timestamp = $change->getTimestamp()->format('Y-m-d H:i:s');
            $operation = $change->getOperation()->value; // Get the string value of the enum

            echo "[{$timestamp}] {$operation}: {$tuple->getUser()} {$tuple->getRelation()} {$tuple->getObject()}\n";
        }
    } else {
        echo "No changes found in the store.\n";
    }
}
```


<br />

### Working with Groups

Use the `write` helper to grant permissions to groups instead of individual users:

```php
$result = write(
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

// Now Anne can edit the technical specs because she's a member of the engineering team
// Let's verify this:
```

Now Anne can edit the technical specs because she's a member of the engineering team.

For checking permissions and querying relationships, see [Queries](Queries).


<p><br /></p>

## Error Handling with Tuples

The SDK has a powerful enum-based exception handling system that allows you to handle errors in a type-safe way.

```php
    // Use result helper for cleaner error handling
    return result(fn () => write(
        tuple("user:{$userId}", $role, "document:{$documentId}"),
        $client,
        $storeId,
        $modelId,
    ))
        ->success(function () use ($userId, $documentId, $role): void {
            echo "✓ Access granted: {$userId} as {$role} on {$documentId}\n";
        })
        ->then(fn () => true)
        ->failure(function (Throwable $error): void {
            // Enum-based error handling with match expression
            if ($error instanceof ClientException) {
                match ($error->getError()) {
                    // Handle validation errors specifically
                    ClientError::Validation => print (
                        '⚠️  Validation error granting access: ' .
                        json_encode($error->getContext()) . PHP_EOL
                    ),

                    // Handle authorization model mismatches
                    ClientError::InvalidConfiguration => print (
                        "❌ Model configuration error: {$error->getMessage()}\n"
                    ),

                    // Default case for other client errors
                    default => print (
                        "❌ Failed to grant access: {$error->getError()->name}\n"
                    ),
                };
            } else {
                // Handle unexpected errors
                print "❌ Unexpected error: {$error->getMessage()}\n";
            }
        })
        ->unwrap();
}

// Usage example
$success = addUserToDocument($client, $storeId, $modelId, 'anne', 'budget-2024', 'editor');

if ($success) {
    echo "Permission successfully granted!\n";
}
```


<br />

### Supporting Multiple Languages

The error messages from tuple operations will automatically use the language configured in your client:

```php
    // This will throw a validation exception because of invalid identifier format
    $tupleKey = tuple('user: anne', 'viewer', 'document:report');
} catch (ClientException $e) {
    // The error message will be in Spanish
    echo "Error (Spanish): {$e->getMessage()}\n";

    // But the error enum remains the same for consistent handling
    if (ClientError::Validation === $e->kind()) {
        echo 'Validation error detected
';
    }
}

// Switch to French for another example
$frenchClient = new Client(
    url: $_ENV['FGA_API_URL'] ?? 'http://localhost:8080',
    language: Language::French,
);

```


<p><br /></p>

## What's Next?

After writing tuples to grant permissions, you'll want to verify those permissions are working correctly. The [Queries](Queries) guide covers how to check permissions, list user access, and discover relationships using the tuples you've created.
