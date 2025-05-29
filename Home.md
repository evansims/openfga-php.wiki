---
title: OpenFGA PHP SDK Documentation
description: Official PHP SDK for OpenFGA - Fine-grained authorization made simple
---

# OpenFGA PHP SDK Documentation

The OpenFGA PHP SDK provides a convenient way to interact with [OpenFGA](openfga.dev), a high-performance and flexible authorization/permission engine built on Google Zanzibar.

## Quick Start

Get up and running with fine-grained authorization in your PHP application:

- 📚 **[Getting Started Guide](GettingStarted)** - Installation, setup, and your first authorization check
- 🔐 **[Authentication](Authentication)** - Configure API credentials and access tokens
- 🏪 **[Stores](Stores)** - Create and manage authorization stores
- 📝 **[Authorization Models](AuthorizationModels)** - Define your permission rules
- 🔍 **[Queries](Queries)** - Check permissions and expand relationships
- 📊 **[Relationship Tuples](RelationshipTuples)** - Manage user-resource relationships
- 🎯 **[Results](Results)** - Handle success and failure responses

## API Reference

Comprehensive documentation for all SDK classes and methods:

- **[Client](Client)** - Main SDK client interface
- **[Models]()** - Data structures and domain objects
- **[Requests]()** - API request builders
- **[Responses]()** - API response objects
- **[Exceptions]()** - Error handling and exception types

## Features

- ✅ **PHP 8.3+** - Modern PHP with strict typing
- ✅ **Result Pattern** - Elegant error handling without exceptions
- ✅ **PSR Compliant** - Works with any PSR-7/17/18 HTTP implementation
- ✅ **Type Safe** - Full type hints and IDE support
- ✅ **DSL Support** - Human-readable authorization model syntax
- ✅ **Comprehensive** - Complete OpenFGA API coverage

## Installation

```bash
composer require evansims/openfga-php
```

## Quick Example

```php
use OpenFGA\SDK\Client;
use OpenFGA\SDK\ClientConfiguration;

// Configure the client
$config = new ClientConfiguration([
    'apiUrl' => 'https://api.fga.example',
    'storeId' => 'your-store-id',
    'authorizationModelId' => 'your-model-id'
]);

$client = new Client($config);

// Check if a user can read a document
$result = $client->check([
    'user' => 'user:alice',
    'relation' => 'reader', 
    'object' => 'document:readme'
]);

$result->success(fn($response) => $response->getAllowed())
       ->failure(fn($error) => throw $error)
       ->unwrap(); // true or false
```

## Need Help?

- 📖 **[OpenFGA Documentation](docs)** - Learn authorization concepts
- 🐛 **[Report Issues](issues)** - Found a bug or need a feature?
- 💬 **[Community Discord](8naAwQfWN6)** - Join the OpenFGA community

---

*This SDK is community-maintained and not officially supported by OpenFGA.*