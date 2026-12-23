
The object an AuthZEN request asks about, such as a document, folder or repository.

Create one with the type and id of an object in your authorization model, such as `new Resource('document', 'roadmap')`, to ask whether a subject may act on it. A resource search returns its results as resources too.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Constants](#constants)
- [Methods](#methods)
  - [Constructor](#constructor)
  - [`getId()`](#getid)
  - [`getProperties()`](#getproperties)
  - [`getType()`](#gettype)
  - [`jsonSerialize()`](#jsonserialize)
  - [`schema()`](#schema)

</details>


<p><br /></p>

## Namespace

`OpenFGA\AuthZen\Models`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Models/Resource.php)


<p><br /></p>

## Implements

- [`ResourceInterface`](API-AuthZen-Models-ResourceInterface)
- `JsonSerializable`
- [`ModelInterface`](API-Models-ModelInterface)


<p><br /></p>

## Related Classes

- [ResourceInterface](API-AuthZen-Models-ResourceInterface) (interface)


<p><br /></p>

## Constants

| Name            | Value      | Description |
| --------------- | ---------- | ----------- |
| `OPENAPI_MODEL` | `Resource` |             |


<p><br /></p>

## Methods

### Constructor

```php
public function __construct(string $type, string $id, array<string, mixed>|null $properties = null)
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Models/Resource.php#L38)


<br />

#### Parameters

| Name          | Type                                           | Description                                                                                          |
| ------------- | ---------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `$type`       | `string`                                       | The resource's type in your authorization model, for example `'document'`                            |
| `$id`         | `string`                                       | The resource's identifier within its type, for example `'roadmap'`                                   |
| `$properties` | `array`&lt;`string`, `mixed`&gt; &#124; `null` | Optional attributes of the resource, for example `['owner' => 'anne']`; always sent as a JSON object |


<br />

### getId

```php
public function getId(): string
```

Get the identifier of the resource within its type.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Models/Resource.php#L69)


<br />

#### Returns

`string` — The identifier, for example `'roadmap'`


<br />

### getProperties

```php
public function getProperties(): ?array
```

Get the attributes sent with the resource.

Properties carry extra facts about the resource, such as `['owner' => 'anne']`. They are always sent as a JSON object, `{}` included.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Models/Resource.php#L80)


<br />

#### Returns

`array`&lt;`string`, `mixed`&gt; &#124; `null` — The properties, or null when none were given


<br />

### getType

```php
public function getType(): string
```

Get the type of the resource.

The type is one of the types in your authorization model.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Models/Resource.php#L91)


<br />

#### Returns

`string` — The type, for example `'document'`


<br />

### jsonSerialize

```php
public function jsonSerialize(): array
```

Serialize the resource for JSON encoding.

The resource is written as its type and id and, when they are set, its properties, which are always written as a JSON object.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Models/Resource.php#L102)


<br />

#### Returns

`array`&lt;`string`, `mixed`&gt; — The serialized resource, for example `['type' => 'document', 'id' => 'roadmap']`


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

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Models/Resource.php#L51)


<br />

#### Returns

[`SchemaInterface`](API-Schemas-SchemaInterface) — The schema definition containing validation rules and property specifications for this model
