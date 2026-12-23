
Manages ambient context for OpenFGA operations.

This interface provides a way to manage and access contextual information (client, store, and model) throughout the execution of OpenFGA operations. It implements a stack-based context system that allows nested contexts. Each Fiber keeps its own stack, so concurrent Fibers never see each other's contexts; a Fiber that has not entered a context reads the one outside any Fiber.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Related Classes](#related-classes)
- [Methods](#methods)
  - [`current()`](#current)
  - [`depth()`](#depth)
  - [`getClient()`](#getclient)
  - [`getModel()`](#getmodel)
  - [`getPrevious()`](#getprevious)
  - [`getStore()`](#getstore)
  - [`hasContext()`](#hascontext)
  - [`with()`](#with)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Context`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Context/ContextInterface.php)


<p><br /></p>

## Related Classes

- [Context](API-Context-Context) (implementation)


<p><br /></p>

## Methods

### current

```php
public static function current(): self
```

Get the current ambient context.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Context/ContextInterface.php#L30)


<br />

#### Returns

`self` — The innermost active context


<br />

#### Throws

- `RuntimeException` — when no context is active


<br />

### depth

```php
public static function depth(): int
```

Get the current nesting depth of contexts.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Context/ContextInterface.php#L37)


<br />

#### Returns

`int` — The number of active contexts in the stack


<br />

### getClient

```php
public static function getClient(): ClientInterface|null
```

Get the current client.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Context/ContextInterface.php#L44)


<br />

#### Returns

[`ClientInterface`](API-ClientInterface) &#124; `null` — The current client instance or null if not set


<br />

### getModel

```php
public static function getModel(): AuthorizationModelInterface|string|null
```

Get the current authorization model.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Context/ContextInterface.php#L51)


<br />

#### Returns

[`AuthorizationModelInterface`](API-Models-AuthorizationModelInterface) &#124; `string` &#124; `null` — The current model instance, model ID, or null if not set


<br />

### getPrevious

```php
public static function getPrevious(): self|null
```

Get the previous context in the stack.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Context/ContextInterface.php#L58)


<br />

#### Returns

`self` &#124; `null` — The context the current one was entered in, or null when there is none


<br />

### getStore

```php
public static function getStore(): StoreInterface|string|null
```

Get the current store.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Context/ContextInterface.php#L65)


<br />

#### Returns

[`StoreInterface`](API-Models-StoreInterface) &#124; `string` &#124; `null` — The current store instance, store ID, or null if not set


<br />

### hasContext

```php
public static function hasContext(): bool
```

Check if an ambient context is currently active.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Context/ContextInterface.php#L72)


<br />

#### Returns

`bool` — True if at least one context is active, false otherwise


<br />

### with

```php
public static function with(
    callable $fn,
    ?OpenFGA\ClientInterface $client = null,
    StoreInterface|string|null $store = null,
    AuthorizationModelInterface|string|null $model = null,
): T
```

Execute a callable within a new ambient context.

An inner context that sets a different store (compared by ID) and no model does not inherit the outer model, so the server uses that store's latest model.

Inside a context that sets a model, passing `null` as a helper's model does not select the store's latest model; pass the model ID explicitly.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Context/ContextInterface.php#L94)


<br />

#### Parameters

| Name      | Type                                                                                                    | Description                                |
| --------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------ |
| `$fn`     | `callable(): T`                                                                                         | The callable to execute within the context |
| `$client` | [`ClientInterface`](API-ClientInterface) &#124; `null`                                                | Optional client for the context            |
| `$store`  | [`StoreInterface`](API-Models-StoreInterface) &#124; `string` &#124; `null`                           | Optional store for the context             |
| `$model`  | [`AuthorizationModelInterface`](API-Models-AuthorizationModelInterface) &#124; `string` &#124; `null` | Optional model for the context             |


<br />

#### Returns

`T` — The result of the callable execution


<br />

#### Throws

- `Throwable` — Re-throws any exception from the callable
