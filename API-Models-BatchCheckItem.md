
Represents a single item in a batch check request. Each batch check item contains a tuple key to check, an optional context, optional contextual tuples, and a correlation ID to map the result back to this specific check.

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
  - [`getCorrelationId()`](#getcorrelationid)
  - [`getTupleKey()`](#gettuplekey)
  - [`jsonSerialize()`](#jsonserialize)
  - [`schema()`](#schema)
  - [`toArray()`](#toarray)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Models`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Models-BatchCheckItem.php)


<p><br /></p>

## Implements

- [`BatchCheckItemInterface`](BatchCheckItemInterface)
- `JsonSerializable`
- [`ModelInterface`](ModelInterface)


<p><br /></p>

## Related Classes

- [BatchCheckItemInterface](Models-BatchCheckItemInterface) (interface)
- [BatchCheckItems](Models/Collections-BatchCheckItems) (collection)


<p><br /></p>

## Constants

| Name            | Value            | Description |
| --------------- | ---------------- | ----------- |
| `OPENAPI_MODEL` | `BatchCheckItem` |             |


<p><br /></p>

## Methods


<br />

### getContext

```php
public function getContext(): ?object

```

Get the context object for this check. This provides additional context data that can be used by conditions in the authorization model during evaluation.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models-BatchCheckItem.php#L195)


<br />

#### Returns

`object` &#124; `null`


<br />

### getContextualTuples

```php
public function getContextualTuples(): ?OpenFGA\Models\Collections\TupleKeysInterface

```

Get the contextual tuples for this check. These are additional tuples that are evaluated only for this specific check and are not persisted in the store.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models-BatchCheckItem.php#L204)


<br />

#### Returns

[`TupleKeysInterface`](Models/Collections-TupleKeysInterface) &#124; `null`


<br />

### getCorrelationId

```php
public function getCorrelationId(): string

```

Get the correlation ID for this batch check item. This unique identifier maps the result back to this specific check. Must be alphanumeric characters or hyphens, maximum 36 characters.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models-BatchCheckItem.php#L213)


<br />

#### Returns

`string` — The correlation ID


<br />

### getTupleKey

```php
public function getTupleKey(): OpenFGA\Models\TupleKeyInterface

```

Get the tuple key to be checked. This defines the user, relation, and object for the authorization check.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models-BatchCheckItem.php#L222)


<br />

#### Returns

[`TupleKeyInterface`](TupleKeyInterface) — The tuple key for this check


<br />

### jsonSerialize

```php
public function jsonSerialize(): array<string, mixed>

```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models-BatchCheckItem.php#L233)


<br />

#### Returns

`array&lt;`string`, `mixed`&gt;`


<br />

### schema

*<small>Implements Models\BatchCheckItemInterface</small>*

```php
public function schema(): SchemaInterface

```

Get the schema definition for this model. This method returns the schema that defines the structure, validation rules, and serialization behavior for this model class. The schema is used for data validation, transformation, and ensuring consistency across API operations with the OpenFGA service. Each model&#039;s schema defines: - Required and optional properties - Data types and format constraints - Nested object relationships - Validation rules and business logic constraints The schema system enables the SDK to automatically validate incoming data, transform between different representations, and ensure compliance with the OpenFGA API specification.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models-ModelInterface.php#L52)


<br />

#### Returns

`SchemaInterface` — The schema definition containing validation rules and property specifications for this model


<br />

### toArray

```php
public function toArray(): array<string, mixed>

```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models-BatchCheckItem.php#L248)


<br />

#### Returns

`array&lt;`string`, `mixed`&gt;`
