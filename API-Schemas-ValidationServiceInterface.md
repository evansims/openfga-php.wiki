
Service for validating data against schemas.

This service encapsulates the validation logic, separating it from object construction concerns. It validates data structures against registered schemas and provides detailed error reporting.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Related Classes](#related-classes)
- [Methods](#methods)
  - [`hasSchema()`](#hasschema)
  - [`registerSchema()`](#registerschema)
  - [`validate()`](#validate)
  - [`validateProperty()`](#validateproperty)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Schemas`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Schemas/ValidationServiceInterface.php)


<p><br /></p>

## Related Classes

- [ValidationService](API-Schemas-ValidationService) (implementation)


<p><br /></p>

## Methods

### hasSchema

```php
public function hasSchema(string $className): bool
```

Check if a schema is registered for a class.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Schemas/ValidationServiceInterface.php#L24)


<br />

#### Parameters

| Name         | Type     | Description             |
| ------------ | -------- | ----------------------- |
| `$className` | `string` | The class name to check |


<br />

#### Returns

`bool` — True if schema is registered


<br />

### registerSchema

```php
public function registerSchema(SchemaInterface $schema): self
```

Register a schema for validation.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Schemas/ValidationServiceInterface.php#L32)


<br />

#### Parameters

| Name      | Type                                    | Description            |
| --------- | --------------------------------------- | ---------------------- |
| `$schema` | [`SchemaInterface`](API-Schemas-SchemaInterface) | The schema to register |


<br />

#### Returns

`self` — For method chaining


<br />

### validate

```php
public function validate(mixed $data, string $className): array<string, mixed>
```

Validate data against a schema.

Validates the provided data against the schema for the specified class. This method only validates structure and types, it does not construct objects.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Schemas/ValidationServiceInterface.php#L47)


<br />

#### Parameters

| Name         | Type     | Description                                     |
| ------------ | -------- | ----------------------------------------------- |
| `$data`      | `mixed`  | The data to validate                            |
| `$className` | `string` | The class name whose schema to validate against |


<br />

#### Returns

`array`&lt;`string`, `mixed`&gt; — The validated data (may be normalized/cleaned)


<br />

#### Throws

- [`SerializationException`](API-Exceptions-SerializationException) — If validation fails


<br />

### validateProperty

```php
public function validateProperty(mixed $value, SchemaPropertyInterface $property, string $path): mixed
```

Validate a property value against its schema definition.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Schemas/ValidationServiceInterface.php#L60)


<br />

#### Parameters

| Name        | Type                                                    | Description                           |
| ----------- | ------------------------------------------------------- | ------------------------------------- |
| `$value`    | `mixed`                                                 | The value to validate                 |
| `$property` | [`SchemaPropertyInterface`](API-Schemas-SchemaPropertyInterface) | The property schema                   |
| `$path`     | `string`                                                | The property path for error reporting |


<br />

#### Returns

`mixed` — The validated value


<br />

#### Throws

- [`SerializationException`](API-Exceptions-SerializationException) — If validation fails
