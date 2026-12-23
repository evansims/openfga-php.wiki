
Represents a tuple-to-userset operation node in authorization evaluation trees.

UsersetTreeTupleToUserset defines how to resolve users through tuple-to-userset mappings during authorization evaluation. It specifies which tuples to examine and how to compute the resulting usersets, enabling complex authorization patterns based on indirect relationships.

Use this when working with authorization evaluation trees that involve tuple-to-userset relationship resolution.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Constants](#constants)
- [Methods](#methods)
  - [Constructor](#constructor)
  - [`getComputed()`](#getcomputed)
  - [`getTupleset()`](#gettupleset)
  - [`jsonSerialize()`](#jsonserialize)
  - [`schema()`](#schema)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Models`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Models/UsersetTreeTupleToUserset.php)


<p><br /></p>

## Implements

- [`UsersetTreeTupleToUsersetInterface`](API-Models-UsersetTreeTupleToUsersetInterface)
- `JsonSerializable`
- [`ModelInterface`](API-Models-ModelInterface)


<p><br /></p>

## Related Classes

- [UsersetTreeTupleToUsersetInterface](API-Models-UsersetTreeTupleToUsersetInterface) (interface)


<p><br /></p>

## Constants

| Name            | Value                        | Description |
| --------------- | ---------------------------- | ----------- |
| `OPENAPI_MODEL` | `UsersetTree.TupleToUserset` |             |


<p><br /></p>

## Methods

### Constructor

```php
public function __construct(string $tupleset, array<int, ComputedInterface> $computed)
```

Create a tuple-to-userset node of an expanded tree.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/UsersetTreeTupleToUserset.php#L35)


<br />

#### Parameters

| Name        | Type                                                              | Description                                                                                            |
| ----------- | ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| `$tupleset` | `string`                                                          | The object and relation whose tuples name the related objects, for example `'document:roadmap#parent'` |
| `$computed` | `array`&lt;`int`, [`ComputedInterface`](API-Models-ComputedInterface)&gt; | The usersets of those objects, for example `[new Computed('folder:product#viewer')]`                   |


<br />

### getComputed

```php
public function getComputed(): array<int, ComputedInterface>
```

Get the array of computed usersets for the tuple-to-userset operation.

This returns a collection of computed userset references that define how to resolve the users from the tuple-to-userset mapping in the tree expansion.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/UsersetTreeTupleToUserset.php#L62)


<br />

#### Returns

`array`&lt;`int`, [`ComputedInterface`](API-Models-ComputedInterface)&gt; — Array of computed userset references


<br />

### getTupleset

```php
public function getTupleset(): string
```

Get the tupleset string identifying which tuples to use for computation.

This string identifies the specific tupleset that should be used to resolve users through the tuple-to-userset operation during tree expansion.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/UsersetTreeTupleToUserset.php#L71)


<br />

#### Returns

`string` — The tupleset identifier string


<br />

### jsonSerialize

```php
public function jsonSerialize(): array
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/UsersetTreeTupleToUserset.php#L80)


<br />

#### Returns

`array{tupleset: string, computed: array<int, array{userset: string}>}`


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

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/UsersetTreeTupleToUserset.php#L45)


<br />

#### Returns

[`SchemaInterface`](API-Schemas-SchemaInterface) — The schema definition containing validation rules and property specifications for this model
