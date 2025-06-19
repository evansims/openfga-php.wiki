This guide shows you how to configure the SDK for various authentication methods and use cases.


<p><br /></p>

## Configurations

### Client Credentials (OIDC)

This is the recommended authentication method when using the SDK with [Auth0 FGA](https://auth0.com-fine-grained-authorization). The SDK handles OAuth token management automatically.

```php
<?php

declare(strict_types=1);

use OpenFGA\Authentication\ClientCredentialAuthentication;
use OpenFGA\Client;

// Check if required environment variables are set
if (! isset($_ENV['FGA_CLIENT_ID']) || ! isset($_ENV['FGA_CLIENT_SECRET']) || ! isset($_ENV['FGA_ISSUER']) || ! isset($_ENV['FGA_AUDIENCE'])) {
    echo "Client credentials authentication requires FGA_CLIENT_ID, FGA_CLIENT_SECRET, FGA_ISSUER, and FGA_AUDIENCE environment variables\n";

    exit(0);
}

$client = new Client(
    url: $_ENV['FGA_API_URL'] ?? 'http://localhost:8080',
    authentication: new ClientCredentialAuthentication(
        clientId: $_ENV['FGA_CLIENT_ID'],
        clientSecret: $_ENV['FGA_CLIENT_SECRET'],
        issuer: $_ENV['FGA_ISSUER'],
        audience: $_ENV['FGA_AUDIENCE'],
    ),
);

echo "Client configured with OAuth2 client credentials authentication\n";
```

**Environment variables:**

```bash
FGA_API_URL=https://api.us1.fga.dev
FGA_CLIENT_ID=your_client_id
FGA_CLIENT_SECRET=your_client_secret
FGA_ISSUER=https://your-tenant.us.auth0.com/oauth/token
FGA_AUDIENCE=https://api.us1.fga.dev/
```


<br />

### Pre-Shared Keys (API Tokens)

For simpler setups or self-hosted OpenFGA instances that support API tokens:

```php
<?php

declare(strict_types=1);

use OpenFGA\Authentication\TokenAuthentication;
use OpenFGA\Client;

// Check if required environment variable is set
if (! isset($_ENV['FGA_API_TOKEN'])) {
    echo "Pre-shared key authentication requires FGA_API_TOKEN environment variable\n";

    exit(0);
}

$client = new Client(
    url: $_ENV['FGA_API_URL'] ?? 'http://localhost:8080',
    authentication: new TokenAuthentication($_ENV['FGA_API_TOKEN']),
);

echo "Client configured with pre-shared key authentication\n";
```

**Environment variables:**

```bash
FGA_API_URL=https://your-openfga-server.com
FGA_API_TOKEN=your_api_token
```


<p><br /></p>

## Troubleshooting

### Authentication failed

- Verify your environment variables are set correctly
- Check that your client ID and secret are valid
- Ensure the issuer URL includes the full path (for example `/oauth/token`)


<br />

### Token expired errors

The SDK automatically refreshes tokens for Client Credentials authentication. If you're seeing expired token errors:

- Check your system clock is accurate
- Verify the audience URL matches your OpenFGA API endpoint exactly


<br />

### Local development issues

If authentication isn't working locally:

- Confirm your OpenFGA server allows unauthenticated requests
- Check the server logs for authentication requirements


<br />

### Handling authentication errors

For comprehensive error handling patterns including authentication failures, see the **Results** guide which covers specific error handling for authentication errors.


<br />

### Environment variable loading

Use a package like [vlucas/phpdotenv](https://github.com/vlucas-phpdotenv) for development:

```php
if (file_exists(__DIR__ . '/.env')) {
    $dotenv = Dotenv\Dotenv::createImmutable(__DIR__);
    $dotenv->load();
}
```
