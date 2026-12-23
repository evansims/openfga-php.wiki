
The answer to one AuthZEN evaluation, as the server returns it.

Read `getDecision()` to learn whether the subject may perform the action on the resource. A result the server sends without a decision reads as a denial.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Constants](#constants)
- [Methods](#methods)
  - [Constructor](#constructor)
  - [`getContext()`](#getcontext)
  - [`getDecision()`](#getdecision)
  - [`jsonSerialize()`](#jsonserialize)
  - [`schema()`](#schema)

</details>


<p><br /></p>

## Namespace

`OpenFGA\AuthZen\Models`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Models/EvaluationResult.php)


<p><br /></p>

## Implements

- [`EvaluationResultInterface`](API-AuthZen-Models-EvaluationResultInterface)
- `JsonSerializable`
- [`ModelInterface`](API-Models-ModelInterface)


<p><br /></p>

## Related Classes

- [EvaluationResultInterface](API-AuthZen-Models-EvaluationResultInterface) (interface)


<p><br /></p>

## Constants

| Name            | Value                | Description |
| --------------- | -------------------- | ----------- |
| `OPENAPI_MODEL` | `EvaluationResponse` |             |


<p><br /></p>

## Methods

### Constructor

```php
public function __construct(bool $decision, array<string, mixed>|null $context = null)
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Models/EvaluationResult.php#L35)


<br />

#### Parameters

| Name        | Type                                           | Description                                                                      |
| ----------- | ---------------------------------------------- | -------------------------------------------------------------------------------- |
| `$decision` | `bool`                                         | Whether the subject may perform the action on the resource                       |
| `$context`  | `array`&lt;`string`, `mixed`&gt; &#124; `null` | Optional details the server returned, for example `['reason' => 'not an owner']` |


<br />

### getContext

```php
public function getContext(): ?array
```

Get the context the server returned with the decision.

The server may return details here, such as why an evaluation in a batch failed.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Models/EvaluationResult.php#L64)


<br />

#### Returns

`array`&lt;`string`, `mixed`&gt; &#124; `null` — The context, or null when the server returned none


<br />

### getDecision

```php
public function getDecision(): bool
```

Get the decision.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Models/EvaluationResult.php#L75)


<br />

#### Returns

`bool` — True when the subject may perform the action on the resource, false otherwise


<br />

### jsonSerialize

```php
public function jsonSerialize(): array
```

Serialize the result for JSON encoding.

The result is written as its decision and, when one is set, its context, which is always written as a JSON object.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Models/EvaluationResult.php#L86)


<br />

#### Returns

`array`&lt;`string`, `mixed`&gt; — The serialized result, for example `['decision' => true]`


<br />

### schema

```php
public static function schema(): OpenFGA\Schemas\SchemaInterface
```

Get the schema definition for this model.

This method returns the schema that defines the structure, validation rules, and serialization behavior for this model class. The schema is used for data validation, transformation, and ensuring consistency across API operations with the OpenFGA service.

Each model's schema defines:

- Required and optional properties
- Data types and format constraints
- Nested object relationships
- Validation rules and business logic constraints

The schema system enables the SDK to automatically validate incoming data, transform between different representations, and ensure compliance with the OpenFGA API specification.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Models/EvaluationResult.php#L47)


<br />

#### Returns

[`SchemaInterface`](API-Schemas-SchemaInterface) — The schema definition containing validation rules and property specifications for this model
