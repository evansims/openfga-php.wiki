**Authorization models are your permission blueprint.** They define what types of things exist in your system and how they relate to each other. Think database schema, but for permissions.


<p><br /></p>

## Prerequisites

The examples in this guide assume you have the following setup:

```php
use OpenFGA\Client;

// Initialize the client
$client = new Client(url: $_ENV['FGA_API_URL'] ?? 'http://localhost:8080');

// Store and model identifiers from your configuration
$storeId = 'your-store-id';
$modelId = 'your-model-id';
```


<p><br /></p>

## Building your first model

Let's jump right into building a document sharing system. Here's what we want:

- Users can own, edit, or view documents
- Owners can do everything
- Editors can edit and view
- Viewers can only view

We'll define this model using OpenFGA's [DSL](https://openfga.dev/docs-configuration-language) format:

```yaml
model
  schema 1.1

type user

type document
  relations
    define owner: [user]
    define editor: [user] or owner
    define viewer: [user] or editor
```

The `or` keyword creates inheritance - owners automatically become editors, and editors automatically become viewers.


<p><br /></p>

## Creating your model

Use the SDK's `dsl` [helper](../Features-Helpers) to create a model, then use the `model` [helper](../Features-Helpers) to commit the model to the OpenFGA server:

```php
use function OpenFGA\{dsl, model};

$dsl = <<<DSL
model
  schema 1.1

type user

type document
  relations
    define owner: [user]
    define editor: [user] or owner
    define viewer: [user] or editor
DSL;

// Transform DSL to model object using the dsl() helper
$model = dsl(
  client: $client,
  dsl: $dsl,
);

// Commit the model to the server using the model() helper
$modelId = model(
  client: $client,
  store $storeId,
  model: $model,
);
```

Save that returned `$modelId` — you'll need it for future API calls.


<p><br /></p>

## Common patterns


<br />

### Direct assignment

The simplest relationship - a user directly has a role:

```yaml
type document
  relations
    define owner: [user]
```

This lets you write tuples like `user:alice owner document:readme`.


<br />

### Computed relations

Relations that inherit from other relations:

```yaml
type document
  relations
    define owner: [user]
    define editor: owner  // All owners are editors
    define viewer: editor // All editors are viewers
```


<br />

### Union relations

Multiple ways to get the same permission:

```yaml
type document
  relations
    define owner: [user]
    define editor: [user] or owner     // Direct editors OR owners
    define viewer: [user] or editor    // Direct viewers OR editors
```


<br />

### Hierarchical permissions

Inherit permissions from parent objects:

```yaml
type folder
  relations
    define owner: [user]
    define viewer: [user] or owner

type document
  relations
    define parent: [folder]
    define owner: [user]
    define viewer: [user] or owner or viewer from parent
```

Now documents inherit viewer permissions from their parent folder.


<br />

### Group membership

Users belong to groups, groups have permissions:

```yaml
type user

type group
  relations
    define member: [user]

type document
  relations
    define owner: [user, group#member]
    define viewer: [user, group#member] or owner
```

The `group#member` syntax means "users who are members of the group".


<p><br /></p>

## Working with conditions

Add context-aware permissions using conditions:

```yaml
type document
  relations
    define viewer: [user with valid_ip]
    define editor: [user with business_hours]
```

Define conditions when creating your model:

```php
use OpenFGA\Models\{Condition, ConditionParameter};
use OpenFGA\Models\Collections\{Conditions, ConditionParameters};
use OpenFGA\Responses\CreateAuthorizationModelResponse;

$conditions = new Conditions([
    new Condition(
        name: 'valid_ip',
        expression: 'ip_address in allowed_ips',
        parameters: new ConditionParameters([
            new ConditionParameter(
                name: 'allowed_ips',
                typeName: 'list'
            )
        ])
    )
]);

$modelId = $client->createAuthorizationModel(
    store: $storeId,
    typeDefinitions: $model->getTypeDefinitions(),
    conditions: $conditions
)
  ->rethrow()
  ->unwrap(fn(CreateAuthorizationModelResponse $response) => $response->getModel());
```


<p><br /></p>

## Using models in your application


<br />

### Check permissions

The `allowed` [helper](../Features-Helpers#checking-permissions) provides a convenient shorthand for checking permissions, and returns a boolean:

```php
use function OpenFGA\{allowed, tuple};

$canView = allowed(
  client: $client,
  store: $storeId,
  model: $modelId,
  tuple: tuple(
    user: 'user:alice',
    relation: 'viewer',
    object: 'document:readme',
  ),
);

if ($canView) {
  echo 'Alice can view the readme';
}
```

If you need greater control over the operation, use the Client `check` method directly:

```php
use function OpenFGA\{success, failure, tuple};

$canView = false;
$result = $client->check(
    store: $storeId,
    model: $modelId,
    tuple: tuple(
        user: 'user:alice',
        relation: 'viewer',
        object: 'document:readme',
    )
);

failure($result, function ($error) {
    echo "Error: " . $error->getMessage() . "\n";
});

success($result, function ($value) use (&$canView) {
    $canView = $value->getAllowed();
});

if ($canView) {
    echo 'Alice can view the readme';
}
```


<br />

### List user's objects

The `objects` [helper](../Features-Helpers#listing-objects) provides a convenient shorthand for listing user's objects, and returns an array of object identifiers:

```php
use function OpenFGA\objects;

$objects = objects(
    client: $client,
    store: $storeId,
    model: $modelId,
    type: 'document',
    relation: 'viewer',
    user: 'user:alice',
);

echo "Alice can view the following documents:\n";

foreach ($objects as $object) {
    echo $object . "\n";
}
```

If you need greater control over the operation, use the Client `streamedListObjects` or `listObjects` methods directly:

```php
use function OpenFGA\{success, failure};

$objects = [];
$result = $client->streamedListObjects(
    store: $storeId,
    model: $modelId,
    type: 'document',
    relation: 'viewer',
    user: 'user:alice',
);

failure($result, function ($error) {
    echo "Error: " . $error->getMessage() . "\n";
});

success($result, function ($value) use (&$objects) {
    $objects = $value->getObjects();
});

echo "Alice can view the following documents:\n";

foreach ($objects as $object) {
    echo $object . "\n";
}
```


<p><br /></p>

## Advanced patterns


<br />

### Multi-tenant systems

Each tenant has their own workspace:

```yaml
type user

type tenant
  relations
    define member: [user]
    define admin: [user]

type document
  relations
    define tenant: [tenant]
    define owner: [user] and member from tenant
    define viewer: [user] and member from tenant
```

The `and` keyword requires both conditions - users must be both assigned the role AND be members of the tenant.


<br />

### Approval workflows

Documents need approval before publishing:

```yaml
type document
  relations
    define owner: [user]
    define editor: [user] or owner
    define approver: [user]
    define can_publish: approver and owner
    define viewer: [user] or can_publish
```


<br />

### Time-based access

```yaml
type document
  relations
    define owner: [user]
    define viewer: [user with during_work_hours] or owner
```


<br />

### Nested resources

Permissions flow down through resource hierarchies:

```yaml
type organization
  relations
    define admin: [user]
    define member: [user] or admin

type project
  relations
    define organization: [organization]
    define admin: [user] or admin from organization
    define member: [user] or member from organization

type document
  relations
    define project: [project]
    define editor: [user] or admin from project
    define viewer: [user] or member from project
```


<p><br /></p>

## Managing models


<br />

### List all models

The `models` helper provides a convenient, self-paginated method for retrieving all the authorization models in a store:

```php
use function OpenFGA\models;

$models = models(client: $client, store: $storeId);

foreach ($models as $model) {
    echo "Model ID: " . $model->getId() . "\n";
}
```

Alternatively you can call the Client `listAuthorizationModels` method directly:

```php
$models = [];
$continuationToken = null;
do {
    $response = $client->listAuthorizationModels(
        store: $storeId,
        pageSize: 10,
        continuationToken: $continuationToken,
    )->unwrap();

    foreach ($response->getModels() as $model) {
        $models[] = $model;
    }

    $continuationToken = $response->getContinuationToken();
} while (null !== $continuationToken);

foreach ($models as $model) {
    echo "Model ID: " . $model->getId() . "\n";
}
```


<br />

### Get a specific model

```php
$model = $client->getAuthorizationModel(
    store: $storeId,
    model: $modelId
)->unwrap()->getModel();

// Convert back to DSL
echo $model->dsl();
```


<p><br /></p>

## Troubleshooting Common Issues


<br />

### "My permissions aren't working as expected"

- Use [`expand()`](Queries#expand-relationships-debugging) to see the permission tree
- Check if you're using the correct model ID in your checks
- Verify your authorization model DSL syntax


<br />

### "Users have too many permissions"

- Check for unintended `or` relationships in your model
- Review inheritance patterns - owners might inherit editor/viewer permissions
- Use [assertions](Assertions) to test expected vs actual permissions


<br />

### "Users don't have enough permissions"

- Verify relationships are written correctly as [tuples](Tuples)
- Check if you're [querying](Queries) with the right object/relation names
- Use [`readTuples()`](Tuples#reading-existing-permissions) to see what permissions exist


<p><br /></p>

## What's Next?

Once you've created your authorization model, it's crucial to test it thoroughly. The [Assertions guide](Assertions) shows you how to write comprehensive tests for your authorization models, ensuring they behave exactly as expected before deploying to production.
