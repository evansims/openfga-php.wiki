**Stores can be thought of as your authorization database.** They contain your permission rules, user relationships, and everything needed to answer "can this user do that?" Every OpenFGA operation happens within a store, making them the foundation of your authorization system.


<p><br /></p>

## Prerequisites

The examples in this guide assume you have the following setup:

```php
<?php

declare(strict_types=1);

use OpenFGA\Client;

// Initialize the OpenFGA client
$client = new Client(
    url: $_ENV['FGA_API_URL'] ?? 'http://localhost:8080',
);
```


<p><br /></p>

## What are stores

A store holds three things:

- [Authorization models](Models) - your permission rules
- [Relationship tuples](Tuples) - who can do what
- [Assertions](Assertions) - tests to verify everything works


<p><br /></p>

## Single application setup

For a typical application, create one store per environment:

```php
// Create a store using the client directly
$storeResult = $client->createStore(name: 'my-application');

if ($storeResult->succeeded()) {
    $store = $storeResult->unwrap();
    echo "Created store: {$store->getId()}\n";
    echo "Store name: {$store->getName()}\n";
} else {
    echo "Error creating store: {$storeResult->getError()->getMessage()}\n";
}
```

Save that `$storeId` in your environment configuration. You'll need it for future API calls.


<p><br /></p>

## Multi-tenant patterns

For SaaS applications, create a store per customer to ensure complete data isolation:

```php
<?php

declare(strict_types=1);

use OpenFGA\Client;

use function OpenFGA\store;

// Multi-tenant pattern - one store per customer/tenant
final class TenantStoreManager
{
    private array $storeCache = [];

    public function __construct(
        private Client $client,
    ) {
    }

    public function getStoreForTenant(string $tenantId): string
    {
        if (! isset($this->storeCache[$tenantId])) {
            // Create or retrieve store for this tenant
            $storeName = "tenant-{$tenantId}";
            $this->storeCache[$tenantId] = store($storeName, $this->client);
        }

        return $this->storeCache[$tenantId];
    }

    public function getStoreIdForTenant(string $tenantId): string
    {
        return $this->getStoreForTenant($tenantId);
    }
}

// Example usage
$client = new Client(
    url: $_ENV['FGA_API_URL'] ?? 'http://localhost:8080',
);

$tenantManager = new TenantStoreManager($client);

// Get store for ACME Corp
$acmeStoreId = $tenantManager->getStoreIdForTenant('acme-corp');
echo "Created store for ACME Corp: {$acmeStoreId}\n";
```


<p><br /></p>

## Environment separation

Keep your environments completely isolated:

```php
function createEnvironmentStore(Client $client, string $environment, array $metadata = []): string
{
    $storeName = sprintf('app-%s-%s', $environment, date('Y-m-d'));

    $result = $client->createStore(
        name: $storeName,
        metadata: array_merge([
            'environment' => $environment,
            'created_at' => date('c'),
            'version' => $_ENV['APP_VERSION'] ?? 'unknown',
        ], $metadata),
    );

    if ($result->succeeded()) {
        return $result->unwrap()->getId();
    }

    throw new RuntimeException('Failed to create store: ' . $result->getError()->getMessage());
}
```


<p><br /></p>

## Store management

Finding and managing existing stores:

```php
// Store management - list all stores
$result = $client->listStores();

if ($result->succeeded()) {
    $stores = $result->unwrap()->getStores();

    echo 'Available stores:
';

    foreach ($stores as $store) {
        echo "- {$store->getName()} (ID: {$store->getId()})
";
        echo "  Created: {$store->getCreatedAt()->format('Y-m-d H:i:s')}
";
        echo "  Updated: {$store->getUpdatedAt()->format('Y-m-d H:i:s')}

";
    }
```

For pagination with many stores:

```php

// Pagination with continuation tokens
$stores = [];
$continuationToken = null;

do {
    $result = $client->listStores(
        pageSize: 10,
        continuationToken: $continuationToken,
    );

    if ($result->succeeded()) {
        $response = $result->unwrap();

        foreach ($response->getStores() as $store) {
            $stores[] = $store;
        }
        $continuationToken = $response->getContinuationToken();
    } else {
        break;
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
