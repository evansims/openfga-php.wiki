
Represents a type definition in an OpenFGA authorization model. Type definitions are the building blocks of authorization models that define the types of objects in your system and the relationships that can exist between them. Each type definition specifies: - The type name (for example &quot;document,&quot; &quot;user,&quot; &quot;organization&quot;) - The relations that objects of this type can have (for example &quot;viewer,&quot; &quot;editor,&quot; &quot;owner&quot;) - Optional metadata for additional context and configuration Type definitions form the schema that OpenFGA uses to understand your permission model and validate authorization queries.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)

- [`getMetadata()`](#getmetadata)
  - [`getRelations()`](#getrelations)
  - [`getType()`](#gettype)
  - [`jsonSerialize()`](#jsonserialize)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Models`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Models/TypeDefinitionInterface.php)


<p><br /></p>

## Implements

- [`ModelInterface`](API-Models-ModelInterface)
- `JsonSerializable`


<p><br /></p>

## Related Classes

- [TypeDefinition](API-Models-TypeDefinition) (implementation)


<p><br /></p>

## Methods

### getMetadata

```php
public function getMetadata(): MetadataInterface|null

```

Get the metadata associated with this type definition. Metadata provides additional context, documentation, and configuration information for the type definition. This can include source file information, module details, and other development-time context.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/TypeDefinitionInterface.php#L39)


<br />

#### Returns

[`MetadataInterface`](API-Models-MetadataInterface) &#124; `null` — The metadata, or null if not specified


<br />

### getRelations

```php
public function getRelations(): TypeDefinitionRelationsInterface|null

```

Get the collection of relations defined for this type. Relations define the authorized relationships that can exist between objects of this type and other entities in the system.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/TypeDefinitionInterface.php#L49)


<br />

#### Returns

[`TypeDefinitionRelationsInterface`](API-Models-Collections-TypeDefinitionRelationsInterface) &#124; `null` — The relations collection or null if no relations are defined


<br />

### getType

```php
public function getType(): string

```

Get the name of this type. The type name uniquely identifies this type definition within the authorization model. Common examples include &quot;user,&quot; &quot;document,&quot; &quot;folder,&quot; &quot;organization,&quot; etc.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/TypeDefinitionInterface.php#L60)


<br />

#### Returns

`string` — The unique type name


<br />

### jsonSerialize

```php
public function jsonSerialize(): array<string, mixed>

```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/TypeDefinitionInterface.php#L66)


<br />

#### Returns

`array`&lt;`string`, `mixed`&gt;
