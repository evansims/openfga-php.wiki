This guide takes you through building your first authorization. You'll install the SDK, connect to OpenFGA, and check your first permission.


<p><br /></p>

## Prerequisites

- PHP 8.3+ and Composer
- An [OpenFGA](https://openfga.dev) server (local or remote)
- A [PSR-7](https://packagist.org/providers/psr/http-message-implementation), [PSR-17](https://packagist.org/providers/psr/http-factory-implementation) and [PSR-18](https://packagist.org/providers/psr/http-client-implementation) implementation, such as Guzzle


<p><br /></p>

## Anatomy of authorization

Authorization with OpenFGA boils down to three things:

- A [store](Stores), which acts like a database for your permissions.
- An [authorization model](Models), which defines what permissions exist. Like "documents can have viewers and editors."
- The [relationship tuples](Tuples), which establish specific permissions between users and resources. Like "Alice can view document:readme."

With those elements in place, you can then use [permission queries](Queries) to have OpenFGA answer questions like "can Alice edit this document?"


<p><br /></p>

## Quickstart

### 1. Start OpenFGA

The quickest method is Docker—one command gets you up and running:

```bash
docker run -d -p 127.0.0.1:8080:8080 --name openfga openfga/openfga run
```

Your server is now accessible at `http://localhost:8080`. It takes no credentials, so the `127.0.0.1` in the command keeps it reachable from your machine only.


<br />

### 2. Install the SDK

Use Composer to add the SDK to your application, together with an HTTP client if your application doesn't have one yet:

```bash
composer require evansims/openfga-php guzzlehttp/guzzle
```

Composer refuses to install the SDK on its own when nothing in your project provides a PSR-18 HTTP client. [Installation](Installation) lists other clients you can use.


<br />

### 3. Integrate the SDK

#### 3.1. Create a client

Begin integrating the SDK by initializing an SDK Client in your application:

```php
<?php

declare(strict_types=1);

// intro
use OpenFGA\Client;

use function OpenFGA\{allowed, dsl, model, store, tuple, write};

$client = new Client(
    url: getenv('FGA_API_URL') ?: 'http://localhost:8080',
);

```

In a production environment you'll want [authentication](Authentication) and [error handling](Results). The helpers in this guide, such as `store()` and `write()`, throw when a call fails.


<br />

#### 3.2. Create a store

```php
$storeId = store(
    name: 'example-document-system',
    client: $client,
);

echo "Created store: {$storeId}\n";
```


<br />

#### 3.3. Define a model

```php
$dsl = <<<'DSL'
    model
      schema 1.1

    type user

    type document
      relations
        define viewer: [user]
        define editor: [user]
    DSL;

$model = dsl(
    dsl: $dsl,
    client: $client,
);
```


<br />

#### 3.4. Create a model

```php
$modelId = model(
    model: $model,
    store: $storeId,
    client: $client,
);

echo "Created model: {$modelId}\n";
```


<br />

#### 3.5. Grant permission

```php
write(
    client: $client,
    store: $storeId,
    model: $modelId,
    tuples: tuple('user:alice', 'viewer', 'document:readme'),
);

echo "Granted alice viewer permission on readme\n";
```


<br />

#### 3.6. Check permission

```php
$canView = allowed(
    client: $client,
    store: $storeId,
    model: $modelId,
    tuple: tuple('user:alice', 'viewer', 'document:readme'),
);

echo $canView ? '✅ Alice can view readme' : '❌ Alice cannot view readme, or the check failed';
```

`allowed()` returns `false` when Alice has no access, and also when the check itself fails, for example because the server is down or the store ID is wrong. When you need to tell those apart, call `$client->check()` and handle its `Failure`, as [Results](Results) shows.


<br />

### 4. Run the example

1. Make sure your OpenFGA server is running
2. Create `example.php` in your project's root directory and paste the code from steps 3.1 to 3.6 into it, in order
3. Load the SDK through Composer's autoloader: add `require __DIR__ . '/vendor/autoload.php';` right after the `declare(strict_types=1);` line, so the top of the file reads like this, with the rest of step 3.1 below it:

```php
<?php

declare(strict_types=1);

require __DIR__ . '/vendor/autoload.php';
```

4. Run `php example.php`
