
Factory for creating RequestManager instances. This factory encapsulates the creation of RequestManager instances with the appropriate configuration for different use cases (normal requests vs batch operations).

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Methods](#methods)

- [`create()`](#create)
  - [`createForBatch()`](#createforbatch)
  - [`createWithRetries()`](#createwithretries)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Network`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Network-RequestManagerFactory.php)


<p><br /></p>

## Methods

### create

```php
public function create(): RequestManager

```

Create a RequestManager for normal operations.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Network-RequestManagerFactory.php#L55)


<br />

#### Returns

[`RequestManager`](RequestManager) — A RequestManager configured with default retry settings


<br />

### createForBatch

```php
public function createForBatch(): RequestManager

```

Create a RequestManager for batch operations (no HTTP retries).

[View source](https://github.com/evansims/openfga-php/blob/main/src/Network-RequestManagerFactory.php#L77)


<br />

#### Returns

[`RequestManager`](RequestManager) — A RequestManager configured with retries disabled


<br />

### createWithRetries

```php
public function createWithRetries(int $maxRetries): RequestManager

```

Create a RequestManager with custom retry configuration.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Network-RequestManagerFactory.php#L101)


<br />

#### Parameters

| Name          | Type  | Description                      |
| ------------- | ----- | -------------------------------- |
| `$maxRetries` | `int` | Maximum number of retry attempts |


<br />

#### Returns

[`RequestManager`](RequestManager) — A RequestManager configured with the specified retry limit
