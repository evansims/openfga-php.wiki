**Assertions can be thought of as unit tests for your permission system.** They let you define what should and shouldn't be allowed, then verify your authorization model works correctly before deploying it to production.


<p><br /></p>

## Prerequisites

Before working with assertions, ensure you have the following setup:

```php
<?php

declare(strict_types=1);

use OpenFGA\Client;

$client = new Client(
    url: getenv('FGA_API_URL') ?: 'http://localhost:8080',
);

$storeId = getenv('FGA_STORE_ID') ?: throw new RuntimeException('Set FGA_STORE_ID to your store ID.');
$modelId = getenv('FGA_MODEL_ID') ?: throw new RuntimeException('Set FGA_MODEL_ID to your model ID.');
```


<p><br /></p>

## What are assertions

Assertions are test cases that specify expected outcomes for permission checks. Each assertion says "user X should (or shouldn't) have permission Y on resource Z." You store them with a model and run them against it.

An assertion can carry contextual tuples: the relationships that exist for that one check. Give each assertion the tuples it needs, so it tests your model rather than whatever happens to be stored.


<p><br /></p>

## Writing your first test

Let's say you're building a document management system. You want to test that owners can edit documents but viewers can't. Write the assertions with `writeAssertions()`, which stores them with the model:

```php
use OpenFGA\Models\{Assertion, AssertionTupleKey};
use OpenFGA\Models\Collections\Assertions;

use function OpenFGA\{tuple, tuples};

// Owners can edit their documents, viewers can't
$client->writeAssertions(
    store: $storeId,
    model: $modelId,
    assertions: new Assertions(
        new Assertion(
            tupleKey: new AssertionTupleKey('user:alice', 'editor', 'document:strategy'),
            expectation: true,
            contextualTuples: tuples(tuple('user:alice', 'owner', 'document:strategy')),
        ),
        new Assertion(
            tupleKey: new AssertionTupleKey('user:charlie', 'editor', 'document:strategy'),
            expectation: false,
            contextualTuples: tuples(tuple('user:charlie', 'viewer', 'document:strategy')),
        ),
        // No relationship, no access
        new Assertion(
            tupleKey: new AssertionTupleKey('user:bob', 'viewer', 'document:strategy'),
            expectation: false,
        ),
    ),
)->unwrap();

echo "✓ Assertions saved\n";
```

`writeAssertions()` replaces every assertion stored for the model, so always pass the complete set.


<p><br /></p>

## Running your assertions

`executeAssertions()` runs a model's stored assertions and reports what passed:

```php
$report = $client->executeAssertions(
    store: $storeId,
    model: $modelId,
)->unwrap();

foreach ($report['results'] as $result) {
    if ($result['passed']) {
        continue;
    }

    $key = $result['assertion']->getTupleKey();
    $expected = $result['expected'] ? 'allowed' : 'denied';

    echo "✗ {$key->getUser()} {$key->getRelation()} {$key->getObject()}: expected {$expected}";
    echo null === $result['error'] ? "\n" : ", error: {$result['error']}\n";
}

echo "{$report['passed']} of {$report['total']} assertions passed\n";
```

It checks each assertion against the tuples in the store plus the assertion's contextual tuples, 50 assertions per request. The report holds `total`, `passed`, `failed`, `success_rate` and `results`. Each result holds the `assertion`, what was `expected`, the server's `actual` answer, whether it `passed`, and the server's `error` when it couldn't check it, such as for a relation the model doesn't define. The server's text in `error` is cut to 8 KiB and its control characters are escaped, so a line break reads `%0A` and you can print it safely. Test `failed === 0` rather than `success_rate`, which is rounded.

Pass `assertions:` to run a set without storing it, as the next examples do.


<p><br /></p>

## Testing permission inheritance

Complex authorization models often have inherited permissions. Test that access flows through teams and from stronger relations to weaker ones:

```php
// Access that comes through a team, or through a stronger relation
$inheritance = new Assertions(
    // Team members can edit what their team can edit
    new Assertion(
        tupleKey: new AssertionTupleKey('user:alice', 'editor', 'document:q4-report'),
        expectation: true,
        contextualTuples: tuples(
            tuple('user:alice', 'member', 'team:finance'),
            tuple('team:finance#member', 'editor', 'document:q4-report'),
        ),
    ),
    // Editors can view
    new Assertion(
        tupleKey: new AssertionTupleKey('user:alice', 'viewer', 'document:q4-report'),
        expectation: true,
        contextualTuples: tuples(tuple('user:alice', 'editor', 'document:q4-report')),
    ),
    // People outside the team get nothing
    new Assertion(
        tupleKey: new AssertionTupleKey('user:external', 'viewer', 'document:q4-report'),
        expectation: false,
        contextualTuples: tuples(tuple('team:finance#member', 'editor', 'document:q4-report')),
    ),
);

$report = $client->executeAssertions(
    store: $storeId,
    model: $modelId,
    assertions: $inheritance,
)->unwrap();

echo "Inheritance: {$report['passed']} of {$report['total']} passed\n";
```


<p><br /></p>

## Testing edge cases

Test boundary conditions and special cases in your permission model:

```php
$edgeCases = new Assertions(
    // Viewing a document doesn't let you edit it
    new Assertion(
        tupleKey: new AssertionTupleKey('user:charlie', 'editor', 'document:roadmap'),
        expectation: false,
        contextualTuples: tuples(tuple('user:charlie', 'viewer', 'document:roadmap')),
    ),
    // Owning a folder doesn't grant its documents: this model doesn't link them
    new Assertion(
        tupleKey: new AssertionTupleKey('user:dana', 'viewer', 'document:roadmap'),
        expectation: false,
        contextualTuples: tuples(tuple('user:dana', 'owner', 'folder:planning')),
    ),
    // Access to one document doesn't leak to another
    new Assertion(
        tupleKey: new AssertionTupleKey('user:alice', 'viewer', 'document:payroll'),
        expectation: false,
        contextualTuples: tuples(tuple('user:alice', 'owner', 'document:q4-report')),
    ),
);

$report = $client->executeAssertions(
    store: $storeId,
    model: $modelId,
    assertions: $edgeCases,
)->unwrap();

echo "Edge cases: {$report['passed']} of {$report['total']} passed\n";
```


<p><br /></p>

## Managing test data

As your suite grows, group assertions by role in one class, so each role's expectations sit together:

```php
use OpenFGA\Models\{Assertion, AssertionTupleKey, TupleKeyInterface};
use OpenFGA\Models\Collections\Assertions;

use function OpenFGA\{tuple, tuples};

final class DocumentPermissionAssertions
{
    private const string DOCUMENT = 'document:strategy-2025';

    public static function all(): Assertions
    {
        return new Assertions(...self::owners(), ...self::editors(), ...self::viewers());
    }

    private static function editors(): array
    {
        $editor = tuple('user:erin', 'editor', self::DOCUMENT);

        return [
            self::expect('user:erin', 'viewer', true, $editor),
            self::expect('user:erin', 'owner', false, $editor),
        ];
    }

    private static function expect(string $user, string $relation, bool $allowed, TupleKeyInterface $given): Assertion
    {
        return new Assertion(
            tupleKey: new AssertionTupleKey($user, $relation, self::DOCUMENT),
            expectation: $allowed,
            contextualTuples: tuples($given),
        );
    }

    private static function owners(): array
    {
        $owner = tuple('user:dana', 'owner', self::DOCUMENT);

        return [
            self::expect('user:dana', 'editor', true, $owner),
            self::expect('user:dana', 'viewer', true, $owner),
        ];
    }

    private static function viewers(): array
    {
        $viewer = tuple('user:finn', 'viewer', self::DOCUMENT);

        return [
            self::expect('user:finn', 'viewer', true, $viewer),
            self::expect('user:finn', 'editor', false, $viewer),
        ];
    }
}
```

Store them and read them back with `readAssertions()`:

```php
$client->writeAssertions(
    store: $storeId,
    model: $modelId,
    assertions: DocumentPermissionAssertions::all(),
)->unwrap();

// Read back what's stored for the model
$stored = $client->readAssertions(
    store: $storeId,
    model: $modelId,
)->unwrap()->getAssertions();

echo count($stored) . " assertions stored:\n";

foreach ($stored as $assertion) {
    $key = $assertion->getTupleKey();
    $expected = $assertion->getExpectation() ? 'allowed' : 'denied';

    echo "- {$key->getUser()} {$key->getRelation()} {$key->getObject()}: {$expected}\n";
}
```


<p><br /></p>

## Best practices

**Start with critical paths**: test the most important permission checks first - admin access, user data privacy, billing permissions.

**Test both positive and negative cases**: don't just test what should work, test what should be blocked.

**Use realistic data**: test with actual user IDs, resource names, and permission types from your application.

**Update tests when models change**: assertions should evolve with your authorization model. Treat them like any other test suite.

**Validate before deployment**: run assertions in your CI/CD pipeline to catch permission regressions before they reach production.

**Give each assertion its own tuples**: `executeAssertions()` also sees the tuples in the store. A suite built on contextual tuples, run in a new store as the script below does, gives the same answer every time.


<p><br /></p>

## CI/CD integration

Integrate assertion testing into your deployment pipeline to catch permission regressions before they reach production. These examples keep the model in `authorization-models/main.fga` and its assertions in `authorization-models/document-system.assertions.php`.


<br />

### GitHub Actions example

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
            -p 127.0.0.1:8080:8080 \
            openfga/openfga:v1.23.1 \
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

### Test runner script

The script creates a store, writes the model, runs the assertions, deletes the store, and exits with `1` when any assertion fails. Set `FGA_MODEL_FILE` and `FGA_ASSERTIONS_FILE` to read other files:

```php
<?php

declare(strict_types=1);

// tests/authorization/run-assertions.php
require __DIR__ . '/../../vendor/autoload.php';

use OpenFGA\Client;

use function OpenFGA\{dsl, model, store};

$client = new Client(
    url: getenv('FGA_API_URL') ?: 'http://localhost:8080',
);

$modelFile = getenv('FGA_MODEL_FILE') ?: 'authorization-models/main.fga';
$assertionsFile = getenv('FGA_ASSERTIONS_FILE') ?: 'authorization-models/document-system.assertions.php';

// A new store for each run, so no stored tuple can change the results
$storeId = store(
    name: 'authorization-tests',
    client: $client,
);

try {
    $modelId = model(
        model: dsl(
            dsl: file_get_contents($modelFile),
            client: $client,
        ),
        client: $client,
        store: $storeId,
    );

    $report = $client->executeAssertions(
        store: $storeId,
        model: $modelId,
        assertions: require $assertionsFile,
    )->unwrap();
} finally {
    $client->deleteStore(store: $storeId);
}

foreach ($report['results'] as $result) {
    if ($result['passed']) {
        continue;
    }

    $key = $result['assertion']->getTupleKey();
    $expected = $result['expected'] ? 'allowed' : 'denied';

    echo "✗ {$key->getUser()} {$key->getRelation()} {$key->getObject()}: expected {$expected}";
    echo null === $result['error'] ? "\n" : ", error: {$result['error']}\n";
}

echo "{$report['passed']} of {$report['total']} assertions passed\n";

exit(0 === $report['failed'] ? 0 : 1);
```


<br />

### Model file example

```fga
model
  schema 1.1

type user

type team
  relations
    define member: [user]

type document
  relations
    define viewer: [user, team#member] or editor
    define editor: [user, team#member] or owner
    define owner: [user]

type folder
  relations
    define viewer: [user, team#member] or editor
    define editor: [user, team#member] or owner
    define owner: [user]
```


<br />

### Model assertions file example

```php
<?php

declare(strict_types=1);

// authorization-models/document-system.assertions.php
use OpenFGA\Models\{Assertion, AssertionTupleKey};
use OpenFGA\Models\Collections\Assertions;

use function OpenFGA\{tuple, tuples};

$aliceOwnsDocument = tuples(tuple('user:alice', 'owner', 'document:1'));

$engineeringCanViewRoadmap = tuples(
    tuple('user:carol', 'member', 'team:engineering'),
    tuple('team:engineering#member', 'viewer', 'document:roadmap'),
);

return new Assertions(
    // Owners inherit every other relation
    new Assertion(
        tupleKey: new AssertionTupleKey(
            user: 'user:alice',
            relation: 'editor',
            object: 'document:1',
        ),
        expectation: true,
        contextualTuples: $aliceOwnsDocument,
    ),
    new Assertion(
        tupleKey: new AssertionTupleKey(
            user: 'user:alice',
            relation: 'viewer',
            object: 'document:1',
        ),
        expectation: true,
        contextualTuples: $aliceOwnsDocument,
    ),
    new Assertion(
        tupleKey: new AssertionTupleKey(
            user: 'user:bob',
            relation: 'owner',
            object: 'document:1',
        ),
        expectation: false,
        contextualTuples: $aliceOwnsDocument,
    ),

    // Team permissions reach members, and only members
    new Assertion(
        tupleKey: new AssertionTupleKey(
            user: 'user:carol',
            relation: 'viewer',
            object: 'document:roadmap',
        ),
        expectation: true,
        contextualTuples: $engineeringCanViewRoadmap,
    ),
    new Assertion(
        tupleKey: new AssertionTupleKey(
            user: 'user:dave',
            relation: 'viewer',
            object: 'document:roadmap',
        ),
        expectation: false,
        contextualTuples: $engineeringCanViewRoadmap,
    ),
);
```


<br />

### Integration with testing frameworks

#### PHPUnit integration

```php
<?php

declare(strict_types=1);

// tests/Unit/AuthorizationModelTest.php
use OpenFGA\Client;
use PHPUnit\Framework\TestCase;

use function OpenFGA\{dsl, model, store};

final class AuthorizationModelTest extends TestCase
{
    private Client $client;

    private string $modelId;

    private string $storeId;

    protected function setUp(): void
    {
        $this->client = new Client(
            url: getenv('FGA_API_URL') ?: 'http://localhost:8080',
        );

        // A new store and model for each test
        $this->storeId = store(
            name: 'test-' . uniqid(),
            client: $this->client,
        );

        $this->modelId = model(
            model: dsl(
                dsl: file_get_contents(__DIR__ . '/../../authorization-models/main.fga'),
                client: $this->client,
            ),
            client: $this->client,
            store: $this->storeId,
        );
    }

    protected function tearDown(): void
    {
        $this->client->deleteStore(store: $this->storeId);
    }

    public function testDocumentPermissions(): void
    {
        $report = $this->client->executeAssertions(
            store: $this->storeId,
            model: $this->modelId,
            assertions: require __DIR__ . '/../../authorization-models/document-system.assertions.php',
        )->unwrap();

        $failures = [];

        foreach ($report['results'] as $result) {
            if (! $result['passed']) {
                $key = $result['assertion']->getTupleKey();
                $failures[] = "{$key->getUser()} {$key->getRelation()} {$key->getObject()}";
            }
        }

        $this->assertSame([], $failures, 'Failed assertions');
    }
}
```


<br />

### Docker Compose for local testing

```yml
# docker-compose.test.yml
services:
  openfga:
    image: openfga/openfga:v1.23.1
    command: run --playground-enabled
    ports:
      - "127.0.0.1:8080:8080"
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
      "
```

Run with: `docker compose -f docker-compose.test.yml up --build`
