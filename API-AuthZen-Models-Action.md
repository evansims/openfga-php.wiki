
The action an AuthZEN request asks about, named after a relation in your authorization model.

Create one with a relation's name, such as `new Action('can_read')`, to ask whether a subject may perform it on a resource. An action search returns its results as actions too.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Constants](#constants)
- [Methods](#methods)
  - [Constructor](#constructor)
  - [`getName()`](#getname)
  - [`getProperties()`](#getproperties)
  - [`jsonSerialize()`](#jsonserialize)
  - [`schema()`](#schema)

</details>


<p><br /></p>

## Namespace

`OpenFGA\AuthZen\Models`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Models/Action.php)


<p><br /></p>

## Implements

- [`ActionInterface`](API-AuthZen-Models-ActionInterface)
- `JsonSerializable`
- [`ModelInterface`](API-Models-ModelInterface)


<p><br /></p>

## Related Classes

- [ActionInterface](API-AuthZen-Models-ActionInterface) (interface)
- [Actions](API-AuthZen-Models-Collections-Actions) (collection)


<p><br /></p>

## Constants

| Name            | Value    | Description |
| --------------- | -------- | ----------- |
| `OPENAPI_MODEL` | `Action` |             |


<p><br /></p>

## Methods

### Constructor

```php
public function __construct(string $name, array<string, mixed>|null $properties = null)
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Models/Action.php#L35)


<br />

#### Parameters

| Name          | Type                                           | Description                                                                                        |
| ------------- | ---------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `$name`       | `string`                                       | The relation to check, for example `'can_read'`                                                    |
| `$properties` | `array`&lt;`string`, `mixed`&gt; &#124; `null` | Optional attributes of the action, for example `['method' => 'GET']`; always sent as a JSON object |


<br />

### getName

```php
public function getName(): string
```

Get the name of the action.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Models/Action.php#L64)


<br />

#### Returns

`string` — The name, a relation in your authorization model, for example `'can_read'`


<br />

### getProperties

```php
public function getProperties(): ?array
```

Get the attributes sent with the action.

Properties carry extra facts about the action, such as `['method' => 'GET']`. They are always sent as a JSON object, `{}` included.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Models/Action.php#L75)


<br />

#### Returns

`array`&lt;`string`, `mixed`&gt; &#124; `null` — The properties, or null when none were given


<br />

### jsonSerialize

```php
public function jsonSerialize(): array
```

Serialize the action for JSON encoding.

The action is written as its name and, when they are set, its properties, which are always written as a JSON object.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Models/Action.php#L86)


<br />

#### Returns

`array`&lt;`string`, `mixed`&gt; — The serialized action, for example `['name' => 'can_read']`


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

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Models/Action.php#L47)


<br />

#### Returns

[`SchemaInterface`](API-Schemas-SchemaInterface) — The schema definition containing validation rules and property specifications for this model
