
The condition a relationship tuple is written with: a condition&#039;s name and the context stored with it. Pass one to `tuple()` or `TupleKey` to make a relationship conditional, such as `new RelationshipCondition(&#039;in_region&#039;, [&#039;allowed&#039; =&gt; [&#039;us&#039;, &#039;ca&#039;]])`, and read one back from every tuple the server returns with a condition. The condition itself, its expression and parameters, belongs to the authorization model; see `Condition`.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Constants](#constants)
- [Methods](#methods)

- [`getContext()`](#getcontext)
  - [`getName()`](#getname)
  - [`jsonSerialize()`](#jsonserialize)
  - [`schema()`](#schema)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Models`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Models/RelationshipCondition.php)


<p><br /></p>

## Implements

- [`RelationshipConditionInterface`](API-Models-RelationshipConditionInterface)
- `JsonSerializable`
- [`ModelInterface`](API-Models-ModelInterface)


<p><br /></p>

## Related Classes

- [RelationshipConditionInterface](API-Models-RelationshipConditionInterface) (interface)


<p><br /></p>

## Constants

| Name            | Value                   | Description |
| --------------- | ----------------------- | ----------- |
| `OPENAPI_MODEL` | `RelationshipCondition` |             |


<p><br /></p>

## Methods

### getContext

```php
public function getContext(): ?array

```

Get the context stored with the relationship. These values are evaluated together with the context given at check time, so a tuple can carry the values that belong to the grant itself, such as `[&#039;allowed&#039; =&gt; [&#039;us&#039;, &#039;ca&#039;]]`. A context read from the server may have integer keys when the stored JSON object has only numeric keys.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/RelationshipCondition.php#L57)


<br />

#### Returns

`array` &#124; `null` — The stored context, or null if none was given


<br />

### getName

```php
public function getName(): string

```

Get the name of the condition the relationship is written with. The name refers to a condition defined in the authorization model, such as `in_region`.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/RelationshipCondition.php#L66)


<br />

#### Returns

`string` — The name of a condition in the authorization model


<br />

### jsonSerialize

```php
public function jsonSerialize(): array

```

Serialize the condition for JSON encoding. The condition is written as its name and, when one is set, its context, which is always written as a JSON object, `{}` included.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/RelationshipCondition.php#L75)


<br />

#### Returns

`array` — The serialized condition, for example `[&#039;name&#039; =&gt; &#039;in_region&#039;]`


<br />

### schema

*<small>Implements Models\RelationshipConditionInterface</small>*

```php
public function schema(): SchemaInterface

```

Get the schema definition for this model. This method returns the schema that defines the structure, validation rules, and serialization behavior for this model class. The schema is used for data validation, transformation, and ensuring consistency across API operations with the OpenFGA service. Each model&#039;s schema defines: - Required and optional properties - Data types and format constraints - Nested object relationships - Validation rules and business logic constraints The schema system enables the SDK to automatically validate incoming data, transform between different representations, and ensure compliance with the OpenFGA API specification.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/ModelInterface.php#L52)


<br />

#### Returns

`SchemaInterface` — The schema definition containing validation rules and property specifications for this model
