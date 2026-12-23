
The paging details an AuthZEN search returns with its results.

An empty next token means there are no more results. The SDK does not fetch further pages for you: pass the next token to the same search when you want the next page.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Constants](#constants)
- [Methods](#methods)
  - [Constructor](#constructor)
  - [`getCount()`](#getcount)
  - [`getNextToken()`](#getnexttoken)
  - [`getTotal()`](#gettotal)
  - [`hasMore()`](#hasmore)
  - [`jsonSerialize()`](#jsonserialize)
  - [`schema()`](#schema)

</details>


<p><br /></p>

## Namespace

`OpenFGA\AuthZen\Models`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Models/Page.php)


<p><br /></p>

## Implements

- [`PageInterface`](API-AuthZen-Models-PageInterface)
- `JsonSerializable`
- [`ModelInterface`](API-Models-ModelInterface)


<p><br /></p>

## Related Classes

- [PageInterface](API-AuthZen-Models-PageInterface) (interface)


<p><br /></p>

## Constants

| Name            | Value          | Description |
| --------------- | -------------- | ----------- |
| `OPENAPI_MODEL` | `PageResponse` |             |


<p><br /></p>

## Methods

### Constructor

```php
public function __construct(string $nextToken = '', int $count = 0, int $total = 0)
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Models/Page.php#L34)


<br />

#### Parameters

| Name         | Type     | Description                                                               |
| ------------ | -------- | ------------------------------------------------------------------------- |
| `$nextToken` | `string` | The token that fetches the next page, or an empty string on the last page |
| `$count`     | `int`    | The number of results in this page                                        |
| `$total`     | `int`    | The total number of results, or 0 when the server does not know it        |


<br />

### getCount

```php
public function getCount(): int
```

Get the number of results in this page.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Models/Page.php#L65)


<br />

#### Returns

`int` — The number of results in this page


<br />

### getNextToken

```php
public function getNextToken(): string
```

Get the token that fetches the next page.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Models/Page.php#L76)


<br />

#### Returns

`string` — The token, or an empty string when this is the last page


<br />

### getTotal

```php
public function getTotal(): int
```

Get the total number of results across every page.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Models/Page.php#L87)


<br />

#### Returns

`int` — The total, or 0 when the server does not know it


<br />

### hasMore

```php
public function hasMore(): bool
```

Check whether another page follows this one.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Models/Page.php#L98)


<br />

#### Returns

`bool` — True when the next token is not empty, false on the last page


<br />

### jsonSerialize

```php
public function jsonSerialize(): array
```

Serialize the page for JSON encoding.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Models/Page.php#L109)


<br />

#### Returns

`array{next_token: string, count: int, total: int}` — The serialized page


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

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Models/Page.php#L47)


<br />

#### Returns

[`SchemaInterface`](API-Schemas-SchemaInterface) — The schema definition containing validation rules and property specifications for this model
