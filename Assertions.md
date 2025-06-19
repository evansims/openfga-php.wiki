**Assertions can be thought of as unit tests for your permission system.** They let you define what should and shouldn't be allowed, then verify your authorization model works correctly before deploying it to production.


<p><br /></p>

## Prerequisites

Before working with assertions, ensure you have the following setup:

```php
<?php

declare(strict_types=1);

use OpenFGA\Client;

// Initialize the OpenFGA client
$client = new Client(
    url: $_ENV['FGA_API_URL'] ?? 'http://localhost:8080',
);

// Store configuration
$storeId = $_ENV['FGA_STORE_ID'];
$modelId = $_ENV['FGA_MODEL_ID'];
```


<p><br /></p>

## What are assertions

Assertions are test cases that specify expected outcomes for permission checks. Each assertion says "user X should (or shouldn't) have permission Y on resource Z" and verifies this against your authorization model.


<p><br /></p>

## Writing your first test

Let's say you're building a document management system. You want to test that owners can edit documents but viewers cannot:

```php
// Write your first test
$result = $client->writeAssertions([
    // Document owners can edit their documents
    [
        'user' => 'user:alice',
        'relation' => 'can_edit',
        'object' => 'document:strategy',
        'expectation' => true,
    ],
    // Users without any relationship cannot edit
    [
        'user' => 'user:bob',
        'relation' => 'can_edit',
        'object' => 'document:strategy',
        'expectation' => false,
    ],
    // Viewers cannot edit documents
    [
        'user' => 'user:charlie',
        'relation' => 'can_edit',
        'object' => 'document:strategy',
        'expectation' => false,
    ],
]);

if ($result->succeeded()) {
    echo "✓ Assertions written successfully\n";
```


<p><br /></p>

## Testing permission inheritance

Complex authorization models often have inherited permissions. Test these relationships to ensure they work as expected:

```php

// Test permission inheritance
$result = $client->writeAssertions([
    // Team members can access workspace documents
    [
        'user' => 'user:alice',
        'relation' => 'can_view',
        'object' => 'document:q4-report',
        'expectation' => true,
    ],
    // Non-team members cannot access workspace documents
    [
        'user' => 'user:external',
        'relation' => 'can_view',
        'object' => 'document:q4-report',
        'expectation' => false,
    ],
    // Workspace admins can delete documents
    [
        'user' => 'user:admin',
        'relation' => 'can_delete',
        'object' => 'document:q4-report',
        'expectation' => true,
    ],
```


<p><br /></p>

## Testing edge cases

Test boundary conditions and special cases in your permission model:

```php

// Test edge cases
$edgeCases = $client->writeAssertions([
    // Users cannot edit their own profile indirectly through groups
    [
        'user' => 'user:alice',
        'relation' => 'can_edit',
        'object' => 'profile:alice',
        'expectation' => false,
    ],
    // Super admins can access all resources
    [
        'user' => 'user:superadmin',
        'relation' => 'can_manage',
        'object' => 'system:settings',
        'expectation' => true,
    ],
    // Deleted users lose all permissions
    [
        'user' => 'user:deleted_user',
        'relation' => 'can_view',
        'object' => 'document:any',
        'expectation' => false,
    ],
    // Service accounts have limited permissions
    [
        'user' => 'service:backup',
        'relation' => 'can_read',
        'object' => 'database:production',
        'expectation' => true,
    ],
    [
        'user' => 'service:backup',
        'relation' => 'can_write',
        'object' => 'database:production',
        'expectation' => false,
    ],
```


<p><br /></p>

## Managing test data

Organize your assertions logically and keep them maintainable:

```php
<?php

declare(strict_types=1);

use OpenFGA\Client;
use OpenFGA\Models\Assertion;

final class DocumentPermissionTests
{
    public function __construct(
        private Client $client,
    ) {
    }

    public function getAssertions(): array
    {
        return [
            // Owner permissions
            new Assertion(
                user: 'user:document_owner',
                relation: 'owner',
                object: 'document:strategy_2024',
                expectation: true,
            ),
            new Assertion(
                user: 'user:document_owner',
                relation: 'can_edit',
                object: 'document:strategy_2024',
                expectation: true,
            ),
            new Assertion(
                user: 'user:document_owner',
                relation: 'can_share',
                object: 'document:strategy_2024',
                expectation: true,
            ),

            // Editor permissions
            new Assertion(
                user: 'user:editor',
                relation: 'can_edit',
                object: 'document:strategy_2024',
                expectation: true,
            ),
            new Assertion(
                user: 'user:editor',
                relation: 'can_share',
                object: 'document:strategy_2024',
                expectation: false, // Editors cannot share
            ),

            // Viewer permissions
            new Assertion(
                user: 'user:viewer',
                relation: 'can_view',
                object: 'document:strategy_2024',
                expectation: true,
            ),
            new Assertion(
                user: 'user:viewer',
                relation: 'can_edit',
                object: 'document:strategy_2024',
                expectation: false,
            ),
        ];
    }
```


<p><br /></p>

## Best practices

**Start with critical paths**: test the most important permission checks first - admin access, user data privacy, billing permissions.

**Test both positive and negative cases**: don't just test what should work, test what should be blocked.

**Use realistic data**: test with actual user IDs, resource names, and permission types from your application.

**Update tests when models change**: assertions should evolve with your authorization model. Treat them like any other test suite.

**Validate before deployment**: run assertions in your CI/CD pipeline to catch permission regressions before they reach production.

```php

// Reading existing assertions
$assertions = $client->readAssertions()->unwrap();

echo "Current test assertions:\n";

foreach ($assertions->getAssertions() as $assertion) {
    $status = $assertion->getExpectation() ? '✓' : '✗';
    echo sprintf(
        "%s %s %s %s\n",
        $status,
        $assertion->getUser(),
        $assertion->getRelation(),
        $assertion->getObject(),
```


<p><br /></p>

## CI/CD Integration

Integrate assertion testing into your deployment pipeline to catch permission regressions before they reach production.


<br />

### GitHub Actions Example

```yaml
# .github/workflows/authorization-tests.yml
name: Authorization Model Tests

on:
  push:
    paths:
      - "authorization-models/**"
      - "tests/authorization/**"
  pull_request:
    paths:
      - "authorization-models/**"
      - "tests/authorization/**"

jobs:
  test-authorization:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Setup PHP
        uses: shivammathur/setup-php@v2
        with:
          php-version: "8.3"

      - name: Install dependencies
        run: composer install --no-dev --optimize-autoloader

      - name: Start OpenFGA Server
        run: |
          docker run -d --name openfga \
            -p 8080:8080 \
            openfga/openfga:latest \
            run --playground-enabled

      - name: Wait for OpenFGA
        run: |
          timeout 30 bash -c 'until curl -f http://localhost:8080/healthz; do sleep 1; done'

      - name: Run Authorization Tests
        run: php tests/authorization/run-assertions.php
        env:
          FGA_API_URL: http://localhost:8080
```


<br />

### Test Runner Script

```php
<?php

declare(strict_types=1);

use OpenFGA\Client;
use OpenFGA\Models\{Store};

final class AuthorizationTestRunner
{
    private Client $client;

    private bool $verbose;

    public function __construct(string $apiUrl, bool $verbose = false)
    {
        $this->client = new Client(
            url: $apiUrl,
        );
        $this->verbose = $verbose;
    }

    public function runTests(string $storeId, string $modelId): bool
    {
        $this->log("Running authorization tests...\n");

        // Create a new client for the test with store and model
        $testClient = new Client(
            url: $this->client->getConfiguration()->getUrl(),
            storeId: $storeId,
            authorizationModelId: $modelId,
        );

        // Read and validate assertions
        $result = $testClient->readAssertions();

        if ($result->failed()) {
            $this->log('❌ Failed to read assertions: ' . $result->getError()->getMessage());

            return false;
        }

        $assertions = $result->unwrap()->getAssertions();
        $this->log(sprintf("Found %d assertions to test\n", count($assertions)));

        $passed = 0;
        $failed = 0;

        foreach ($assertions as $assertion) {
            $checkResult = $testClient->check(
                user: $assertion->getUser(),
                relation: $assertion->getRelation(),
                object: $assertion->getObject(),
            );

            if ($checkResult->failed()) {
                $this->log(sprintf(
                    "❌ Error checking %s %s %s: %s\n",
                    $assertion->getUser(),
                    $assertion->getRelation(),
                    $assertion->getObject(),
                    $checkResult->getError()->getMessage(),
                ));
                $failed++;

                continue;
            }

            $allowed = $checkResult->unwrap()->getAllowed();
            $expected = $assertion->getExpectation();

            if ($allowed === $expected) {
                $passed++;

                if ($this->verbose) {
                    $this->log(sprintf(
                        "✅ %s %s %s = %s (expected)\n",
                        $assertion->getUser(),
                        $assertion->getRelation(),
                        $assertion->getObject(),
                        $allowed ? 'allowed' : 'denied',
                    ));
                }
            } else {
                $failed++;
                $this->log(sprintf(
                    "❌ %s %s %s = %s (expected %s)\n",
                    $assertion->getUser(),
                    $assertion->getRelation(),
                    $assertion->getObject(),
                    $allowed ? 'allowed' : 'denied',
                    $expected ? 'allowed' : 'denied',
                ));
            }
        }

        $this->log(sprintf(
            "\nTest Results: %d passed, %d failed\n",
            $passed,
            $failed,
        ));

        return 0 === $failed;
    }

    private function log(string $message): void
    {
        echo $message;
    }
}

// Usage in CI/CD
$runner = new AuthorizationTestRunner(
    apiUrl: $_ENV['OPENFGA_API_URL'] ?? 'http://localhost:8080',
    verbose: $_ENV['VERBOSE'] ?? false,
);

$success = $runner->runTests(
    storeId: $_ENV['FGA_STORE_ID'],
    modelId: $_ENV['FGA_MODEL_ID'],
);

exit($success ? 0 : 1);
```


<br />

### Model Assertions File Example

```php
<?php

declare(strict_types=1);

// authorization-models/document-system.assertions.php

return [
    // Document ownership tests
    [
        'user' => 'user:alice',
        'relation' => 'owner',
        'object' => 'document:1',
        'expectation' => true,
    ],
    [
        'user' => 'user:bob',
        'relation' => 'owner',
        'object' => 'document:1',
        'expectation' => false,
    ],

    // Inherited permissions tests
    [
        'user' => 'user:alice',
        'relation' => 'editor',
        'object' => 'document:1',
        'expectation' => true, // Owner can edit
    ],
    [
        'user' => 'user:alice',
        'relation' => 'viewer',
        'object' => 'document:1',
        'expectation' => true, // Owner can view
    ],

    // Team permissions tests
    [
        'user' => 'team:engineering#member',
        'relation' => 'viewer',
        'object' => 'document:roadmap',
        'expectation' => true,
    ],
    [
        'user' => 'team:marketing#member',
        'relation' => 'viewer',
        'object' => 'document:roadmap',
        'expectation' => false,
    ],

    // Conditional permissions tests
    [
        'user' => 'user:contractor',
        'relation' => 'viewer',
        'object' => 'document:sensitive',
        'expectation' => true,
        // Note: Conditional assertions require context to be set during testing
    ],
];
```


<br />

### Integration with Testing Frameworks

#### PHPUnit Integration

```php
<?php

declare(strict_types=1);

use OpenFGA\Client;
use PHPUnit\Framework\TestCase;

use function OpenFGA\{model, store};

final class AuthorizationModelTest extends TestCase
{
    private Client $client;

    private string $modelId;

    private string $storeId;

    protected function setUp(): void
    {
        $this->client = new Client(
            url: $_ENV['FGA_API_URL'] ?? 'http://localhost:8080',
        );

        // Create test store and model
        $this->storeId = store($this->client, 'test-' . uniqid());
        $dsl = file_get_contents(__DIR__ . '/../../authorization-models/main.fga');
        $authModel = $this->client->dsl($dsl)->unwrap();
        $this->modelId = model($this->client, $this->storeId, $authModel);
    }

    protected function tearDown(): void
    {
        // Clean up test store
        $this->client->deleteStore($this->storeId);
    }

    public function testDocumentPermissions(): void
    {
        $assertions = require __DIR__ . '/../../authorization-models/document-system.assertions.php';

        $result = $this->client->writeAssertions($assertions);

        $this->assertTrue($result->succeeded());

        // Verify the assertions by running checks
        $checks = $this->client->readAssertions()->unwrap();

        foreach ($checks->getAssertions() as $assertion) {
            $checkResult = $this->client->check(
                user: $assertion->getUser(),
                relation: $assertion->getRelation(),
                object: $assertion->getObject(),
            );

            $this->assertTrue($checkResult->succeeded());
            $this->assertEquals(
                $assertion->getExpectation(),
                $checkResult->unwrap()->getAllowed(),
                sprintf(
                    'Failed assertion: %s %s %s',
                    $assertion->getUser(),
                    $assertion->getRelation(),
                    $assertion->getObject(),
                ),
            );
        }
    }
}
```


<br />

### Docker Compose for Local Testing

```yml
# docker-compose.test.yml
version: "3.8"

services:
  openfga:
    image: openfga/openfga:latest
    command: run --playground-enabled
    ports:
      - "8080:8080"
    environment:
      - OPENFGA_DATASTORE_ENGINE=memory

  php-tests:
    build: .
    depends_on:
      - openfga
    environment:
      - FGA_API_URL=http://openfga:8080
    volumes:
      - ./authorization-models:/app/authorization-models
      - ./tests:/app/tests
    command: |
      sh -c "
        composer install --no-interaction &&
        vendor/bin/phpunit tests/Unit/AuthorizationModelTest.php
      "```

Run with: `docker-compose -f docker-compose.test.yml up --build`

Remember: assertions replace all existing tests for a model when you call `writeAssertions()`. Always include your complete test suite in each call.
