Build your first authorization system in under 10 minutes. You'll install the SDK, connect to OpenFGA, and check your first permission.

## Prerequisites

**Required:**

- PHP 8.3+ and Composer
- An [OpenFGA](https:/-openfga.dev) server (local or remote)
- [PSR-7](https://packagist.org/providers/psr-http-message-implementation), [PSR-17](https://packagist.org/providers/psr-http-factory-implementation) and [PSR-18](https://packagist.org/providers/psr-http-client-implementation) implimentations

**Common imports for examples:**
Most examples in this guide use these imports:

```php
<?php

use OpenFGA\Client;
use function OpenFGA\{store, dsl, model, tuple, tuples, write, allowed};
```

## Anatomy of Authorization

Authorization with OpenFGA boils down to three things:

- A [store](Stores), which acts ike a database for your permissions.
- An [authorization model](Models), which defines what permissions exist. Like "documents can have viewers and editors."
- The [relationships](Tuples), which establish specific permissions between users and resources. Like "Alice can view document:readme."

With these, you can query OpenFGA to answer questions like "can Alice edit this document?"

## Quickstart

### 1. Start OpenFGA

The quickeast method is Docker — one command gets you up and running:

```bash
docker run -d -p 8080:8080 --name openfga openfga/openfga run
```

Your server is now accessible at `http://localhost:8080`.

### 2. Install the SDK

Use Composer to add the SDK to your application:

```bash
composer require evansims/openfga-php
```

### 3. Integrate the SDK

#### 3.1. Create a Client

Begin integrating the SDK by initialiazing an SDK Client in your application:

```php
$client = new Client(url: 'http://localhost:8080');
```

In a production environment you'll want [authentication](Authentication) and [error handling](Results).

#### 3.2. Create a Store

```php
$storeId = store($client, 'example-document-system');
echo "Created store: {$storeId}\n";
```

#### 3.3 Define a Model

```php
$dsl = <<<DSL
model
  schema 1.1

type user

type document
  relations
    define viewer: [user]
    define editor: [user]
DSL;

$model = dsl($client, $dsl);
```

#### 3.4 Create a Model

```php
$modelId = model($client, $storeId, $model);

echo "Created model: {$modelId}\n";
```

#### 3.5 Grant Permission

```php
write(
    client: $client,
    store: $storeId,
    model: $modelId,
    tuples: tuple('user:alice', 'viewer', 'document:readme')
);

echo "Granted alice viewer permission on readme\n";
```

#### 3.6 Check Permission

```php
$canView = allowed(
    client: $client,
    store: $storeId,
    model: $modelId,
    tuple: tuple('user:alice', 'viewer', 'document:readme')
);

echo $canView ? "✅ Alice can view readme" : "❌ Access denied";
```

### 4. **Run the Example**

1. Make sure your OpenFGA server is running
2. Save the code as `example.php`
3. Run `php example.php`
