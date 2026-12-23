
Represents a change to a relationship tuple in your authorization store.

When you modify relationships in OpenFGA (adding or removing tuples), each change is tracked as a TupleChange. This allows you to see the history of authorization changes, audit permissions over time, and understand when relationships were established or removed.

Use this when you need to track or review the history of relationship changes in your application, such as for compliance auditing or debugging permission issues.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Constants](#constants)
- [Methods](#methods)
  - [Constructor](#constructor)
  - [`fromArray()`](#fromarray)
  - [`getOperation()`](#getoperation)
  - [`getTimestamp()`](#gettimestamp)
  - [`getTupleKey()`](#gettuplekey)
  - [`jsonSerialize()`](#jsonserialize)
  - [`schema()`](#schema)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Models`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Models/TupleChange.php)


<p><br /></p>

## Implements

- [`TupleChangeInterface`](API-Models-TupleChangeInterface)
- `JsonSerializable`
- [`ModelInterface`](API-Models-ModelInterface)


<p><br /></p>

## Related Classes

- [TupleChangeInterface](API-Models-TupleChangeInterface) (interface)
- [TupleChanges](API-Models-Collections-TupleChanges) (collection)


<p><br /></p>

## Constants

| Name            | Value         | Description |
| --------------- | ------------- | ----------- |
| `OPENAPI_MODEL` | `TupleChange` |             |


<p><br /></p>

## Methods

### Constructor

```php
public function __construct(TupleKeyInterface $tupleKey, TupleOperation $operation, DateTimeImmutable $timestamp)
```

Create a new tuple change record.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/TupleChange.php#L38)


<br />

#### Parameters

| Name         | Type                                                  | Description                                                      |
| ------------ | ----------------------------------------------------- | ---------------------------------------------------------------- |
| `$tupleKey`  | [`TupleKeyInterface`](API-Models-TupleKeyInterface)           | The relationship tuple that was changed (user, relation, object) |
| `$operation` | [`TupleOperation`](API-Models-Enums-TupleOperation) | Whether this was a WRITE (add) or DELETE (remove) operation      |
| `$timestamp` | `DateTimeImmutable`                                   | When this change occurred                                        |


<br />

### fromArray

```php
public static function fromArray(array $data): self
```

Create TupleChange from array data.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/TupleChange.php#L51)


<br />

#### Parameters

| Name    | Type                                                                                   | Description               |
| ------- | -------------------------------------------------------------------------------------- | ------------------------- |
| `$data` | `array{tuple_key: TupleKeyInterface, operation: string, timestamp: DateTimeImmutable}` | The array data to convert |


<br />

#### Returns

`self` — The created TupleChange instance


<br />

### getOperation

```php
public function getOperation(): OpenFGA\Models\Enums\TupleOperation
```

Get the type of operation performed on the tuple.

Operations indicate whether the tuple was written (created) or deleted from the authorization store. This information is crucial for understanding the nature of the change.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/TupleChange.php#L80)


<br />

#### Returns

[`TupleOperation`](API-Models-Enums-TupleOperation) — The operation type (write or delete)


<br />

### getTimestamp

```php
public function getTimestamp(): DateTimeImmutable
```

Get the timestamp when this tuple change occurred.

Timestamps help track the chronological order of changes and provide audit trail capabilities. They are essential for understanding the sequence of relationship modifications.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/TupleChange.php#L89)


<br />

#### Returns

`DateTimeImmutable` — The change timestamp


<br />

### getTupleKey

```php
public function getTupleKey(): OpenFGA\Models\TupleKeyInterface
```

Get the tuple key that was affected by this change.

The tuple key identifies which specific relationship was created or deleted, containing the user, relation, object, and optional condition information.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/TupleChange.php#L98)


<br />

#### Returns

[`TupleKeyInterface`](API-Models-TupleKeyInterface) — The tuple key that was modified


<br />

### jsonSerialize

```php
public function jsonSerialize(): array
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/TupleChange.php#L107)


<br />

#### Returns

`array`&lt;`string`, `mixed`&gt;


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

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/TupleChange.php#L64)


<br />

#### Returns

[`SchemaInterface`](API-Schemas-SchemaInterface) — The schema definition containing validation rules and property specifications for this model
