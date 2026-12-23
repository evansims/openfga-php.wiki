
Request for creating a new authorization model in OpenFGA.

Authorization models define the permission structure for your application, including object types, relationships, and how permissions are computed. Models are immutable once created and identified by a unique ID.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)
  - [Constructor](#constructor)
  - [`getConditions()`](#getconditions)
  - [`getRequest()`](#getrequest)
  - [`getSchemaVersion()`](#getschemaversion)
  - [`getStore()`](#getstore)
  - [`getTypeDefinitions()`](#gettypedefinitions)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Requests`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Requests/CreateAuthorizationModelRequest.php)


<p><br /></p>

## Implements

- [`CreateAuthorizationModelRequestInterface`](API-Requests-CreateAuthorizationModelRequestInterface)
- [`RequestInterface`](API-Requests-RequestInterface)


<p><br /></p>

## Related Classes

- [CreateAuthorizationModelResponse](API-Responses-CreateAuthorizationModelResponse) (response)
- [CreateAuthorizationModelRequestInterface](API-Requests-CreateAuthorizationModelRequestInterface) (interface)


<p><br /></p>

## Methods

### Constructor

```php
public function __construct(
    string $store,
    TypeDefinitionsInterface $typeDefinitions,
    SchemaVersion $schemaVersion = OpenFGA\Models\Enums\SchemaVersion::V1_1,
    ?OpenFGA\Models\Collections\ConditionsInterface $conditions = null,
)
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/CreateAuthorizationModelRequest.php#L43)


<br />

#### Parameters

| Name               | Type                                                                                | Description           |
| ------------------ | ----------------------------------------------------------------------------------- | --------------------- |
| `$store`           | `string`                                                                            | The store ID          |
| `$typeDefinitions` | [`TypeDefinitionsInterface`](API-Models-Collections-TypeDefinitionsInterface)     | Type definitions      |
| `$schemaVersion`   | [`SchemaVersion`](API-Models-Enums-SchemaVersion)                                 | Schema version        |
| `$conditions`      | [`ConditionsInterface`](API-Models-Collections-ConditionsInterface) &#124; `null` | Conditions (optional) |


<br />

#### Throws

- [`ClientThrowable`](API-Exceptions-ClientThrowable) — If the store ID is empty, "." or ".."
- `InvalidArgumentException` — If message translation parameters are invalid
- `ReflectionException` — If exception location capture fails


<br />

### getConditions

```php
public function getConditions(): ?OpenFGA\Models\Collections\ConditionsInterface
```

Get the conditional rules for the authorization model.

Returns a collection of conditions that define dynamic authorization logic based on runtime context. Conditions allow for sophisticated access control scenarios such as time-based access, location restrictions, resource attributes, or custom business logic.

Conditions are referenced by name within type definitions and evaluated at permission check time using contextual data provided in authorization requests. They enable attribute-based access control (ABAC) patterns within the relationship-based authorization framework.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/CreateAuthorizationModelRequest.php#L60)


<br />

#### Returns

[`ConditionsInterface`](API-Models-Collections-ConditionsInterface) &#124; `null` — Collection of conditional rules for dynamic authorization, or null if no conditions are defined


<br />

### getRequest

```php
public function getRequest(Psr\Http\Message\StreamFactoryInterface $streamFactory): OpenFGA\Network\RequestContext
```

Build a request context for HTTP execution.

Transforms the request object into a standardized HTTP request context that can be executed by the OpenFGA HTTP client. This method handles all aspects of request preparation including parameter serialization, URL construction, header configuration, and body stream creation.

The method validates that all required parameters are present and properly formatted, serializes complex objects to JSON, constructs the appropriate API endpoint URL, and creates the necessary HTTP message body streams.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/CreateAuthorizationModelRequest.php#L71)


<br />

#### Parameters

| Name             | Type                                      | Description                                                                 |
| ---------------- | ----------------------------------------- | --------------------------------------------------------------------------- |
| `$streamFactory` | `Psr\Http\Message\StreamFactoryInterface` | PSR-7 stream factory for creating request body streams from serialized data |


<br />

#### Returns

[`RequestContext`](API-Network-RequestContext) — The prepared request context containing HTTP method, URL, headers, and body ready for execution


<br />

#### Throws

- `JsonException` — If request serialization fails
- `InvalidArgumentException` — If request parameters are invalid
- [`ClientThrowable`](API-Exceptions-ClientThrowable) — If request validation fails or required parameters are missing


<br />

### getSchemaVersion

```php
public function getSchemaVersion(): OpenFGA\Models\Enums\SchemaVersion
```

Get the schema version for the authorization model.

Specifies which version of the OpenFGA modeling language should be used to interpret the authorization model definition. Different schema versions support different features and syntax, allowing OpenFGA to evolve while maintaining backward compatibility.

The schema version determines:

- Available relationship operators and syntax
- Supported conditional expression features
- Type definition validation rules
- API compatibility and behavior

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/CreateAuthorizationModelRequest.php#L100)


<br />

#### Returns

[`SchemaVersion`](API-Models-Enums-SchemaVersion) — The modeling language schema version for this authorization model


<br />

### getStore

```php
public function getStore(): string
```

Get the store ID where the authorization model will be created.

Identifies the OpenFGA store that will contain the new authorization model. Each store can have multiple model versions, allowing you to evolve your authorization schema over time while maintaining access to previous versions for consistency and rollback scenarios.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/CreateAuthorizationModelRequest.php#L109)


<br />

#### Returns

`string` — The store ID where the authorization model will be created


<br />

### getTypeDefinitions

```php
public function getTypeDefinitions(): OpenFGA\Models\Collections\TypeDefinitionsInterface
```

Get the type definitions for the authorization model.

Returns a collection of type definitions that specify the object types and their allowed relationships within the authorization model. Type definitions form the core schema that defines what objects exist in your system and how they can be related to users and other objects.

Each type definition includes:

- Object type name (for example "document," "folder," "organization")
- Allowed relationships (for example "owner," "editor," "viewer")
- Relationship inheritance and computation rules
- References to conditional logic for dynamic authorization

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/CreateAuthorizationModelRequest.php#L118)


<br />

#### Returns

[`TypeDefinitionsInterface`](API-Models-Collections-TypeDefinitionsInterface) — Collection of object type definitions that define the authorization schema
