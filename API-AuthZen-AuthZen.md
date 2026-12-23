
The client's AuthZEN calls, sent through the client's own HTTP service and schema validator.

Get it from `$client->authZen()`. Each call runs inside the client's call wrapper, so it uses the client's language and leaves its request in `$client->getLastRequest()`, as every other client call does. The HTTP service and schema validator are fetched from the client inside each call, so a failure to build them comes back as that call's Failure.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)
  - [`configuration()`](#configuration)
  - [`evaluate()`](#evaluate)
  - [`evaluations()`](#evaluations)
  - [`searchActions()`](#searchactions)
  - [`searchResources()`](#searchresources)
  - [`searchSubjects()`](#searchsubjects)

</details>


<p><br /></p>

## Namespace

`OpenFGA\AuthZen`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/AuthZen.php)


<p><br /></p>

## Implements

- [`AuthZenInterface`](API-AuthZen-AuthZenInterface)


<p><br /></p>

## Related Classes

- [AuthZenInterface](API-AuthZen-AuthZenInterface) (interface)


<p><br /></p>

## Methods

### configuration

```php
public function configuration(
    OpenFGA\Models\StoreInterface|string $store,
): OpenFGA\Results\FailureInterface|OpenFGA\Results\SuccessInterface
```

Read the AuthZEN configuration of a store: its Policy Decision Point and the endpoints it serves.

Use it to point an AuthZEN client or gateway at OpenFGA without hard-coding its URLs.

**Discovering a store's AuthZEN endpoints:**

```php
$configuration = $client->authZen()->configuration(store: $storeId)->unwrap();

echo $configuration->getAccessEvaluationEndpoint();
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/AuthZen.php#L65)


<br />

#### Parameters

| Name     | Type                                                            | Description                                    |
| -------- | --------------------------------------------------------------- | ---------------------------------------------- |
| `$store` | [`StoreInterface`](API-Models-StoreInterface) &#124; `string` | The store, or its ID (for example '01JABCDEF') |


<br />

#### Returns

[`FailureInterface`](API-Results-FailureInterface) &#124; [`SuccessInterface`](API-Results-SuccessInterface) — Success with a ConfigurationResponseInterface, or Failure with the error


<br />

#### Throws

- `Throwable` — If the client's call wrapper throws


<br />

### evaluate

```php
public function evaluate(
    OpenFGA\Models\StoreInterface|string $store,
    OpenFGA\AuthZen\Models\SubjectInterface $subject,
    OpenFGA\AuthZen\Models\ActionInterface $action,
    OpenFGA\AuthZen\Models\ResourceInterface $resource,
    ?object $context = null,
    OpenFGA\Models\AuthorizationModelInterface|string|null $model = null,
): OpenFGA\Results\FailureInterface|OpenFGA\Results\SuccessInterface
```

Ask whether a subject may perform an action on a resource.

This is AuthZEN's access evaluation: OpenFGA answers it as a check of the relation named by the action, so `new Action('viewer')` on `new Resource('document', 'roadmap')` asks whether the subject is a viewer of document:roadmap.

**Checking whether Anne can view the roadmap:**

```php
$allowed = $client->authZen()->evaluate(
    store: $storeId,
    subject: new Subject('user', 'anne'),
    action: new Action('viewer'),
    resource: new Resource('document', 'roadmap'),
)->unwrap()->getDecision();
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/AuthZen.php#L84)


<br />

#### Parameters

| Name        | Type                                                                                                    | Description                                                                   |
| ----------- | ------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `$store`    | [`StoreInterface`](API-Models-StoreInterface) &#124; `string`                                         | The store, or its ID (for example '01JABCDEF')                                |
| `$subject`  | [`SubjectInterface`](API-AuthZen-Models-SubjectInterface)                                             | Who is asking, for example `new Subject('user', 'anne')`                      |
| `$action`   | [`ActionInterface`](API-AuthZen-Models-ActionInterface)                                               | What they want to do, for example `new Action('viewer')`                      |
| `$resource` | [`ResourceInterface`](API-AuthZen-Models-ResourceInterface)                                           | What they want to do it to, for example `new Resource('document', 'roadmap')` |
| `$context`  | `object` &#124; `null`                                                                                  | Values for conditions, for example `(object) ['ip' => '10.0.0.1']`            |
| `$model`    | [`AuthorizationModelInterface`](API-Models-AuthorizationModelInterface) &#124; `string` &#124; `null` | The authorization model, or its ID, or null for the store's latest model      |


<br />

#### Returns

[`FailureInterface`](API-Results-FailureInterface) &#124; [`SuccessInterface`](API-Results-SuccessInterface) — Success with an EvaluationResponseInterface, or Failure with the error


<br />

#### Throws

- `Throwable` — If the client's call wrapper throws


<br />

### evaluations

```php
public function evaluations(
    OpenFGA\Models\StoreInterface|string $store,
    OpenFGA\AuthZen\Models\Collections\EvaluationItemsInterface $evaluations,
    ?OpenFGA\AuthZen\Models\SubjectInterface $subject = null,
    ?OpenFGA\AuthZen\Models\ActionInterface $action = null,
    ?OpenFGA\AuthZen\Models\ResourceInterface $resource = null,
    ?object $context = null,
    ?OpenFGA\AuthZen\Models\Enums\EvaluationsSemantic $semantic = null,
    OpenFGA\Models\AuthorizationModelInterface|string|null $model = null,
): OpenFGA\Results\FailureInterface|OpenFGA\Results\SuccessInterface
```

Ask several access questions in one request.

The subject, action, resource and context given here are defaults: each evaluation uses them unless it sets its own. The decisions come back in the order of the evaluations. The semantic decides whether the server stops early, for example at the first denial.

**Checking what Anne may do with the roadmap:**

```php
$decisions = $client->authZen()->evaluations(
    store: $storeId,
    evaluations: new EvaluationItems([
        new EvaluationItem(action: new Action('viewer')),
        new EvaluationItem(action: new Action('editor')),
    ]),
    subject: new Subject('user', 'anne'),
    resource: new Resource('document', 'roadmap'),
)->unwrap()->getEvaluations();
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/AuthZen.php#L116)


<br />

#### Parameters

| Name           | Type                                                                                                    | Description                                                                                      |
| -------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| `$store`       | [`StoreInterface`](API-Models-StoreInterface) &#124; `string`                                         | The store, or its ID (for example '01JABCDEF')                                                   |
| `$evaluations` | [`EvaluationItemsInterface`](API-AuthZen-Models-Collections-EvaluationItemsInterface)                 | The evaluations, each setting only what differs from the defaults                                |
| `$subject`     | [`SubjectInterface`](API-AuthZen-Models-SubjectInterface) &#124; `null`                               | The subject every evaluation uses unless it sets its own                                         |
| `$action`      | [`ActionInterface`](API-AuthZen-Models-ActionInterface) &#124; `null`                                 | The action every evaluation uses unless it sets its own                                          |
| `$resource`    | [`ResourceInterface`](API-AuthZen-Models-ResourceInterface) &#124; `null`                             | The resource every evaluation uses unless it sets its own                                        |
| `$context`     | `object` &#124; `null`                                                                                  | Values for conditions every evaluation uses unless it sets its own                               |
| `$semantic`    | [`EvaluationsSemantic`](API-AuthZen-Models-Enums-EvaluationsSemantic) &#124; `null`                   | How the server proceeds after each decision, or null for its default of running every evaluation |
| `$model`       | [`AuthorizationModelInterface`](API-Models-AuthorizationModelInterface) &#124; `string` &#124; `null` | The authorization model, or its ID, or null for the store's latest model                         |


<br />

#### Returns

[`FailureInterface`](API-Results-FailureInterface) &#124; [`SuccessInterface`](API-Results-SuccessInterface) — Success with an EvaluationsResponseInterface, or Failure with the error


<br />

#### Throws

- `Throwable` — If the client's call wrapper throws


<br />

### searchActions

```php
public function searchActions(
    OpenFGA\Models\StoreInterface|string $store,
    OpenFGA\AuthZen\Models\SubjectInterface $subject,
    OpenFGA\AuthZen\Models\ResourceInterface $resource,
    ?object $context = null,
    ?string $pageToken = null,
    ?int $pageLimit = null,
    OpenFGA\Models\AuthorizationModelInterface|string|null $model = null,
): OpenFGA\Results\FailureInterface|OpenFGA\Results\SuccessInterface
```

Find the actions a subject may perform on a resource.

One page is fetched per call. When the page's next token is not empty, pass it as `$pageToken` to fetch the page after it.

**Listing what Anne may do with the roadmap:**

```php
$actions = $client->authZen()->searchActions(
    store: $storeId,
    subject: new Subject('user', 'anne'),
    resource: new Resource('document', 'roadmap'),
)->unwrap()->getResults();
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/AuthZen.php#L152)


<br />

#### Parameters

| Name         | Type                                                                                                    | Description                                                                          |
| ------------ | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| `$store`     | [`StoreInterface`](API-Models-StoreInterface) &#124; `string`                                         | The store, or its ID (for example '01JABCDEF')                                       |
| `$subject`   | [`SubjectInterface`](API-AuthZen-Models-SubjectInterface)                                             | Who is asking, for example `new Subject('user', 'anne')`                             |
| `$resource`  | [`ResourceInterface`](API-AuthZen-Models-ResourceInterface)                                           | The resource, for example `new Resource('document', 'roadmap')`                      |
| `$context`   | `object` &#124; `null`                                                                                  | Values for conditions, for example `(object) ['ip' => '10.0.0.1']`                   |
| `$pageToken` | `string` &#124; `null`                                                                                  | The next token of the previous page, or null for the first page                      |
| `$pageLimit` | `int` &#124; `null`                                                                                     | The most results the page may hold, from 1 to 1000, or null for the server's default |
| `$model`     | [`AuthorizationModelInterface`](API-Models-AuthorizationModelInterface) &#124; `string` &#124; `null` | The authorization model, or its ID, or null for the store's latest model             |


<br />

#### Returns

[`FailureInterface`](API-Results-FailureInterface) &#124; [`SuccessInterface`](API-Results-SuccessInterface) — Success with an ActionSearchResponseInterface, or Failure with the error (a page limit outside 1 to 1000 fails without sending anything)


<br />

#### Throws

- `Throwable` — If the client's call wrapper throws


<br />

### searchResources

```php
public function searchResources(
    OpenFGA\Models\StoreInterface|string $store,
    OpenFGA\AuthZen\Models\SubjectInterface $subject,
    OpenFGA\AuthZen\Models\ActionInterface $action,
    OpenFGA\AuthZen\Models\ResourceFilterInterface $resource,
    ?object $context = null,
    ?string $pageToken = null,
    ?int $pageLimit = null,
    OpenFGA\Models\AuthorizationModelInterface|string|null $model = null,
): OpenFGA\Results\FailureInterface|OpenFGA\Results\SuccessInterface
```

Find the resources of a type on which a subject may perform an action.

One page is fetched per call. When the page's next token is not empty, pass it as `$pageToken` to fetch the page after it.

**Listing the documents Anne can view, 50 at a time:**

```php
$page = $client->authZen()->searchResources(
    store: $storeId,
    subject: new Subject('user', 'anne'),
    action: new Action('viewer'),
    resource: new ResourceFilter('document'),
    pageLimit: 50,
)->unwrap();
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/AuthZen.php#L186)


<br />

#### Parameters

| Name         | Type                                                                                                    | Description                                                                          |
| ------------ | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| `$store`     | [`StoreInterface`](API-Models-StoreInterface) &#124; `string`                                         | The store, or its ID (for example '01JABCDEF')                                       |
| `$subject`   | [`SubjectInterface`](API-AuthZen-Models-SubjectInterface)                                             | Who is asking, for example `new Subject('user', 'anne')`                             |
| `$action`    | [`ActionInterface`](API-AuthZen-Models-ActionInterface)                                               | The action, for example `new Action('viewer')`                                       |
| `$resource`  | [`ResourceFilterInterface`](API-AuthZen-Models-ResourceFilterInterface)                               | The type of resource to find, for example `new ResourceFilter('document')`           |
| `$context`   | `object` &#124; `null`                                                                                  | Values for conditions, for example `(object) ['ip' => '10.0.0.1']`                   |
| `$pageToken` | `string` &#124; `null`                                                                                  | The next token of the previous page, or null for the first page                      |
| `$pageLimit` | `int` &#124; `null`                                                                                     | The most results the page may hold, from 1 to 1000, or null for the server's default |
| `$model`     | [`AuthorizationModelInterface`](API-Models-AuthorizationModelInterface) &#124; `string` &#124; `null` | The authorization model, or its ID, or null for the store's latest model             |


<br />

#### Returns

[`FailureInterface`](API-Results-FailureInterface) &#124; [`SuccessInterface`](API-Results-SuccessInterface) — Success with a ResourceSearchResponseInterface, or Failure with the error (a page limit outside 1 to 1000 fails without sending anything)


<br />

#### Throws

- `Throwable` — If the client's call wrapper throws


<br />

### searchSubjects

```php
public function searchSubjects(
    OpenFGA\Models\StoreInterface|string $store,
    OpenFGA\AuthZen\Models\ResourceInterface $resource,
    OpenFGA\AuthZen\Models\ActionInterface $action,
    OpenFGA\AuthZen\Models\SubjectFilterInterface $subject,
    ?object $context = null,
    ?string $pageToken = null,
    ?int $pageLimit = null,
    OpenFGA\Models\AuthorizationModelInterface|string|null $model = null,
): OpenFGA\Results\FailureInterface|OpenFGA\Results\SuccessInterface
```

Find the subjects of a type that may perform an action on a resource.

One page is fetched per call. When the page's next token is not empty, pass it as `$pageToken` to fetch the page after it.

**Listing the users who can view the roadmap:**

```php
$viewers = $client->authZen()->searchSubjects(
    store: $storeId,
    resource: new Resource('document', 'roadmap'),
    action: new Action('viewer'),
    subject: new SubjectFilter('user'),
)->unwrap()->getResults();
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/AuthZen.php#L222)


<br />

#### Parameters

| Name         | Type                                                                                                    | Description                                                                          |
| ------------ | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| `$store`     | [`StoreInterface`](API-Models-StoreInterface) &#124; `string`                                         | The store, or its ID (for example '01JABCDEF')                                       |
| `$resource`  | [`ResourceInterface`](API-AuthZen-Models-ResourceInterface)                                           | The resource, for example `new Resource('document', 'roadmap')`                      |
| `$action`    | [`ActionInterface`](API-AuthZen-Models-ActionInterface)                                               | The action, for example `new Action('viewer')`                                       |
| `$subject`   | [`SubjectFilterInterface`](API-AuthZen-Models-SubjectFilterInterface)                                 | The type of subject to find, for example `new SubjectFilter('user')`                 |
| `$context`   | `object` &#124; `null`                                                                                  | Values for conditions, for example `(object) ['ip' => '10.0.0.1']`                   |
| `$pageToken` | `string` &#124; `null`                                                                                  | The next token of the previous page, or null for the first page                      |
| `$pageLimit` | `int` &#124; `null`                                                                                     | The most results the page may hold, from 1 to 1000, or null for the server's default |
| `$model`     | [`AuthorizationModelInterface`](API-Models-AuthorizationModelInterface) &#124; `string` &#124; `null` | The authorization model, or its ID, or null for the store's latest model             |


<br />

#### Returns

[`FailureInterface`](API-Results-FailureInterface) &#124; [`SuccessInterface`](API-Results-SuccessInterface) — Success with a SubjectSearchResponseInterface, or Failure with the error (a page limit outside 1 to 1000 fails without sending anything)


<br />

#### Throws

- `Throwable` — If the client's call wrapper throws
