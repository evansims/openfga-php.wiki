**Stores can be thought of as your authorization database.** They contain your permission rules, user relationships, and everything needed to answer "can this user do that?" Every OpenFGA operation happens within a store, making them the foundation of your authorization system.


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
```


<p><br /></p>

## Single application setup

For a typical application, create one store per environment. `createStore()` returns a `Success` holding the new store, or a `Failure` when it can't create one:

```php
use OpenFGA\Models\Store;

use function OpenFGA\{failure, success};

$result = $client->createStore(name: 'my-app-store');

failure($result, function (Throwable $e): void {
    throw new RuntimeException("Error creating store: {$e->getMessage()}");
});

success($result, function (Store $store): void {
    echo "Created store: {$store->getId()}\n";
    echo "Store name: {$store->getName()}\n";
});
```

Save the store ID in your environment configuration. You'll need it for future API calls.


<p><br /></p>

## Multi-tenant patterns

For SaaS applications, create a store per customer to ensure complete data isolation.

OpenFGA doesn't require store names to be unique, so calling `createStore()` twice with one name gives you two stores. Look the store up by name first, and create it only when it's missing:

```php
use function OpenFGA\store;

final class TenantStoreManager
{
    /**
     * @var array<string, string>
     */
    private array $storeIds = [];

    public function __construct(
        private readonly Client $client,
    ) {
    }

    public function getStoreForTenant(string $tenantId): string
    {
        return $this->storeIds[$tenantId] ??= $this->findOrCreateStore("tenant-{$tenantId}");
    }

    private function findOrCreateStore(string $name): string
    {
        $existing = $this->client->listStores(name: $name)->unwrap()->getStores()->first();

        return $existing?->getId() ?? store(name: $name, client: $this->client);
    }
}

$tenantManager = new TenantStoreManager(client: $client);

$acmeStoreId = $tenantManager->getStoreForTenant(tenantId: 'acme-corp');
echo "Store for ACME Corp: {$acmeStoreId}\n";
```

The `store()` [helper](Helpers#creating-stores) creates a store and returns its ID, and throws when it can't create one. The manager's cache lasts only as long as the PHP process, so keep each tenant's store ID with the tenant's own record once you have it.


<p><br /></p>

## Environment separation

Give each environment its own store, so a test in staging can never change who has access in production. Looking each one up by name makes this safe to run again: a second run finds the stores the first one created.

```php
use function OpenFGA\store;

function storeForEnvironment(Client $client, string $environment): string
{
    $name = "document-system-{$environment}";
    $existing = $client->listStores(name: $name)->unwrap()->getStores()->first();

    return $existing?->getId() ?? store(name: $name, client: $client);
}

foreach (['development', 'staging', 'production'] as $environment) {
    $storeId = storeForEnvironment(client: $client, environment: $environment);
    echo "FGA_STORE_ID for {$environment}: {$storeId}\n";
}
```

If several stores share an environment's name, `storeForEnvironment()` uses the first one `listStores()` returns.


<p><br /></p>

## Store management

### List stores

`listStores()` returns one page of stores:

```php
$stores = $client->listStores()->unwrap()->getStores();

echo "Available stores:\n";

foreach ($stores as $store) {
    echo "- {$store->getName()} (ID: {$store->getId()})\n";
    echo "  Created: {$store->getCreatedAt()->format('Y-m-d H:i:s')}\n";
}
```


<br />

### Find a store by name

Pass `name` to get only the stores with exactly that name. Because names can repeat, you can get more than one:

```php
$matches = $client->listStores(name: 'document-system-production')->unwrap()->getStores();

foreach ($matches as $store) {
    echo "Found {$store->getName()}: {$store->getId()}\n";
}
```


<br />

### Delete a store

`deleteStore()` fails with a `NetworkException` when the store doesn't exist. A deleted store no longer appears in `listStores()`, and `getStore()` fails for it:

```php
$retired = [];
$continuationToken = null;

do {
    $response = $client->listStores(
        name: 'document-system-preview',
        continuationToken: $continuationToken,
    )->unwrap();

    foreach ($response->getStores() as $store) {
        $retired[] = $store;
    }

    $continuationToken = $response->getContinuationToken();
} while (null !== $continuationToken);

foreach ($retired as $store) {
    $client->deleteStore(store: $store)->unwrap();
    echo "Deleted {$store->getName()} (ID: {$store->getId()})\n";
}
```

This deletes every store with that name. It reads every page of them before it deletes any, because deleting while you page through them can change the pages still to come. Names can repeat, so in production delete by the store ID you saved instead.

The server can still answer checks and reads for a deleted store's ID, so don't rely on deleting a store to revoke access. Remove the ID from your configuration as well.


<br />

### Page through every store

To walk through every store, pass each page's continuation token to the next call. On the last page, `getContinuationToken()` returns `null`:

```php
$stores = [];
$continuationToken = null;

do {
    $response = $client->listStores(
        pageSize: 10,
        continuationToken: $continuationToken,
    )->unwrap();

    foreach ($response->getStores() as $store) {
        $stores[] = $store;
    }

    $continuationToken = $response->getContinuationToken();
} while (null !== $continuationToken);

echo 'Total stores: ' . count($stores) . "\n";
```


<p><br /></p>

## Best practices

**When to use multiple stores:**

- Different environments (dev/staging/production)
- Different customers in SaaS apps
- Different applications with no shared permissions
- Compliance requirements

**When to use a single store:**

- Different user roles (model them as relations)
- Different features in the same app (use object types)
- A new version of your model (write it to the same store; the store keeps every version)

**Pro tips:**

- Start with one store per environment
- Save store IDs in your configuration
- Look a store up by name before you create it
- Document which team owns each store
