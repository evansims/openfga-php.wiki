
Defines a parameter type for use in authorization conditions. ConditionParameter represents the type definition for parameters that can be passed to conditions during authorization evaluation. This includes simple types like strings and integers, as well as complex types like lists and maps with their own generic type parameters. Use this interface when defining conditions that accept typed parameters, ensuring type safety during authorization evaluation.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)

- [`getGenericTypes()`](#getgenerictypes)
  - [`getTypeName()`](#gettypename)
  - [`jsonSerialize()`](#jsonserialize)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Models`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Models/ConditionParameterInterface.php)


<p><br /></p>

## Implements

- [`ModelInterface`](API-Models-ModelInterface)
- `JsonSerializable`


<p><br /></p>

## Related Classes

- [ConditionParameter](API-Models-ConditionParameter) (implementation)


<p><br /></p>

## Methods

### getGenericTypes

```php
public function getGenericTypes(): ?OpenFGA\Models\Collections\ConditionGenericTypesInterface

```

Get the generic type parameters for complex types like maps and lists. This provides the nested type information for complex parameter types. A list parameter&#039;s generic type is the type of its elements, and a map parameter&#039;s is the type of its values (map keys are always strings). The server sends an empty collection for a type with no generic types.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/ConditionParameterInterface.php#L34)


<br />

#### Returns

[`ConditionGenericTypesInterface`](API-Models-Collections-ConditionGenericTypesInterface) &#124; `null`


<br />

### getTypeName

```php
public function getTypeName(): TypeName

```

Get the primary type name of the parameter. This returns the fundamental type of the condition parameter, such as string, int, bool, list, map, etc. This type information is used during condition evaluation to ensure type safety.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/ConditionParameterInterface.php#L45)


<br />

#### Returns

[`TypeName`](API-Models-Enums-TypeName) — The type name enum value for this parameter


<br />

### jsonSerialize

```php
public function jsonSerialize(): array

```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/ConditionParameterInterface.php#L51)


<br />

#### Returns

`array`
