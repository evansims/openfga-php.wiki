This guide takes you through building your first authorization. You'll install the SDK, connect to OpenFGA, and check your first permission.


<p><br /></p>

## Prerequisites

- PHP 8.3+ and Composer
- An [OpenFGA](https:/-openfga.dev) server (local or remote)
- [PSR-7](https://packagist.org/providers/psr-http-message-implementation), [PSR-17](https://packagist.org/providers/psr-http-factory-implementation) and [PSR-18](https://packagist.org/providers/psr-http-client-implementation) implementations


<p><br /></p>

## Anatomy of Authorization

Authorization with OpenFGA boils down to three things:

- A [store](../Essentials-Stores), which acts like a database for your permissions.
- An [authorization model](../Essentials-Models), which defines what permissions exist. Like "documents can have viewers and editors."
- The [relationship tuples](../Essentials-Tuples), which establish specific permissions between users and resources. Like "Alice can view document:readme."

With those elements in place, you can then use [permission queries](../Essentials-Queries) to have OpenFGA answer questions like "can Alice edit this document?"


<p><br /></p>

## Quickstart

### 1. Start OpenFGA

The quickest method is Docker — one command gets you up and running:

```bash
docker run -d -p 8080:8080 --name openfga openfga/openfga run
```

Your server is now accessible at `http://localhost:8080`.


<br />

### 2. Install the SDK

Use Composer to add the SDK to your application:

```bash
composer require evansims/openfga-php
```

In some cases you may need to [install additional dependencies](Installation) for the SDK.


<br />

### 3. Integrate the SDK

#### 3.1. Create a Client

Begin integrating the SDK by initializing an SDK Client in your application:

<!-- ERROR: Snippet file not found: examples/snippets/introduction-quickstart.php:1-11 -->
```
// Snippet file not found: introduction-quickstart.php:1-11
```

In a production environment you'll want [authentication](Authentication) and [error handling](Results).


<br />

#### 3.2. Create a Store

<!-- ERROR: Snippet file not found: examples/snippets/introduction-quickstart.php:13-18 -->
```
// Snippet file not found: introduction-quickstart.php:13-18
```


<br />

#### 3.3 Define a Model

<!-- ERROR: Snippet file not found: examples/snippets/introduction-quickstart.php:20-35 -->
```
// Snippet file not found: introduction-quickstart.php:20-35
```


<br />

#### 3.4 Create a Model

<!-- ERROR: Snippet file not found: examples/snippets/introduction-quickstart.php:37-43 -->
```
// Snippet file not found: introduction-quickstart.php:37-43
```


<br />

#### 3.5 Grant Permission

<!-- ERROR: Snippet file not found: examples/snippets/introduction-quickstart.php:45-52 -->
```
// Snippet file not found: introduction-quickstart.php:45-52
```


<br />

#### 3.6 Check Permission

<!-- ERROR: Snippet file not found: examples/snippets/introduction-quickstart.php:54-61 -->
```
// Snippet file not found: introduction-quickstart.php:54-61
```


<br />

### 4. **Run the Example**

1. Make sure your OpenFGA server is running
2. Save the code as `example.php`
3. Run `php example.php`
