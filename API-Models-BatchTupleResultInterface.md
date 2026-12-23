
Interface for batch tuple operation results.

Defines the contract for tracking and analyzing the results of batch tuple operations, including success rates, responses, and error handling.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)
  - [`getErrors()`](#geterrors)
  - [`getFailedChunks()`](#getfailedchunks)
  - [`getFirstError()`](#getfirsterror)
  - [`getResponses()`](#getresponses)
  - [`getSuccessRate()`](#getsuccessrate)
  - [`getSuccessfulChunks()`](#getsuccessfulchunks)
  - [`getTotalChunks()`](#gettotalchunks)
  - [`getTotalOperations()`](#gettotaloperations)
  - [`isCompleteFailure()`](#iscompletefailure)
  - [`isCompleteSuccess()`](#iscompletesuccess)
  - [`isPartialSuccess()`](#ispartialsuccess)
  - [`jsonSerialize()`](#jsonserialize)
  - [`schema()`](#schema)
  - [`throwOnFailure()`](#throwonfailure)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Models`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Models/BatchTupleResultInterface.php)


<p><br /></p>

## Implements

- [`ModelInterface`](API-Models-ModelInterface)
- `JsonSerializable`


<p><br /></p>

## Related Classes

- [BatchTupleResult](API-Models-BatchTupleResult) (implementation)


<p><br /></p>

## Methods

### getErrors

```php
public function getErrors(): array<Throwable>
```

Get all errors from failed chunks.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/BatchTupleResultInterface.php#L32)


<br />

#### Returns

`array`&lt;`Throwable`&gt; — Errors from failed API calls


<br />

### getFailedChunks

```php
public function getFailedChunks(): int
```

Get the number of chunks that failed.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/BatchTupleResultInterface.php#L39)


<br />

#### Returns

`int` — Number of failed API requests


<br />

### getFirstError

```php
public function getFirstError(): Throwable|null
```

Get the first error that occurred.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/BatchTupleResultInterface.php#L46)


<br />

#### Returns

`Throwable` &#124; `null` — The first error, or null if no errors occurred


<br />

### getResponses

```php
public function getResponses(): array<mixed>
```

Get all successful responses from completed chunks.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/BatchTupleResultInterface.php#L53)


<br />

#### Returns

`array`&lt;`mixed`&gt; — Responses from successful API calls


<br />

### getSuccessRate

```php
public function getSuccessRate(): float
```

Calculate the success rate as a percentage.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/BatchTupleResultInterface.php#L67)


<br />

#### Returns

`float` — Success rate from 0.0 to 1.0


<br />

### getSuccessfulChunks

```php
public function getSuccessfulChunks(): int
```

Get the number of chunks that completed successfully.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/BatchTupleResultInterface.php#L60)


<br />

#### Returns

`int` — Number of successful API requests


<br />

### getTotalChunks

```php
public function getTotalChunks(): int
```

Get the total number of chunks that were processed.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/BatchTupleResultInterface.php#L74)


<br />

#### Returns

`int` — Number of API requests made


<br />

### getTotalOperations

```php
public function getTotalOperations(): int
```

Get the total number of tuple operations that were requested.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/BatchTupleResultInterface.php#L81)


<br />

#### Returns

`int` — Total operations across all chunks


<br />

### isCompleteFailure

```php
public function isCompleteFailure(): bool
```

Check if all chunks failed.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/BatchTupleResultInterface.php#L88)


<br />

#### Returns

`bool` — True if no chunks succeeded


<br />

### isCompleteSuccess

```php
public function isCompleteSuccess(): bool
```

Check if all chunks completed successfully.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/BatchTupleResultInterface.php#L95)


<br />

#### Returns

`bool` — True if no chunks failed


<br />

### isPartialSuccess

```php
public function isPartialSuccess(): bool
```

Check if some chunks succeeded and some failed.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/BatchTupleResultInterface.php#L102)


<br />

#### Returns

`bool` — True if there were both successes and failures


<br />

### jsonSerialize

```php
public function jsonSerialize()
```


<br />

### schema

```php
public static function schema(): SchemaInterface
```

Get the JSON schema for this model.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/BatchTupleResultInterface.php#L25)


<br />

#### Returns

[`SchemaInterface`](API-Schemas-SchemaInterface) — The schema definition


<br />

### throwOnFailure

```php
public function throwOnFailure(): void
```

Throw an exception if any chunks failed.

If there were failures, throws the first error that occurred. This is useful for treating partial failures as complete failures when strict error handling is required.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/BatchTupleResultInterface.php#L113)


<br />

#### Returns

`void`


<br />

#### Throws

- `Throwable` — The first error that occurred
