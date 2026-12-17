
Ambient Context Manager. Provides Python-style context management for PHP, allowing functions to access shared context without explicit parameter passing. This enables a more ergonomic API where client, store, and model can be set once and used implicitly by helper functions. Contexts support inheritance - child contexts automatically inherit values from their parent context unless explicitly overridden. This allows for flexible nesting where you can override just the pieces you need. Each Fiber keeps its own context, so concurrent Fibers never read or replace each other&#039;s client, store or model. A Fiber that has not entered a context of its own reads the context of the code outside any Fiber. A Fiber started inside another Fiber&#039;s context does not inherit that context. Runtimes whose coroutines are not Fibers share one context, so pass the client, store and model to the helpers explicitly there.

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

*<small>Implements Context\ContextInterface</small>*

```php
public function current(): OpenFGA\Context\ContextInterface

```

Get the current ambient context.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Context/ContextInterface.php#L28)


<br />

#### Returns

[`ContextInterface`](API-Context-ContextInterface)


<br />

### depth

*<small>Implements Context\ContextInterface</small>*

```php
public function depth(): int

```

Get the current nesting depth of contexts.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Context/ContextInterface.php#L35)


<br />

#### Returns

`int` — The number of active contexts in the stack


<br />

### getClient

*<small>Implements Context\ContextInterface</small>*

```php
public function getClient(): ClientInterface|null

```

Get the current client.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Context/ContextInterface.php#L42)


<br />

#### Returns

[`ClientInterface`](API-ClientInterface) &#124; `null` — The current client instance or null if not set


<br />

### getModel

*<small>Implements Context\ContextInterface</small>*

```php
public function getModel(): AuthorizationModelInterface|string|null

```

Get the current authorization model.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Context/ContextInterface.php#L49)


<br />

#### Returns

[`AuthorizationModelInterface`](API-Models-AuthorizationModelInterface) &#124; `string` &#124; `null` — The current model instance, model ID, or null if not set


<br />

### getPrevious

*<small>Implements Context\ContextInterface</small>*

```php
public function getPrevious(): ?OpenFGA\Context\ContextInterface

```

Get the previous context in the stack.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Context/ContextInterface.php#L54)


<br />

#### Returns

[`ContextInterface`](API-Context-ContextInterface) &#124; `null`


<br />

### getStore

*<small>Implements Context\ContextInterface</small>*

```php
public function getStore(): StoreInterface|string|null

```

Get the current store.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Context/ContextInterface.php#L61)


<br />

#### Returns

[`StoreInterface`](API-Models-StoreInterface) &#124; `string` &#124; `null` — The current store instance, store ID, or null if not set


<br />

### hasContext

*<small>Implements Context\ContextInterface</small>*

```php
public function hasContext(): bool

```

Check if an ambient context is currently active.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Context/ContextInterface.php#L68)


<br />

#### Returns

`bool` — True if at least one context is active, false otherwise


<br />

### with

*<small>Implements Context\ContextInterface</small>*

```php
public function with(
    callable $fn,
    ?OpenFGA\ClientInterface $client = NULL,
    StoreInterface|string|null $store = NULL,
    AuthorizationModelInterface|string|null $model = NULL,
): T

```

Execute a callable within a new ambient context. An inner context that sets a different store (compared by ID) and no model does not inherit the outer model, so the server uses that store&#039;s latest model. Inside a context that sets a model, passing `null` as a helper&#039;s model does not select the store&#039;s latest model; pass the model ID explicitly.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Context/ContextInterface.php#L90)


<br />

#### Parameters

| Name      | Type                                                                                                    | Description                     |
| --------- | ------------------------------------------------------------------------------------------------------- | ------------------------------- |
| `$fn`     | `callable`                                                                                              |                                 |
| `$client` | [`ClientInterface`](API-ClientInterface) &#124; `null`                                                | Optional client for the context |
| `$store`  | [`StoreInterface`](API-Models-StoreInterface) &#124; `string` &#124; `null`                           | Optional store for the context  |
| `$model`  | [`AuthorizationModelInterface`](API-Models-AuthorizationModelInterface) &#124; `string` &#124; `null` | Optional model for the context  |


<br />

#### Returns

`T` — The result of the callable execution
