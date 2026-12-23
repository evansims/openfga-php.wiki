
Represents an assertion used to test authorization model correctness.

Assertions are test cases that verify whether specific authorization decisions should be allowed or denied. They are essential for validating authorization models and ensuring they behave as expected.

Each assertion includes a tuple key to test, the expected result, and optional contextual information for complex scenarios.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)
  - [`getContext()`](#getcontext)
  - [`getContextualTuples()`](#getcontextualtuples)
  - [`getExpectation()`](#getexpectation)
  - [`getTupleKey()`](#gettuplekey)
  - [`jsonSerialize()`](#jsonserialize)
  - [`schema()`](#schema)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Models`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Models/AssertionInterface.php)


<p><br /></p>

## Implements

- [`ModelInterface`](API-Models-ModelInterface)
- `JsonSerializable`


<p><br /></p>

## Related Classes

- [Assertion](API-Models-Assertion) (implementation)


<p><br /></p>

## Methods

### getContext

```php
public function getContext(): array<array-key, mixed>|null
```

Get the context data for evaluating ABAC conditions.

Context provides additional information that can be used when evaluating attribute-based access control (ABAC) conditions. This might include user attributes, resource properties, or environmental factors like time of day.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/AssertionInterface.php#L33)


<br />

#### Returns

`array`&lt;`array-key`, `mixed`&gt; &#124; `null` — The context data for condition evaluation, or null if not needed


<br />

### getContextualTuples

```php
public function getContextualTuples(): ?OpenFGA\Models\Collections\TupleKeysInterface
```

Get the contextual tuples for this assertion.

Contextual tuples provide additional relationship data that should be considered when evaluating the assertion. These are temporary relationships that exist only for the duration of the authorization check, useful for testing "what-if" scenarios.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/AssertionInterface.php#L45)


<br />

#### Returns

[`TupleKeysInterface`](API-Models-Collections-TupleKeysInterface) &#124; `null` — The contextual tuples, or null if not needed


<br />

### getExpectation

```php
public function getExpectation(): bool
```

Get the expected result for this assertion.

The expectation defines whether the authorization check should return true (access granted) or false (access denied). This is what the assertion will be tested against.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/AssertionInterface.php#L56)


<br />

#### Returns

`bool` — True if access should be granted, false if access should be denied


<br />

### getTupleKey

```php
public function getTupleKey(): AssertionTupleKeyInterface
```

Get the tuple key that defines what to test.

The tuple key specifies the exact authorization question to ask: "Does user X have relation Y on object Z?" This is the core of what the assertion is testing.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/AssertionInterface.php#L67)


<br />

#### Returns

[`AssertionTupleKeyInterface`](API-Models-AssertionTupleKeyInterface) — The tuple key defining the authorization question


<br />

### jsonSerialize

```php
public function jsonSerialize(): array
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/AssertionInterface.php#L78)


<br />

#### Returns

`array{tuple_key: array{user: string, relation: string, object: string}, expectation: bool, contextual_tuples?: array<array-key, mixed>, context?: array<array-key, mixed>|stdClass}`


<br />

### schema

```php
public static function schema(): SchemaInterface
```

Get the schema definition for this model.

This method returns the schema that defines the structure, validation rules, and serialization behavior for this model class. The schema is used for data validation, transformation, and ensuring consistency across API operations with the OpenFGA service.

Each model's schema defines:

- Required and optional properties
- Data types and format constraints
- Nested object relationships
- Validation rules and business logic constraints

The schema system enables the SDK to automatically validate incoming data, transform between different representations, and ensure compliance with the OpenFGA API specification.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/ModelInterface.php#L52)


<br />

#### Returns

[`SchemaInterface`](API-Schemas-SchemaInterface) — The schema definition containing validation rules and property specifications for this model
