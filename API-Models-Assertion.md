
Tests whether your authorization model behaves correctly for specific scenarios. Assertions are test cases that verify your authorization rules work as expected. Each assertion checks if a specific authorization question (like &quot;can user:anne read document:budget&quot;) returns the expected result (true for granted, false for denied). Use assertions to validate your authorization model during development and catch permission logic errors before they reach production. They&#039;re especially valuable when making changes to complex authorization rules.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Constants](#constants)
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

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Models/Assertion.php)


<p><br /></p>

## Implements

- [`AssertionInterface`](API-Models-AssertionInterface)
- `JsonSerializable`
- [`ModelInterface`](API-Models-ModelInterface)


<p><br /></p>

## Related Classes

- [AssertionInterface](API-Models-AssertionInterface) (interface)


<p><br /></p>

## Constants

| Name            | Value       | Description |
| --------------- | ----------- | ----------- |
| `OPENAPI_MODEL` | `Assertion` |             |


<p><br /></p>

## Methods

### getContext

```php
public function getContext(): ?array

```

Get the context data for evaluating ABAC conditions. Context provides additional information that can be used when evaluating attribute-based access control (ABAC) conditions. This might include user attributes, resource properties, or environmental factors like time of day.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Assertion.php#L194)


<br />

#### Returns

`array` &#124; `null` — The context data for condition evaluation, or null if not needed


<br />

### getContextualTuples

```php
public function getContextualTuples(): ?OpenFGA\Models\Collections\TupleKeysInterface

```

Get the contextual tuples for this assertion. Contextual tuples provide additional relationship data that should be considered when evaluating the assertion. These are temporary relationships that exist only for the duration of the authorization check, useful for testing &quot;what-if&quot; scenarios.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Assertion.php#L203)


<br />

#### Returns

[`TupleKeysInterface`](API-Models-Collections-TupleKeysInterface) &#124; `null`


<br />

### getExpectation

```php
public function getExpectation(): bool

```

Get the expected result for this assertion. The expectation defines whether the authorization check should return true (access granted) or false (access denied). This is what the assertion will be tested against.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Assertion.php#L212)


<br />

#### Returns

`bool` — True if access should be granted, false if access should be denied


<br />

### getTupleKey

```php
public function getTupleKey(): OpenFGA\Models\AssertionTupleKeyInterface

```

Get the tuple key that defines what to test. The tuple key specifies the exact authorization question to ask: &quot;Does user X have relation Y on object Z?&quot; This is the core of what the assertion is testing.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Assertion.php#L221)


<br />

#### Returns

[`AssertionTupleKeyInterface`](API-Models-AssertionTupleKeyInterface) — The tuple key defining the authorization question


<br />

### jsonSerialize

```php
public function jsonSerialize(): array

```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Assertion.php#L230)


<br />

#### Returns

`array`


<br />

### schema

*<small>Implements Models\AssertionInterface</small>*

```php
public function schema(): SchemaInterface

```

Get the schema definition for this model. This method returns the schema that defines the structure, validation rules, and serialization behavior for this model class. The schema is used for data validation, transformation, and ensuring consistency across API operations with the OpenFGA service. Each model&#039;s schema defines: - Required and optional properties - Data types and format constraints - Nested object relationships - Validation rules and business logic constraints The schema system enables the SDK to automatically validate incoming data, transform between different representations, and ensure compliance with the OpenFGA API specification.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/ModelInterface.php#L52)


<br />

#### Returns

`SchemaInterface` — The schema definition containing validation rules and property specifications for this model
