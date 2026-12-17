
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

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Models/BatchCheckItem.php)


<p><br /></p>

## Implements

- [`BatchCheckItemInterface`](API-Models-BatchCheckItemInterface)
- `JsonSerializable`
- [`ModelInterface`](API-Models-ModelInterface)


<p><br /></p>

## Related Classes

- [BatchCheckItemInterface](API-Models-BatchCheckItemInterface) (interface)
- [BatchCheckItems](API-Models-Collections-BatchCheckItems) (collection)


<p><br /></p>

## Constants

| Name            | Value            | Description |
| --------------- | ---------------- | ----------- |
| `OPENAPI_MODEL` | `BatchCheckItem` |             |


<p><br /></p>

## Methods

### getContext

```php
public function getContext(): ?object

```

Get the context object for this check. This provides additional context data that can be used by conditions in the authorization model during evaluation.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/BatchCheckItem.php#L192)


<br />

#### Returns

`object` &#124; `null`


<br />

### getContextualTuples

```php
public function getContextualTuples(): ?OpenFGA\Models\Collections\TupleKeysInterface

```

Get the contextual tuples for this check. These are additional tuples that are evaluated only for this specific check and are not persisted in the store.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/BatchCheckItem.php#L201)


<br />

#### Returns

[`TupleKeysInterface`](API-Models-Collections-TupleKeysInterface) &#124; `null`


<br />

### getCorrelationId

```php
public function getCorrelationId(): string

```

Get the correlation ID for this batch check item. This unique identifier maps the result back to this specific check. Must be alphanumeric characters or hyphens, maximum 36 characters.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/BatchCheckItem.php#L210)


<br />

#### Returns

`string` — The correlation ID


<br />

### getTupleKey

```php
public function getTupleKey(): OpenFGA\Models\TupleKeyInterface

```

Get the tuple key to be checked. This defines the user, relation, and object for the authorization check. The tuple is sent by its user, relation and object; a condition on it is not sent, because the API does not take one. Pass the values a condition needs as the context.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/BatchCheckItem.php#L219)


<br />

#### Returns

[`TupleKeyInterface`](API-Models-TupleKeyInterface) — The tuple key for this check


<br />

### jsonSerialize

```php
public function jsonSerialize(): array<string, mixed>

```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/BatchCheckItem.php#L234)


<br />

#### Returns

`array`&lt;`string`, `mixed`&gt;


<br />

### schema

*<small>Implements Models\BatchCheckItemInterface</small>*

```php
public function schema(): SchemaInterface

```

Get the schema definition for this model. This method returns the schema that defines the structure, validation rules, and serialization behavior for this model class. The schema is used for data validation, transformation, and ensuring consistency across API operations with the OpenFGA service. Each model&#039;s schema defines: - Required and optional properties - Data types and format constraints - Nested object relationships - Validation rules and business logic constraints The schema system enables the SDK to automatically validate incoming data, transform between different representations, and ensure compliance with the OpenFGA API specification.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/ModelInterface.php#L52)


<br />

#### Returns

`SchemaInterface` — The schema definition containing validation rules and property specifications for this model


<br />

### toArray

```php
public function toArray(): array<string, mixed>

```

Write the item as an array that `fromArray()` reads back as the same item. This is the in-process round trip, such as for caching an item or queueing a check: `tuple_key` holds the checked tuple with its condition, `contextual_tuples` a list of tuple arrays with their conditions, and `context` the context object as it is. It is not what the API takes; `jsonSerialize()` writes that shape.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/BatchCheckItem.php#L257)


<br />

#### Returns

`array`&lt;`string`, `mixed`&gt; — The item, such as `[&#039;tuple_key&#039; =&gt; [...], &#039;correlation_id&#039; =&gt; &#039;check-1&#039;]`
