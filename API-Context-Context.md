
Ambient Context Manager.

Provides Python-style context management for PHP, allowing functions to access shared context without explicit parameter passing. This enables a more ergonomic API where client, store, and model can be set once and used implicitly by helper functions.

Contexts support inheritance - child contexts automatically inherit values from their parent context unless explicitly overridden. This allows for flexible nesting where you can override just the pieces you need.

Each Fiber keeps its own context, so concurrent Fibers never read or replace each other's client, store or model. A Fiber that has not entered a context of its own reads the context of the code outside any Fiber. A Fiber started inside another Fiber's context does not inherit that context. Runtimes whose coroutines are not Fibers share one context, so pass the client, store and model to the helpers explicitly there.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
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

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Context/Context.php)


<p><br /></p>

## Implements

- [`ContextInterface`](API-Context-ContextInterface)


<p><br /></p>

## Related Classes

- [ContextInterface](API-Context-ContextInterface) (interface)


<p><br /></p>

## Methods

### current

```php
public static function current(): self
```

Get the current ambient context.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Context/Context.php#L96)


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

[View source](https://github.com/evansims/openfga-php/blob/main/src/Context/Context.php#L105)


<br />

#### Returns

`int` — The number of active contexts in the stack


<br />

### getClient

```php
public static function getClient(): ?OpenFGA\ClientInterface
```

Get the current client.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Context/Context.php#L114)


<br />

#### Returns

[`ClientInterface`](API-ClientInterface) &#124; `null` — The current client instance or null if not set


<br />

### getModel

```php
public static function getModel(): OpenFGA\Models\AuthorizationModelInterface|string|null
```

Get the current authorization model.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Context/Context.php#L123)


<br />

#### Returns

[`AuthorizationModelInterface`](API-Models-AuthorizationModelInterface) &#124; `string` &#124; `null` — The current model instance, model ID, or null if not set


<br />

### getPrevious

```php
public static function getPrevious(): ?self
```

Get the previous context in the stack.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Context/Context.php#L132)


<br />

#### Returns

`self` &#124; `null` — The context the current one was entered in, or null when there is none


<br />

### getStore

```php
public static function getStore(): OpenFGA\Models\StoreInterface|string|null
```

Get the current store.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Context/Context.php#L141)


<br />

#### Returns

[`StoreInterface`](API-Models-StoreInterface) &#124; `string` &#124; `null` — The current store instance, store ID, or null if not set


<br />

### hasContext

```php
public static function hasContext(): bool
```

Check if an ambient context is currently active.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Context/Context.php#L150)


<br />

#### Returns

`bool` — True if at least one context is active, false otherwise


<br />

### with

```php
public static function with(
    callable $fn,
    ?OpenFGA\ClientInterface $client = null,
    OpenFGA\Models\StoreInterface|string|null $store = null,
    OpenFGA\Models\AuthorizationModelInterface|string|null $model = null,
): mixed
```

Execute a callable within a new ambient context.

An inner context that sets a different store (compared by ID) and no model does not inherit the outer model, so the server uses that store's latest model.

Inside a context that sets a model, passing `null` as a helper's model does not select the store's latest model; pass the model ID explicitly.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Context/Context.php#L159)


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
