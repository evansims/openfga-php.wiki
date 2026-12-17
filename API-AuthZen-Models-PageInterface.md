
Represents where an AuthZEN search page sits in the full result set. A search returns its results a page at a time. Pass `getNextToken()` to the same search to fetch the next page, until `hasMore()` is false.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)

- [`getCount()`](#getcount)
  - [`getNextToken()`](#getnexttoken)
  - [`getTotal()`](#gettotal)
  - [`hasMore()`](#hasmore)
  - [`jsonSerialize()`](#jsonserialize)

</details>


<p><br /></p>

## Namespace

`OpenFGA\AuthZen\Models`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Models/PageInterface.php)


<p><br /></p>

## Implements

- [`ModelInterface`](API-Models-ModelInterface)
- `JsonSerializable`


<p><br /></p>

## Related Classes

- [Page](API-AuthZen-Models-Page) (implementation)


<p><br /></p>

## Methods

### getCount

```php
public function getCount(): int

```

Get the number of results in this page.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Models/PageInterface.php#L30)


<br />

#### Returns

`int` — The number of results in this page


<br />

### getNextToken

```php
public function getNextToken(): string

```

Get the token that fetches the next page.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Models/PageInterface.php#L39)


<br />

#### Returns

`string` — The token, or an empty string when this is the last page


<br />

### getTotal

```php
public function getTotal(): int

```

Get the total number of results across every page.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Models/PageInterface.php#L48)


<br />

#### Returns

`int` — The total, or 0 when the server does not know it


<br />

### hasMore

```php
public function hasMore(): bool

```

Check whether another page follows this one.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Models/PageInterface.php#L57)


<br />

#### Returns

`bool` — True when the next token is not empty, false on the last page


<br />

### jsonSerialize

```php
public function jsonSerialize(): array

```

Serialize the page for JSON encoding.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Models/PageInterface.php#L67)


<br />

#### Returns

`array`
