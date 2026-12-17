
Defines the contract for userset user specifications. A userset user represents a reference to users through a userset relationship, typically in the format &quot;object#relation&quot; where object is the entity and relation defines which users are included. This allows dynamic user groups based on relationships rather than static user lists. Use this when you need to reference users through relationship-based groups in your authorization model.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)

- [`getId()`](#getid)
  - [`getRelation()`](#getrelation)
  - [`getType()`](#gettype)
  - [`jsonSerialize()`](#jsonserialize)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Models`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Models/UsersetUserInterface.php)


<p><br /></p>

## Implements

- [`ModelInterface`](API-Models-ModelInterface)
- `JsonSerializable`


<p><br /></p>

## Related Classes

- [UsersetUser](API-Models-UsersetUser) (implementation)


<p><br /></p>

## Methods

### getId

```php
public function getId(): string

```

Get the object identifier in the userset reference. This represents the specific object instance that the userset refers to. For example, in &quot;group:eng#member,&quot; this would return &quot;eng.&quot;

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/UsersetUserInterface.php#L30)


<br />

#### Returns

`string` — The object identifier


<br />

### getRelation

```php
public function getRelation(): string

```

Get the relation name in the userset reference. This represents the specific relation on the referenced object that defines the userset. For example, in &quot;group:eng#member,&quot; this would return &quot;member.&quot;

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/UsersetUserInterface.php#L40)


<br />

#### Returns

`string` — The relation name


<br />

### getType

```php
public function getType(): string

```

Get the object type in the userset reference. This represents the type of object that the userset refers to. For example, in &quot;group:eng#member,&quot; this would return &quot;group.&quot;

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/UsersetUserInterface.php#L50)


<br />

#### Returns

`string` — The object type


<br />

### jsonSerialize

```php
public function jsonSerialize(): array

```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/UsersetUserInterface.php#L56)


<br />

#### Returns

`array`
