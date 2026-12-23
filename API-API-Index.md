

<p><br /></p>

## Complete API Reference

This documentation provides a complete reference for all classes, interfaces, and enumerations in the OpenFGA PHP SDK.


<br />

### Quick Navigation

* **[Getting Started](https://github.com/evansims/openfga-php/blob/v1.9.0/README.md)** - Installation and basic usage
* **[Core Concepts](Home)** - Understanding OpenFGA and the SDK
* **[Examples](https://github.com/evansims/openfga-php/blob/v1.9.0/examples/README.md)** - Code examples and tutorials


<p><br /></p>

## API Components by Category

### Core Client

* [`Client`](API-Client) - Main client implementation for all OpenFGA operations
* [`ClientInterface`](API-ClientInterface) - Interface definition for the client


<br />

### Authentication & Security

* **[Authentication](API-Authentication-README)** - OAuth 2.0 and API key authentication
  * [`ClientCredentialAuthentication`](API-Authentication-ClientCredentialAuthentication) - OAuth 2.0 client credentials flow
  * [`TokenAuthentication`](API-Authentication-TokenAuthentication) - Pre-shared key authentication


<br />

### Domain Models

* **[Models](API-Models-README)** - Core domain entities
  * [`Store`](API-Models-Store) - OpenFGA store representation
  * [`AuthorizationModel`](API-Models-AuthorizationModel) - Authorization model definition
  * [`TupleKey`](API-Models-TupleKey) - Relationship tuple representation
  * **[Collections](API-Models-Collections-README)** - Type-safe collections
  * **[Enums](API-Models-Enums-README)** - Enumeration types


<br />

### API Operations

* **[Requests](API-Requests-README)** - Request objects for API operations
* **[Responses](API-Responses-README)** - Response objects from API calls


<br />

### Error Handling

* **[Results](API-Results-README)** - Result pattern for functional error handling
  * [`Success`](API-Results-Success) - Successful operation result
  * [`Failure`](API-Results-Failure) - Failed operation result
* **[Exceptions](API-Exceptions-README)** - Exception hierarchy for error cases


<br />

### Infrastructure

* **[Repositories](API-Repositories-README)** - Data access for stores, models, tuples, and assertions
* **[Services](API-Services-README)** - Business logic between the client and the repositories
* **[Network](API-Network-README)** - HTTP client and retry mechanisms
  * [`RequestManager`](API-Network-RequestManager) - HTTP request management
  * [`RetryHandler`](API-Network-RetryHandler) - Retry strategy implementation
* **[Observability](API-Observability-README)** - Telemetry and monitoring
* **[Events](API-Events-README)** - Event system for cross-cutting concerns


<br />

### Advanced Features

* **[AuthZen](API-AuthZen-README)** - Authorization questions in the OpenID AuthZEN shape
* **[Context](API-Context-README)** - Ambient client, store, and model for the helper functions
* **[Transformer](API-Transformer)** - Converts a DSL model to an authorization model, and back
* **[Translation](API-Translation-README)** - Internationalization support
  * [`Language`](API-Language) - Languages the SDK's messages come in
  * [`Messages`](API-Messages) - All translatable messages in the SDK


<br />

### Validation & Schemas

* **[Schemas](API-Schemas-README)** - JSON schema validation system


<p><br /></p>

## Component Index

### All Interfaces

| Interface                                                                                               | Namespace                    | Description                                                                                                  |
| ------------------------------------------------------------------------------------------------------- | ---------------------------- | ------------------------------------------------------------------------------------------------------------ |
| [`AccessTokenInterface`](API-Authentication-AccessTokenInterface)                                      | `Authentication`             | Represents an access token for OpenFGA API authentication.                                                   |
| [`ActionInterface`](API-AuthZen-Models-ActionInterface)                                                | `AuthZen\Models`             | Represents the action of an AuthZEN request: what a subject wants to do with a resource.                     |
| [`ActionSearchRequestInterface`](API-AuthZen-Requests-ActionSearchRequestInterface)                    | `AuthZen\Requests`           | Finds the actions a subject may perform on a resource, the AuthZEN way.                                      |
| [`ActionSearchResponseInterface`](API-AuthZen-Responses-ActionSearchResponseInterface)                 | `AuthZen\Responses`          | The actions an AuthZEN action search found, a page at a time.                                                |
| [`ActionsInterface`](API-AuthZen-Models-Collections-ActionsInterface)                                  | `AuthZen\Models\Collections` | A list of the actions an AuthZEN action search returns.                                                      |
| [`AssertionInterface`](API-Models-AssertionInterface)                                                  | `Models`                     | Represents an assertion used to test authorization model correctness.                                        |
| [`AssertionRepositoryInterface`](API-Repositories-AssertionRepositoryInterface)                        | `Repositories`               | Repository interface for managing OpenFGA authorization model assertions.                                    |
| [`AssertionServiceInterface`](API-Services-AssertionServiceInterface)                                  | `Services`                   | Service interface for managing OpenFGA authorization model assertions.                                       |
| [`AssertionTupleKeyInterface`](API-Models-AssertionTupleKeyInterface)                                  | `Models`                     | Defines the contract for assertion tuple keys used in authorization model testing.                           |
| [`AssertionsInterface`](API-Models-Collections-AssertionsInterface)                                    | `Models\Collections`         | Collection interface for OpenFGA assertion models.                                                           |
| [`AuthZenInterface`](API-AuthZen-AuthZenInterface)                                                     | `AuthZen`                    | Ask OpenFGA authorization questions in the OpenID AuthZEN shape.                                             |
| [`AuthenticationInterface`](API-Authentication-AuthenticationInterface)                                | `Authentication`             | Interface for OpenFGA authentication strategies.                                                             |
| [`AuthenticationServiceInterface`](API-Services-AuthenticationServiceInterface)                        | `Services`                   | Service interface for managing authentication in OpenFGA operations.                                         |
| [`AuthorizationModelInterface`](API-Models-AuthorizationModelInterface)                                | `Models`                     | Represents an OpenFGA authorization model that defines permission structures.                                |
| [`AuthorizationModelsInterface`](API-Models-Collections-AuthorizationModelsInterface)                  | `Models\Collections`         | Collection interface for OpenFGA authorization model objects.                                                |
| [`AuthorizationServiceInterface`](API-Services-AuthorizationServiceInterface)                          | `Services`                   | Service interface for authorization operations.                                                              |
| [`BatchCheckItemInterface`](API-Models-BatchCheckItemInterface)                                        | `Models`                     | Represents a single item in a batch check request.                                                           |
| [`BatchCheckItemsInterface`](API-Models-Collections-BatchCheckItemsInterface)                          | `Models\Collections`         | Collection of batch check items for batch authorization requests.                                            |
| [`BatchCheckRequestInterface`](API-Requests-BatchCheckRequestInterface)                                | `Requests`                   | Request for performing multiple authorization checks in a single batch.                                      |
| [`BatchCheckResponseInterface`](API-Responses-BatchCheckResponseInterface)                             | `Responses`                  | Response containing the results of a batch authorization check.                                              |
| [`BatchCheckSingleResultInterface`](API-Models-BatchCheckSingleResultInterface)                        | `Models`                     | Represents the result of a single check within a batch check response.                                       |
| [`BatchTupleOperationInterface`](API-Models-BatchTupleOperationInterface)                              | `Models`                     | Interface for batch tuple operations.                                                                        |
| [`BatchTupleResultInterface`](API-Models-BatchTupleResultInterface)                                    | `Models`                     | Interface for batch tuple operation results.                                                                 |
| [`CheckErrorInterface`](API-Models-CheckErrorInterface)                                                | `Models`                     | Represents the error OpenFGA reports for one check of a batch check.                                         |
| [`CheckRequestInterface`](API-Requests-CheckRequestInterface)                                          | `Requests`                   | Interface for authorization check request specifications.                                                    |
| [`CheckResponseInterface`](API-Responses-CheckResponseInterface)                                       | `Responses`                  | Interface for permission check response objects.                                                             |
| [`CircuitBreakerInterface`](API-Network-CircuitBreakerInterface)                                       | `Network`                    | Circuit breaker interface for preventing cascade failures in distributed systems.                            |
| [`ClientInterface`](API-ClientInterface)                                                               | `OpenFGA`                    | OpenFGA Client Interface for relationship-based access control operations.                                   |
| [`ClientThrowable`](API-Exceptions-ClientThrowable)                                                    | `Exceptions`                 | Base interface for all OpenFGA SDK exceptions.                                                               |
| [`CollectionSchemaInterface`](API-Schemas-CollectionSchemaInterface)                                   | `Schemas`                    | Interface for collection schema definitions in the OpenFGA system.                                           |
| [`ComputedInterface`](API-Models-ComputedInterface)                                                    | `Models`                     | Represents a computed userset in OpenFGA authorization models.                                               |
| [`ComputedsInterface`](API-Models-Collections-ComputedsInterface)                                      | `Models\Collections`         | A list of computed usersets, each naming the relation that grants the access.                                |
| [`ConcurrentExecutorInterface`](API-Network-ConcurrentExecutorInterface)                               | `Network`                    | Interface for concurrent task execution.                                                                     |
| [`ConditionGenericTypesInterface`](API-Models-Collections-ConditionGenericTypesInterface)              | `Models\Collections`         | The generic types of a condition parameter's list or map type, in order.                                     |
| [`ConditionInterface`](API-Models-ConditionInterface)                                                  | `Models`                     | Represents a condition that enables dynamic authorization in OpenFGA.                                        |
| [`ConditionMetadataInterface`](API-Models-ConditionMetadataInterface)                                  | `Models`                     | Defines metadata information for conditions in OpenFGA authorization models.                                 |
| [`ConditionParameterInterface`](API-Models-ConditionParameterInterface)                                | `Models`                     | Defines a parameter type for use in authorization conditions.                                                |
| [`ConditionParametersInterface`](API-Models-Collections-ConditionParametersInterface)                  | `Models\Collections`         | The typed parameters of a condition, keyed by parameter name.                                                |
| [`ConditionsInterface`](API-Models-Collections-ConditionsInterface)                                    | `Models\Collections`         | Collection interface for OpenFGA condition objects.                                                          |
| [`ConfigurationRequestInterface`](API-AuthZen-Requests-ConfigurationRequestInterface)                  | `AuthZen\Requests`           | Reads a store's AuthZEN configuration: the Policy Decision Point and the endpoints it serves.                |
| [`ConfigurationResponseInterface`](API-AuthZen-Responses-ConfigurationResponseInterface)               | `AuthZen\Responses`          | A store's AuthZEN configuration: the Policy Decision Point and the endpoints it serves.                      |
| [`ContextInterface`](API-Context-ContextInterface)                                                     | `Context`                    | Manages ambient context for OpenFGA operations.                                                              |
| [`CreateAuthorizationModelRequestInterface`](API-Requests-CreateAuthorizationModelRequestInterface)    | `Requests`                   | Interface for creating new authorization models in OpenFGA.                                                  |
| [`CreateAuthorizationModelResponseInterface`](API-Responses-CreateAuthorizationModelResponseInterface) | `Responses`                  | Interface for authorization model creation response objects.                                                 |
| [`CreateStoreRequestInterface`](API-Requests-CreateStoreRequestInterface)                              | `Requests`                   | Interface for creating a new OpenFGA store.                                                                  |
| [`CreateStoreResponseInterface`](API-Responses-CreateStoreResponseInterface)                           | `Responses`                  | Interface for store creation response objects.                                                               |
| [`DefaultMessagesInterface`](API-Exceptions-DefaultMessagesInterface)                                  | `Exceptions`                 | Interface for mapping exception error enums to their default message keys.                                   |
| [`DeleteStoreRequestInterface`](API-Requests-DeleteStoreRequestInterface)                              | `Requests`                   | Interface for deleting an OpenFGA store.                                                                     |
| [`DeleteStoreResponseInterface`](API-Responses-DeleteStoreResponseInterface)                           | `Responses`                  | Interface for store deletion response objects.                                                               |
| [`DifferenceV1Interface`](API-Models-DifferenceV1Interface)                                            | `Models`                     | Defines a difference operation between two usersets in authorization models.                                 |
| [`EvaluationItemInterface`](API-AuthZen-Models-EvaluationItemInterface)                                | `AuthZen\Models`             | Represents one evaluation in an AuthZEN batch request.                                                       |
| [`EvaluationItemsInterface`](API-AuthZen-Models-Collections-EvaluationItemsInterface)                  | `AuthZen\Models\Collections` | A list of the evaluations in an AuthZEN batch request.                                                       |
| [`EvaluationRequestInterface`](API-AuthZen-Requests-EvaluationRequestInterface)                        | `AuthZen\Requests`           | Asks whether one subject may perform one action on one resource, the AuthZEN way.                            |
| [`EvaluationResponseInterface`](API-AuthZen-Responses-EvaluationResponseInterface)                     | `AuthZen\Responses`          | The answer to an AuthZEN access evaluation.                                                                  |
| [`EvaluationResultInterface`](API-AuthZen-Models-EvaluationResultInterface)                            | `AuthZen\Models`             | Represents the answer to one AuthZEN evaluation: whether the subject may perform the action on the resource. |
| [`EvaluationResultsInterface`](API-AuthZen-Models-Collections-EvaluationResultsInterface)              | `AuthZen\Models\Collections` | A list of the results of an AuthZEN batch evaluation.                                                        |
| [`EvaluationsRequestInterface`](API-AuthZen-Requests-EvaluationsRequestInterface)                      | `AuthZen\Requests`           | Asks several AuthZEN access questions in one request.                                                        |
| [`EvaluationsResponseInterface`](API-AuthZen-Responses-EvaluationsResponseInterface)                   | `AuthZen\Responses`          | The answers to a batch of AuthZEN access evaluations.                                                        |
| [`EventDispatcherInterface`](API-Events-EventDispatcherInterface)                                      | `Events`                     | Event dispatcher interface for handling domain events.                                                       |
| [`EventInterface`](API-Events-EventInterface)                                                          | `Events`                     | Base interface for all domain events.                                                                        |
| [`ExpandRequestInterface`](API-Requests-ExpandRequestInterface)                                        | `Requests`                   | Interface for expanding relationship graphs in OpenFGA.                                                      |
| [`ExpandResponseInterface`](API-Responses-ExpandResponseInterface)                                     | `Responses`                  | Interface for relationship expansion response objects.                                                       |
| [`FailureInterface`](API-Results-FailureInterface)                                                     | `Results`                    | Represents a failed result containing an error.                                                              |
| [`GetAuthorizationModelRequestInterface`](API-Requests-GetAuthorizationModelRequestInterface)          | `Requests`                   | Interface for retrieving a specific authorization model.                                                     |
| [`GetAuthorizationModelResponseInterface`](API-Responses-GetAuthorizationModelResponseInterface)       | `Responses`                  | Interface for authorization model retrieval response objects.                                                |
| [`GetStoreRequestInterface`](API-Requests-GetStoreRequestInterface)                                    | `Requests`                   | Interface for retrieving information about an OpenFGA store.                                                 |
| [`GetStoreResponseInterface`](API-Responses-GetStoreResponseInterface)                                 | `Responses`                  | Interface for store retrieval response objects.                                                              |
| [`HttpClientInterface`](API-Network-HttpClientInterface)                                               | `Network`                    | HTTP client interface for sending HTTP requests.                                                             |
| [`HttpServiceInterface`](API-Services-HttpServiceInterface)                                            | `Services`                   | Service for handling HTTP communication.                                                                     |
| [`IndexedCollectionInterface`](API-Models-Collections-IndexedCollectionInterface)                      | `Models\Collections`         | Represents a type-safe collection indexed by integers, similar to a JSON array.                              |
| [`KeyedCollectionInterface`](API-Models-Collections-KeyedCollectionInterface)                          | `Models\Collections`         | Represents a collection that is indexed by a string, like a JSON object.                                     |
| [`LeafInterface`](API-Models-LeafInterface)                                                            | `Models`                     | Represents a leaf node in OpenFGA's userset tree structure.                                                  |
| [`ListAuthorizationModelsRequestInterface`](API-Requests-ListAuthorizationModelsRequestInterface)      | `Requests`                   | Interface for listing authorization models in a store.                                                       |
| [`ListAuthorizationModelsResponseInterface`](API-Responses-ListAuthorizationModelsResponseInterface)   | `Responses`                  | Interface for authorization models listing response objects.                                                 |
| [`ListObjectsRequestInterface`](API-Requests-ListObjectsRequestInterface)                              | `Requests`                   | Interface for listing objects that a user has access to.                                                     |
| [`ListObjectsResponseInterface`](API-Responses-ListObjectsResponseInterface)                           | `Responses`                  | Interface for object listing response objects.                                                               |
| [`ListStoresRequestInterface`](API-Requests-ListStoresRequestInterface)                                | `Requests`                   | Interface for listing available OpenFGA stores.                                                              |
| [`ListStoresResponseInterface`](API-Responses-ListStoresResponseInterface)                             | `Responses`                  | Interface for stores listing response objects.                                                               |
| [`ListTupleChangesRequestInterface`](API-Requests-ListTupleChangesRequestInterface)                    | `Requests`                   | Interface for listing historical changes to relationship tuples.                                             |
| [`ListTupleChangesResponseInterface`](API-Responses-ListTupleChangesResponseInterface)                 | `Responses`                  | Interface for tuple changes listing response objects.                                                        |
| [`ListUsersRequestInterface`](API-Requests-ListUsersRequestInterface)                                  | `Requests`                   | Interface for listing users who have a specific relation to an object.                                       |
| [`ListUsersResponseInterface`](API-Responses-ListUsersResponseInterface)                               | `Responses`                  | Interface for user listing response objects.                                                                 |
| [`MetadataInterface`](API-Models-MetadataInterface)                                                    | `Models`                     | Represents metadata associated with OpenFGA authorization model components.                                  |
| [`ModelInterface`](API-Models-ModelInterface)                                                          | `Models`                     | Base interface for all OpenFGA model objects.                                                                |
| [`ModelRepositoryInterface`](API-Repositories-ModelRepositoryInterface)                                | `Repositories`               | Repository contract for authorization model operations.                                                      |
| [`ModelServiceInterface`](API-Services-ModelServiceInterface)                                          | `Services`                   | Service interface for managing OpenFGA authorization models.                                                 |
| [`NodeInterface`](API-Models-NodeInterface)                                                            | `Models`                     | Represents a node in a userset tree structure.                                                               |
| [`NodeUnionInterface`](API-Models-NodeUnionInterface)                                                  | `Models`                     | Represents a union operation between multiple nodes in a userset tree.                                       |
| [`NodesInterface`](API-Models-Collections-NodesInterface)                                              | `Models\Collections`         | A list of nodes of a relationship's userset tree.                                                            |
| [`ObjectRelationInterface`](API-Models-ObjectRelationInterface)                                        | `Models`                     | Represents an object-relation pair in OpenFGA authorization models.                                          |
| [`PageInterface`](API-AuthZen-Models-PageInterface)                                                    | `AuthZen\Models`             | Represents where an AuthZEN search page sits in the full result set.                                         |
| [`ReadAssertionsRequestInterface`](API-Requests-ReadAssertionsRequestInterface)                        | `Requests`                   | Interface for reading test assertions from an authorization model.                                           |
| [`ReadAssertionsResponseInterface`](API-Responses-ReadAssertionsResponseInterface)                     | `Responses`                  | Interface for assertions reading response objects.                                                           |
| [`ReadTuplesRequestInterface`](API-Requests-ReadTuplesRequestInterface)                                | `Requests`                   | Interface for reading relationship tuples from an OpenFGA store.                                             |
| [`ReadTuplesResponseInterface`](API-Responses-ReadTuplesResponseInterface)                             | `Responses`                  | Interface for tuple reading response objects.                                                                |
| [`RelationMetadataCollectionInterface`](API-Models-Collections-RelationMetadataCollectionInterface)    | `Models\Collections`         | Collection interface for OpenFGA relation metadata objects.                                                  |
| [`RelationMetadataInterface`](API-Models-RelationMetadataInterface)                                    | `Models`                     | Represents metadata associated with a relation in OpenFGA authorization models.                              |
| [`RelationReferenceInterface`](API-Models-RelationReferenceInterface)                                  | `Models`                     | Defines the contract for relation references with optional conditions.                                       |
| [`RelationReferencesInterface`](API-Models-Collections-RelationReferencesInterface)                    | `Models\Collections`         | A list of the types of user a relation accepts directly.                                                     |
| [`RelationshipConditionInterface`](API-Models-RelationshipConditionInterface)                          | `Models`                     | Represents the condition a relationship tuple is written with.                                               |
| [`RenewableAuthenticationInterface`](API-Authentication-RenewableAuthenticationInterface)              | `Authentication`             | Authentication strategy whose token can be replaced when the API refuses it.                                 |
| [`RenewingAuthenticationServiceInterface`](API-Services-RenewingAuthenticationServiceInterface)        | `Services`                   | Authentication service that can replace a token the API refused.                                             |
| [`RequestContextInterface`](API-Network-RequestContextInterface)                                       | `Network`                    | Represents the context for an HTTP request to the OpenFGA API.                                               |
| [`RequestInterface`](API-Requests-RequestInterface)                                                    | `Requests`                   | Base interface for all OpenFGA API request objects.                                                          |
| [`RequestManagerInterface`](API-Network-RequestManagerInterface)                                       | `Network`                    | Manages HTTP requests and responses for OpenFGA API communication.                                           |
| [`ResourceFilterInterface`](API-AuthZen-Models-ResourceFilterInterface)                                | `AuthZen\Models`             | Represents the resource side of an AuthZEN resource search: the type of resource you want back.              |
| [`ResourceInterface`](API-AuthZen-Models-ResourceInterface)                                            | `AuthZen\Models`             | Represents the resource of an AuthZEN request: the object a subject wants to act on.                         |
| [`ResourceSearchRequestInterface`](API-AuthZen-Requests-ResourceSearchRequestInterface)                | `AuthZen\Requests`           | Finds the resources a subject may perform an action on, the AuthZEN way.                                     |
| [`ResourceSearchResponseInterface`](API-AuthZen-Responses-ResourceSearchResponseInterface)             | `AuthZen\Responses`          | The resources an AuthZEN resource search found, a page at a time.                                            |
| [`ResourcesInterface`](API-AuthZen-Models-Collections-ResourcesInterface)                              | `AuthZen\Models\Collections` | A list of the resources an AuthZEN resource search returns.                                                  |
| [`ResponseInterface`](API-Responses-ResponseInterface)                                                 | `Responses`                  | Base interface for all OpenFGA API response objects.                                                         |
| [`ResultInterface`](API-Results-ResultInterface)                                                       | `Results`                    | Represents the result of an operation that can either succeed or fail.                                       |
| [`RetryHandlerInterface`](API-Network-RetryHandlerInterface)                                           | `Network`                    | Retry handler interface for advanced HTTP request retry strategies.                                          |
| [`RetryStrategyInterface`](API-Network-RetryStrategyInterface)                                         | `Network`                    | Interface for implementing retry strategies.                                                                 |
| [`SchemaBuilderInterface`](API-Schemas-SchemaBuilderInterface)                                         | `Schemas`                    | Interface for building schema definitions using the builder pattern.                                         |
| [`SchemaInterface`](API-Schemas-SchemaInterface)                                                       | `Schemas`                    | Base interface for schema definitions in the OpenFGA system.                                                 |
| [`SchemaPropertyInterface`](API-Schemas-SchemaPropertyInterface)                                       | `Schemas`                    | Interface for schema property definitions.                                                                   |
| [`SchemaRegistryInterface`](API-Schemas-SchemaRegistryInterface)                                       | `Schemas`                    | Registry for managing schema definitions in the OpenFGA system.                                              |
| [`SchemaValidatorInterface`](API-Schemas-SchemaValidatorInterface)                                     | `Schemas`                    | Interface for schema validation and object transformation in the OpenFGA system.                             |
| [`SourceInfoInterface`](API-Models-SourceInfoInterface)                                                | `Models`                     | Represents source file information for OpenFGA model elements.                                               |
| [`StoreInterface`](API-Models-StoreInterface)                                                          | `Models`                     | Represents an OpenFGA store that contains authorization models and relationship tuples.                      |
| [`StoreRepositoryInterface`](API-Repositories-StoreRepositoryInterface)                                | `Repositories`               | Repository interface for store operations.                                                                   |
| [`StoreServiceInterface`](API-Services-StoreServiceInterface)                                          | `Services`                   | Service interface for high-level store operations.                                                           |
| [`StoresInterface`](API-Models-Collections-StoresInterface)                                            | `Models\Collections`         | Collection interface for OpenFGA store objects.                                                              |
| [`StreamedListObjectsRequestInterface`](API-Requests-StreamedListObjectsRequestInterface)              | `Requests`                   | Request interface for streaming objects that a user has a specific relationship with.                        |
| [`StreamedListObjectsResponseInterface`](API-Responses-StreamedListObjectsResponseInterface)           | `Responses`                  | Response interface for streaming objects that a user has a specific relationship with.                       |
| [`SubjectFilterInterface`](API-AuthZen-Models-SubjectFilterInterface)                                  | `AuthZen\Models`             | Represents the subject side of an AuthZEN subject search: the type of subject you want back.                 |
| [`SubjectInterface`](API-AuthZen-Models-SubjectInterface)                                              | `AuthZen\Models`             | Represents the subject of an AuthZEN request: the user, service or other principal asking for access.        |
| [`SubjectSearchRequestInterface`](API-AuthZen-Requests-SubjectSearchRequestInterface)                  | `AuthZen\Requests`           | Finds the subjects that may perform an action on a resource, the AuthZEN way.                                |
| [`SubjectSearchResponseInterface`](API-AuthZen-Responses-SubjectSearchResponseInterface)               | `AuthZen\Responses`          | The subjects an AuthZEN subject search found, a page at a time.                                              |
| [`SubjectsInterface`](API-AuthZen-Models-Collections-SubjectsInterface)                                | `AuthZen\Models\Collections` | A list of the subjects an AuthZEN subject search returns.                                                    |
| [`SuccessInterface`](API-Results-SuccessInterface)                                                     | `Results`                    | Represents a successful result containing a value.                                                           |
| [`TelemetryEventListenerInterface`](API-Observability-TelemetryEventListenerInterface)                 | `Observability`              | Interface for event listeners that forward domain events to telemetry providers.                             |
| [`TelemetryInterface`](API-Observability-TelemetryInterface)                                           | `Observability`              | Interface for OpenTelemetry integration in the OpenFGA SDK.                                                  |
| [`TelemetryServiceInterface`](API-Services-TelemetryServiceInterface)                                  | `Services`                   | Service interface for managing telemetry and observability in OpenFGA operations.                            |
| [`TransformerInterface`](API-TransformerInterface)                                                     | `OpenFGA`                    | OpenFGA DSL Transformer Interface for authorization model conversions.                                       |
| [`TranslatorInterface`](API-Translation-TranslatorInterface)                                           | `Translation`                | Translation service interface for OpenFGA SDK messages.                                                      |
| [`TupleChangeInterface`](API-Models-TupleChangeInterface)                                              | `Models`                     | Represents a change event for a relationship tuple in OpenFGA.                                               |
| [`TupleChangesInterface`](API-Models-Collections-TupleChangesInterface)                                | `Models\Collections`         | A list of the changes to a store's relationship tuples.                                                      |
| [`TupleFilterServiceInterface`](API-Services-TupleFilterServiceInterface)                              | `Services`                   | Service for filtering and deduplicating tuple operations.                                                    |
| [`TupleInterface`](API-Models-TupleInterface)                                                          | `Models`                     | Represents a relationship tuple in the OpenFGA authorization system.                                         |
| [`TupleKeyInterface`](API-Models-TupleKeyInterface)                                                    | `Models`                     | Represents a tuple key that defines the components of a relationship in OpenFGA.                             |
| [`TupleKeysInterface`](API-Models-Collections-TupleKeysInterface)                                      | `Models\Collections`         | A collection of relationship tuple keys.                                                                     |
| [`TupleRepositoryInterface`](API-Repositories-TupleRepositoryInterface)                                | `Repositories`               | Repository contract for relationship tuple operations.                                                       |
| [`TupleServiceInterface`](API-Services-TupleServiceInterface)                                          | `Services`                   | Service interface for managing OpenFGA relationship tuples.                                                  |
| [`TupleToUsersetV1Interface`](API-Models-TupleToUsersetV1Interface)                                    | `Models`                     | Defines a tuple-to-userset operation in authorization models.                                                |
| [`TuplesInterface`](API-Models-Collections-TuplesInterface)                                            | `Models\Collections`         | Collection interface for OpenFGA tuple objects.                                                              |
| [`TypeDefinitionInterface`](API-Models-TypeDefinitionInterface)                                        | `Models`                     | Represents a type definition in an OpenFGA authorization model.                                              |
| [`TypeDefinitionRelationsInterface`](API-Models-Collections-TypeDefinitionRelationsInterface)          | `Models\Collections`         | A type definition's relations, keyed by relation name.                                                       |
| [`TypeDefinitionsInterface`](API-Models-Collections-TypeDefinitionsInterface)                          | `Models\Collections`         | Collection interface for OpenFGA type definition objects.                                                    |
| [`TypedWildcardInterface`](API-Models-TypedWildcardInterface)                                          | `Models`                     | Defines the contract for typed wildcard specifications.                                                      |
| [`UserInterface`](API-Models-UserInterface)                                                            | `Models`                     | Represents a user in an OpenFGA authorization model.                                                         |
| [`UserObjectInterface`](API-Models-UserObjectInterface)                                                | `Models`                     | Represents a user object in OpenFGA authorization model.                                                     |
| [`UserTypeFilterInterface`](API-Models-UserTypeFilterInterface)                                        | `Models`                     | Represents the type of user a list users request returns.                                                    |
| [`UserTypeFiltersInterface`](API-Models-Collections-UserTypeFiltersInterface)                          | `Models\Collections`         | A list of the types of user a list users request returns.                                                    |
| [`UsersInterface`](API-Models-Collections-UsersInterface)                                              | `Models\Collections`         | Represents a collection of users in authorization contexts.                                                  |
| [`UsersListInterface`](API-Models-Collections-UsersListInterface)                                      | `Models\Collections`         | A list of the users at a leaf of a relationship's userset tree.                                              |
| [`UsersListUserInterface`](API-Models-UsersListUserInterface)                                          | `Models`                     | Represents a user in a list context for authorization operations.                                            |
| [`UsersetInterface`](API-Models-UsersetInterface)                                                      | `Models`                     | Defines the contract for userset specifications in authorization models.                                     |
| [`UsersetTreeDifferenceInterface`](API-Models-UsersetTreeDifferenceInterface)                          | `Models`                     | Defines a difference operation node in authorization evaluation trees.                                       |
| [`UsersetTreeInterface`](API-Models-UsersetTreeInterface)                                              | `Models`                     | Defines a tree structure for representing complex userset operations.                                        |
| [`UsersetTreeTupleToUsersetInterface`](API-Models-UsersetTreeTupleToUsersetInterface)                  | `Models`                     | Defines a tuple-to-userset operation node in authorization evaluation trees.                                 |
| [`UsersetUnionInterface`](API-Models-Collections-UsersetUnionInterface)                                | `Models\Collections`         | Represents a specialized collection for userset union operations.                                            |
| [`UsersetUserInterface`](API-Models-UsersetUserInterface)                                              | `Models`                     | Defines the contract for userset user specifications.                                                        |
| [`UsersetsInterface`](API-Models-Collections-UsersetsInterface)                                        | `Models\Collections`         | Represents a collection of usersets used in authorization model operations.                                  |
| [`ValidationServiceInterface`](API-Schemas-ValidationServiceInterface)                                 | `Schemas`                    | Service for validating data against schemas.                                                                 |
| [`WriteAssertionsRequestInterface`](API-Requests-WriteAssertionsRequestInterface)                      | `Requests`                   | Interface for writing test assertions to an authorization model.                                             |
| [`WriteAssertionsResponseInterface`](API-Responses-WriteAssertionsResponseInterface)                   | `Responses`                  | Interface for assertions writing response objects.                                                           |
| [`WriteTuplesRequestInterface`](API-Requests-WriteTuplesRequestInterface)                              | `Requests`                   | Interface for writing relationship tuples to an OpenFGA store.                                               |
| [`WriteTuplesResponseInterface`](API-Responses-WriteTuplesResponseInterface)                           | `Responses`                  | Interface for tuple writing response objects.                                                                |


<br />

### All Classes

| Class                                                                                  | Namespace                    | Description                                                                                                |
| -------------------------------------------------------------------------------------- | ---------------------------- | ---------------------------------------------------------------------------------------------------------- |
| [`AccessToken`](API-Authentication-AccessToken)                                       | `Authentication`             | Immutable access token implementation for OpenFGA API authentication.                                      |
| [`Action`](API-AuthZen-Models-Action)                                                 | `AuthZen\Models`             | The action an AuthZEN request asks about, named after a relation in your authorization model.              |
| [`ActionSearchRequest`](API-AuthZen-Requests-ActionSearchRequest)                     | `AuthZen\Requests`           | Request for an AuthZEN action search: which actions may this subject perform on this resource?             |
| [`ActionSearchResponse`](API-AuthZen-Responses-ActionSearchResponse)                  | `AuthZen\Responses`          | The actions an AuthZEN action search found, decoded from the server's response.                            |
| [`Actions`](API-AuthZen-Models-Collections-Actions)                                   | `AuthZen\Models\Collections` | A list of the actions an AuthZEN action search returns.                                                    |
| [`Assertion`](API-Models-Assertion)                                                   | `Models`                     | Tests whether your authorization model behaves correctly for specific scenarios.                           |
| [`AssertionService`](API-Services-AssertionService)                                   | `Services`                   | Service implementation for managing OpenFGA authorization model assertions.                                |
| [`AssertionTupleKey`](API-Models-AssertionTupleKey)                                   | `Models`                     | Represents a tuple key used for testing authorization model assertions.                                    |
| [`Assertions`](API-Models-Collections-Assertions)                                     | `Models\Collections`         | Collection implementation for OpenFGA assertion models.                                                    |
| [`AuthZen`](API-AuthZen-AuthZen)                                                      | `AuthZen`                    | The client's AuthZEN calls, sent through the client's own HTTP service and schema validator.               |
| [`AuthenticationException`](API-Exceptions-AuthenticationException)                   | `Exceptions`                 | Authentication-related exception for the OpenFGA SDK.                                                      |
| [`AuthenticationService`](API-Services-AuthenticationService)                         | `Services`                   | Service implementation for managing authentication in OpenFGA operations.                                  |
| [`AuthorizationModel`](API-Models-AuthorizationModel)                                 | `Models`                     | Defines the authorization rules and relationships for your application.                                    |
| [`AuthorizationModels`](API-Models-Collections-AuthorizationModels)                   | `Models\Collections`         | Collection implementation for OpenFGA authorization model objects.                                         |
| [`AuthorizationService`](API-Services-AuthorizationService)                           | `Services`                   | Service implementation for authorization operations.                                                       |
| [`BatchCheckItem`](API-Models-BatchCheckItem)                                         | `Models`                     | Represents a single item in a batch check request.                                                         |
| [`BatchCheckItems`](API-Models-Collections-BatchCheckItems)                           | `Models\Collections`         | Collection of batch check items for batch authorization requests.                                          |
| [`BatchCheckRequest`](API-Requests-BatchCheckRequest)                                 | `Requests`                   | Request for performing multiple authorization checks in a single batch.                                    |
| [`BatchCheckResponse`](API-Responses-BatchCheckResponse)                              | `Responses`                  | Response containing the results of a batch authorization check.                                            |
| [`BatchCheckSingleResult`](API-Models-BatchCheckSingleResult)                         | `Models`                     | Represents the result of a single check within a batch check response.                                     |
| [`BatchTupleOperation`](API-Models-BatchTupleOperation)                               | `Models`                     | Represents a batch tuple operation containing both writes and deletes.                                     |
| [`BatchTupleResult`](API-Models-BatchTupleResult)                                     | `Models`                     | Represents the result of a batch tuple operation.                                                          |
| [`CheckError`](API-Models-CheckError)                                                 | `Models`                     | The error OpenFGA reports for one check of a batch check.                                                  |
| [`CheckRequest`](API-Requests-CheckRequest)                                           | `Requests`                   | Request for performing authorization checks in OpenFGA.                                                    |
| [`CheckResponse`](API-Responses-CheckResponse)                                        | `Responses`                  | Response containing the result of an authorization check.                                                  |
| [`CircuitBreaker`](API-Network-CircuitBreaker)                                        | `Network`                    | Circuit breaker implementation for preventing cascade failures in distributed systems.                     |
| [`Client`](API-Client)                                                                | `OpenFGA`                    | OpenFGA Client implementation for relationship-based access control operations.                            |
| [`ClientCredentialAuthentication`](API-Authentication-ClientCredentialAuthentication) | `Authentication`             | OAuth 2.0 Client Credentials authentication strategy for OpenFGA client.                                   |
| [`ClientException`](API-Exceptions-ClientException)                                   | `Exceptions`                 | General client exception for the OpenFGA SDK.                                                              |
| [`CollectionSchema`](API-Schemas-CollectionSchema)                                    | `Schemas`                    | Schema definition specifically for validating and transforming collection data structures.                 |
| [`Computed`](API-Models-Computed)                                                     | `Models`                     | Represents a computed userset reference in authorization evaluation trees.                                 |
| [`Computeds`](API-Models-Collections-Computeds)                                       | `Models\Collections`         | A list of computed usersets, each naming the relation that grants the access.                              |
| [`Condition`](API-Models-Condition)                                                   | `Models`                     | Represents an ABAC (Attribute-Based Access Control) condition in your authorization model.                 |
| [`ConditionGenericTypes`](API-Models-Collections-ConditionGenericTypes)               | `Models\Collections`         | The generic types of a condition parameter's list or map type, in order.                                   |
| [`ConditionMetadata`](API-Models-ConditionMetadata)                                   | `Models`                     | Contains metadata information about conditions in your authorization model.                                |
| [`ConditionParameter`](API-Models-ConditionParameter)                                 | `Models`                     | Represents a parameter type definition for ABAC conditions.                                                |
| [`ConditionParameters`](API-Models-Collections-ConditionParameters)                   | `Models\Collections`         | The typed parameters of a condition, keyed by parameter name.                                              |
| [`Conditions`](API-Models-Collections-Conditions)                                     | `Models\Collections`         | Collection implementation for OpenFGA condition objects.                                                   |
| [`ConfigurationException`](API-Exceptions-ConfigurationException)                     | `Exceptions`                 | Configuration-related exception for the OpenFGA SDK.                                                       |
| [`ConfigurationRequest`](API-AuthZen-Requests-ConfigurationRequest)                   | `AuthZen\Requests`           | Request for a store's AuthZEN configuration.                                                               |
| [`ConfigurationResponse`](API-AuthZen-Responses-ConfigurationResponse)                | `AuthZen\Responses`          | A store's AuthZEN configuration, decoded from the server's response.                                       |
| [`Context`](API-Context-Context)                                                      | `Context`                    | Ambient Context Manager.                                                                                   |
| [`CreateAuthorizationModelRequest`](API-Requests-CreateAuthorizationModelRequest)     | `Requests`                   | Request for creating a new authorization model in OpenFGA.                                                 |
| [`CreateAuthorizationModelResponse`](API-Responses-CreateAuthorizationModelResponse)  | `Responses`                  | Response confirming successful creation of a new authorization model.                                      |
| [`CreateStoreRequest`](API-Requests-CreateStoreRequest)                               | `Requests`                   | Request for creating a new OpenFGA store.                                                                  |
| [`CreateStoreResponse`](API-Responses-CreateStoreResponse)                            | `Responses`                  | Response confirming successful creation of a new store.                                                    |
| [`DefaultMessages`](API-Exceptions-DefaultMessages)                                   | `Exceptions`                 | Maps exception error enums to their default message keys.                                                  |
| [`DeleteStoreRequest`](API-Requests-DeleteStoreRequest)                               | `Requests`                   | Request for permanently deleting a store and all its data.                                                 |
| [`DeleteStoreResponse`](API-Responses-DeleteStoreResponse)                            | `Responses`                  | Response confirming successful deletion of a store.                                                        |
| [`DifferenceV1`](API-Models-DifferenceV1)                                             | `Models`                     | Represents a set difference operation between two usersets.                                                |
| [`EvaluationItem`](API-AuthZen-Models-EvaluationItem)                                 | `AuthZen\Models`             | One evaluation in an AuthZEN batch request, setting only what differs from the request's defaults.         |
| [`EvaluationItems`](API-AuthZen-Models-Collections-EvaluationItems)                   | `AuthZen\Models\Collections` | A list of the evaluations in an AuthZEN batch request.                                                     |
| [`EvaluationRequest`](API-AuthZen-Requests-EvaluationRequest)                         | `AuthZen\Requests`           | Request for an AuthZEN access evaluation: may this subject perform this action on this resource?           |
| [`EvaluationResponse`](API-AuthZen-Responses-EvaluationResponse)                      | `AuthZen\Responses`          | The answer to an AuthZEN access evaluation, decoded from the server's response.                            |
| [`EvaluationResult`](API-AuthZen-Models-EvaluationResult)                             | `AuthZen\Models`             | The answer to one AuthZEN evaluation, as the server returns it.                                            |
| [`EvaluationResults`](API-AuthZen-Models-Collections-EvaluationResults)               | `AuthZen\Models\Collections` | A list of the results of an AuthZEN batch evaluation.                                                      |
| [`EvaluationsRequest`](API-AuthZen-Requests-EvaluationsRequest)                       | `AuthZen\Requests`           | Request for a batch of AuthZEN access evaluations that share defaults.                                     |
| [`EvaluationsResponse`](API-AuthZen-Responses-EvaluationsResponse)                    | `AuthZen\Responses`          | The answers to a batch of AuthZEN access evaluations, decoded from the server's response.                  |
| [`EventAwareTelemetryService`](API-Services-EventAwareTelemetryService)               | `Services`                   | Event-aware telemetry service that emits domain events.                                                    |
| [`EventDispatcher`](API-Events-EventDispatcher)                                       | `Events`                     | Simple event dispatcher implementation.                                                                    |
| [`ExpandRequest`](API-Requests-ExpandRequest)                                         | `Requests`                   | Request for expanding a relationship to show all users who have that relationship.                         |
| [`ExpandResponse`](API-Responses-ExpandResponse)                                      | `Responses`                  | Response containing the expanded userset tree for a relationship query.                                    |
| [`ExponentialBackoffRetryStrategy`](API-Network-ExponentialBackoffRetryStrategy)      | `Network`                    | Exponential backoff retry strategy implementation.                                                         |
| [`Failure`](API-Results-Failure)                                                      | `Results`                    | Concrete implementation of a failed result containing an error.                                            |
| [`FiberConcurrentExecutor`](API-Network-FiberConcurrentExecutor)                      | `Network`                    | Fiber-based concurrent executor implementation.                                                            |
| [`GetAuthorizationModelRequest`](API-Requests-GetAuthorizationModelRequest)           | `Requests`                   | Request for retrieving a specific authorization model by its ID.                                           |
| [`GetAuthorizationModelResponse`](API-Responses-GetAuthorizationModelResponse)        | `Responses`                  | Response containing a specific authorization model from the store.                                         |
| [`GetStoreRequest`](API-Requests-GetStoreRequest)                                     | `Requests`                   | Request for retrieving store information by its ID.                                                        |
| [`GetStoreResponse`](API-Responses-GetStoreResponse)                                  | `Responses`                  | Response containing detailed information about a specific store.                                           |
| [`HttpAssertionRepository`](API-Repositories-HttpAssertionRepository)                 | `Repositories`               | HTTP implementation of assertion repository for OpenFGA API communication.                                 |
| [`HttpModelRepository`](API-Repositories-HttpModelRepository)                         | `Repositories`               | HTTP implementation of the model repository.                                                               |
| [`HttpRequestSentEvent`](API-Events-HttpRequestSentEvent)                             | `Events`                     | Event fired when an HTTP request is sent to the OpenFGA API.                                               |
| [`HttpResponseReceivedEvent`](API-Events-HttpResponseReceivedEvent)                   | `Events`                     | Event fired when an HTTP response is received from the OpenFGA API.                                        |
| [`HttpService`](API-Services-HttpService)                                             | `Services`                   | Default implementation of HttpServiceInterface.                                                            |
| [`HttpStoreRepository`](API-Repositories-HttpStoreRepository)                         | `Repositories`               | HTTP implementation of the store repository.                                                               |
| [`HttpTupleRepository`](API-Repositories-HttpTupleRepository)                         | `Repositories`               | HTTP implementation of the tuple repository.                                                               |
| [`Leaf`](API-Models-Leaf)                                                             | `Models`                     | Represents a leaf node in authorization evaluation trees containing specific users.                        |
| [`ListAuthorizationModelsRequest`](API-Requests-ListAuthorizationModelsRequest)       | `Requests`                   | Request for listing all authorization models in a store.                                                   |
| [`ListAuthorizationModelsResponse`](API-Responses-ListAuthorizationModelsResponse)    | `Responses`                  | Response containing a paginated list of authorization models.                                              |
| [`ListObjectsRequest`](API-Requests-ListObjectsRequest)                               | `Requests`                   | Request for listing objects that a user has a specific relationship with.                                  |
| [`ListObjectsResponse`](API-Responses-ListObjectsResponse)                            | `Responses`                  | Response containing a list of objects that a user has a specific relationship with.                        |
| [`ListStoresRequest`](API-Requests-ListStoresRequest)                                 | `Requests`                   | Request for listing all available stores with pagination support.                                          |
| [`ListStoresResponse`](API-Responses-ListStoresResponse)                              | `Responses`                  | Response containing a paginated list of available stores.                                                  |
| [`ListTupleChangesRequest`](API-Requests-ListTupleChangesRequest)                     | `Requests`                   | Request for listing changes to relationship tuples over time.                                              |
| [`ListTupleChangesResponse`](API-Responses-ListTupleChangesResponse)                  | `Responses`                  | Response containing a paginated list of tuple changes from the store.                                      |
| [`ListUsersRequest`](API-Requests-ListUsersRequest)                                   | `Requests`                   | Request for listing users who have a specific relationship with an object.                                 |
| [`ListUsersResponse`](API-Responses-ListUsersResponse)                                | `Responses`                  | Response containing a list of users that have a specific relationship with an object.                      |
| [`Metadata`](API-Models-Metadata)                                                     | `Models`                     | Contains metadata information about type definitions in your authorization model.                          |
| [`ModelService`](API-Services-ModelService)                                           | `Services`                   | Service implementation for managing OpenFGA authorization models.                                          |
| [`NetworkException`](API-Exceptions-NetworkException)                                 | `Exceptions`                 | Network-related exception for the OpenFGA SDK.                                                             |
| [`Node`](API-Models-Node)                                                             | `Models`                     | Represents a node in the authorization evaluation tree structure.                                          |
| [`NodeUnion`](API-Models-NodeUnion)                                                   | `Models`                     | Represents a union of multiple nodes in an authorization model tree.                                       |
| [`Nodes`](API-Models-Collections-Nodes)                                               | `Models\Collections`         | A list of nodes of a relationship's userset tree.                                                          |
| [`ObjectRelation`](API-Models-ObjectRelation)                                         | `Models`                     | Represents a reference to a specific relation on an object.                                                |
| [`OpenTelemetryProvider`](API-Observability-OpenTelemetryProvider)                    | `Observability`              | OpenTelemetry implementation for OpenFGA SDK observability.                                                |
| [`OperationCompletedEvent`](API-Events-OperationCompletedEvent)                       | `Events`                     | Event fired when a high-level operation completes.                                                         |
| [`OperationStartedEvent`](API-Events-OperationStartedEvent)                           | `Events`                     | Event fired when a high-level operation starts.                                                            |
| [`Page`](API-AuthZen-Models-Page)                                                     | `AuthZen\Models`             | The paging details an AuthZEN search returns with its results.                                             |
| [`PsrHttpClient`](API-Network-PsrHttpClient)                                          | `Network`                    | PSR-18 compliant HTTP client implementation.                                                               |
| [`ReadAssertionsRequest`](API-Requests-ReadAssertionsRequest)                         | `Requests`                   | Request for reading test assertions associated with an authorization model.                                |
| [`ReadAssertionsResponse`](API-Responses-ReadAssertionsResponse)                      | `Responses`                  | Response containing test assertions associated with an authorization model.                                |
| [`ReadTuplesRequest`](API-Requests-ReadTuplesRequest)                                 | `Requests`                   | Request for reading relationship tuples that match specified criteria.                                     |
| [`ReadTuplesResponse`](API-Responses-ReadTuplesResponse)                              | `Responses`                  | Response containing a paginated list of relationship tuples.                                               |
| [`RelationMetadata`](API-Models-RelationMetadata)                                     | `Models`                     | Contains metadata information about a relation in your authorization model.                                |
| [`RelationMetadataCollection`](API-Models-Collections-RelationMetadataCollection)     | `Models\Collections`         | Collection implementation for OpenFGA relation metadata objects.                                           |
| [`RelationReference`](API-Models-RelationReference)                                   | `Models`                     | Represents a reference to a specific relation with optional conditions.                                    |
| [`RelationReferences`](API-Models-Collections-RelationReferences)                     | `Models\Collections`         | A list of the types of user a relation accepts directly.                                                   |
| [`RelationshipCondition`](API-Models-RelationshipCondition)                           | `Models`                     | The condition a relationship tuple is written with: a condition's name and the context stored with it.     |
| [`RequestContext`](API-Network-RequestContext)                                        | `Network`                    | Implementation of request context for OpenFGA API operations.                                              |
| [`RequestManager`](API-Network-RequestManager)                                        | `Network`                    | Concrete implementation of HTTP request management for OpenFGA API communication.                          |
| [`Resource`](API-AuthZen-Models-Resource)                                             | `AuthZen\Models`             | The object an AuthZEN request asks about, such as a document, folder or repository.                        |
| [`ResourceFilter`](API-AuthZen-Models-ResourceFilter)                                 | `AuthZen\Models`             | The type of resource an AuthZEN resource search returns.                                                   |
| [`ResourceSearchRequest`](API-AuthZen-Requests-ResourceSearchRequest)                 | `AuthZen\Requests`           | Request for an AuthZEN resource search: which resources of a type may this subject perform this action on? |
| [`ResourceSearchResponse`](API-AuthZen-Responses-ResourceSearchResponse)              | `AuthZen\Responses`          | The resources an AuthZEN resource search found, decoded from the server's response.                        |
| [`Resources`](API-AuthZen-Models-Collections-Resources)                               | `AuthZen\Models\Collections` | A list of the resources an AuthZEN resource search returns.                                                |
| [`RetryHandler`](API-Network-RetryHandler)                                            | `Network`                    | Concrete implementation of the retry handler using standard sleep delays.                                  |
| [`Schema`](API-Schemas-Schema)                                                        | `Schemas`                    | JSON schema definition for validating and transforming data structures.                                    |
| [`SchemaBuilder`](API-Schemas-SchemaBuilder)                                          | `Schemas`                    | Fluent builder for creating JSON schemas for data validation and transformation.                           |
| [`SchemaProperty`](API-Schemas-SchemaProperty)                                        | `Schemas`                    | Represents a single property definition within a schema.                                                   |
| [`SchemaRegistry`](API-Schemas-SchemaRegistry)                                        | `Schemas`                    | Centralized registry for managing schema definitions across the OpenFGA system.                            |
| [`SchemaValidator`](API-Schemas-SchemaValidator)                                      | `Schemas`                    | Validates and transforms data according to registered JSON schemas.                                        |
| [`SerializationException`](API-Exceptions-SerializationException)                     | `Exceptions`                 | Serialization-related exception for the OpenFGA SDK.                                                       |
| [`SimpleConcurrentExecutor`](API-Network-SimpleConcurrentExecutor)                    | `Network`                    | Simple concurrent executor implementation.                                                                 |
| [`SourceInfo`](API-Models-SourceInfo)                                                 | `Models`                     | Represents source file information for debugging and development tools.                                    |
| [`Store`](API-Models-Store)                                                           | `Models`                     | Represents an OpenFGA authorization store that contains your permission data.                              |
| [`StoreService`](API-Services-StoreService)                                           | `Services`                   | Service implementation for high-level store operations.                                                    |
| [`Stores`](API-Models-Collections-Stores)                                             | `Models\Collections`         | Collection implementation for OpenFGA store objects.                                                       |
| [`StreamedListObjectsRequest`](API-Requests-StreamedListObjectsRequest)               | `Requests`                   | Request for streaming objects that a user has a specific relationship with.                                |
| [`StreamedListObjectsResponse`](API-Responses-StreamedListObjectsResponse)            | `Responses`                  | Response containing streaming objects that a user has a specific relationship with.                        |
| [`Subject`](API-AuthZen-Models-Subject)                                               | `AuthZen\Models`             | The user, service or other principal an AuthZEN request asks about.                                        |
| [`SubjectFilter`](API-AuthZen-Models-SubjectFilter)                                   | `AuthZen\Models`             | The type of subject an AuthZEN subject search returns.                                                     |
| [`SubjectSearchRequest`](API-AuthZen-Requests-SubjectSearchRequest)                   | `AuthZen\Requests`           | Request for an AuthZEN subject search: which subjects of a type may perform this action on this resource?  |
| [`SubjectSearchResponse`](API-AuthZen-Responses-SubjectSearchResponse)                | `AuthZen\Responses`          | The subjects an AuthZEN subject search found, decoded from the server's response.                          |
| [`Subjects`](API-AuthZen-Models-Collections-Subjects)                                 | `AuthZen\Models\Collections` | A list of the subjects an AuthZEN subject search returns.                                                  |
| [`Success`](API-Results-Success)                                                      | `Results`                    | Concrete implementation of a successful result containing a value.                                         |
| [`TelemetryEventListener`](API-Observability-TelemetryEventListener)                  | `Observability`              | Event listener that forwards domain events to the telemetry provider.                                      |
| [`TelemetryFactory`](API-Observability-TelemetryFactory)                              | `Observability`              | Factory for creating telemetry providers with OpenTelemetry integration.                                   |
| [`TelemetryService`](API-Services-TelemetryService)                                   | `Services`                   | Service implementation for managing telemetry and observability in OpenFGA operations.                     |
| [`TokenAuthentication`](API-Authentication-TokenAuthentication)                       | `Authentication`             | Token-based authentication strategy for OpenFGA client.                                                    |
| [`Transformer`](API-Transformer)                                                      | `OpenFGA`                    | OpenFGA DSL Transformer implementation for authorization model conversions.                                |
| [`Translator`](API-Translation-Translator)                                            | `Translation`                | Translation service for OpenFGA SDK messages.                                                              |
| [`Tuple`](API-Models-Tuple)                                                           | `Models`                     | Represents a stored relationship tuple in your authorization system.                                       |
| [`TupleChange`](API-Models-TupleChange)                                               | `Models`                     | Represents a change to a relationship tuple in your authorization store.                                   |
| [`TupleChanges`](API-Models-Collections-TupleChanges)                                 | `Models\Collections`         | A list of the changes to a store's relationship tuples.                                                    |
| [`TupleFilterService`](API-Services-TupleFilterService)                               | `Services`                   | Default implementation of TupleFilterServiceInterface.                                                     |
| [`TupleKey`](API-Models-TupleKey)                                                     | `Models`                     | Represents a relationship tuple key defining a connection between user, relation, and object.              |
| [`TupleKeys`](API-Models-Collections-TupleKeys)                                       | `Models\Collections`         | Collection implementation for OpenFGA tuple key objects.                                                   |
| [`TupleService`](API-Services-TupleService)                                           | `Services`                   | Service implementation for managing OpenFGA relationship tuples.                                           |
| [`TupleToUsersetV1`](API-Models-TupleToUsersetV1)                                     | `Models`                     | Represents a tuple-to-userset relationship that derives permissions from related objects.                  |
| [`Tuples`](API-Models-Collections-Tuples)                                             | `Models\Collections`         | Collection implementation for OpenFGA tuple objects.                                                       |
| [`TypeDefinition`](API-Models-TypeDefinition)                                         | `Models`                     | Represents a type definition in your authorization model.                                                  |
| [`TypeDefinitionRelations`](API-Models-Collections-TypeDefinitionRelations)           | `Models\Collections`         | A type definition's relations, keyed by relation name.                                                     |
| [`TypeDefinitions`](API-Models-Collections-TypeDefinitions)                           | `Models\Collections`         | Collection implementation for OpenFGA type definition objects.                                             |
| [`TypedWildcard`](API-Models-TypedWildcard)                                           | `Models`                     | Represents a wildcard that matches all users of a specific type.                                           |
| [`User`](API-Models-User)                                                             | `Models`                     | Represents a user or user specification in authorization contexts.                                         |
| [`UserObject`](API-Models-UserObject)                                                 | `Models`                     | Represents a specific user object with type and identifier.                                                |
| [`UserTypeFilter`](API-Models-UserTypeFilter)                                         | `Models`                     | Represents a filter for limiting users by type and optional relation.                                      |
| [`UserTypeFilters`](API-Models-Collections-UserTypeFilters)                           | `Models\Collections`         | A list of the types of user a list users request returns.                                                  |
| [`Users`](API-Models-Collections-Users)                                               | `Models\Collections`         | A list of the users a list users request found.                                                            |
| [`UsersList`](API-Models-Collections-UsersList)                                       | `Models\Collections`         | A list of the users at a leaf of a relationship's userset tree.                                            |
| [`UsersListUser`](API-Models-UsersListUser)                                           | `Models`                     | Represents a user entry in a users list response.                                                          |
| [`Userset`](API-Models-Userset)                                                       | `Models`                     | Represents a userset specification for computing groups of users.                                          |
| [`UsersetTree`](API-Models-UsersetTree)                                               | `Models`                     | Represents the evaluation tree for determining user access.                                                |
| [`UsersetTreeDifference`](API-Models-UsersetTreeDifference)                           | `Models`                     | Represents a difference operation node in authorization evaluation trees.                                  |
| [`UsersetTreeTupleToUserset`](API-Models-UsersetTreeTupleToUserset)                   | `Models`                     | Represents a tuple-to-userset operation node in authorization evaluation trees.                            |
| [`UsersetUnion`](API-Models-Collections-UsersetUnion)                                 | `Models\Collections`         | A list of usersets, where being in any one of them grants access.                                          |
| [`UsersetUser`](API-Models-UsersetUser)                                               | `Models`                     | Represents a user reference through a userset relationship.                                                |
| [`Usersets`](API-Models-Collections-Usersets)                                         | `Models\Collections`         | A list of the usersets a union or an intersection combines.                                                |
| [`ValidationService`](API-Schemas-ValidationService)                                  | `Schemas`                    | Service for validating data against schemas.                                                               |
| [`WriteAssertionsRequest`](API-Requests-WriteAssertionsRequest)                       | `Requests`                   | Request for writing test assertions to validate authorization model behavior.                              |
| [`WriteAssertionsResponse`](API-Responses-WriteAssertionsResponse)                    | `Responses`                  | Response confirming successful writing of test assertions.                                                 |
| [`WriteTuplesRequest`](API-Requests-WriteTuplesRequest)                               | `Requests`                   | Request for writing and deleting relationship tuples in OpenFGA.                                           |
| [`WriteTuplesResponse`](API-Responses-WriteTuplesResponse)                            | `Responses`                  | Response for tuple writing operations supporting both transactional and non-transactional modes.           |
| [`YamlParser`](API-Translation-YamlParser)                                            | `Translation`                | Simple YAML parser for translation files.                                                                  |


<br />

### All Enumerations

| Enum                                                                   | Namespace              | Description                                                                 |
| ---------------------------------------------------------------------- | ---------------------- | --------------------------------------------------------------------------- |
| [`AuthenticationError`](API-Exceptions-AuthenticationError)           | `Exceptions`           | Authentication error types for the OpenFGA SDK.                             |
| [`ClientError`](API-Exceptions-ClientError)                           | `Exceptions`           | General client error types for the OpenFGA SDK.                             |
| [`ConfigurationError`](API-Exceptions-ConfigurationError)             | `Exceptions`           | Configuration error types for the OpenFGA SDK.                              |
| [`Consistency`](API-Models-Enums-Consistency)                         | `Models\Enums`         | Consistency levels for OpenFGA authorization queries.                       |
| [`EvaluationsSemantic`](API-AuthZen-Models-Enums-EvaluationsSemantic) | `AuthZen\Models\Enums` | How an AuthZEN batch evaluation proceeds after each decision.               |
| [`Language`](API-Language)                                            | `OpenFGA`              | Supported languages for OpenFGA SDK internationalization.                   |
| [`Messages`](API-Messages)                                            | `OpenFGA`              | Centralized message keys for all exception messages in the OpenFGA PHP SDK. |
| [`NetworkError`](API-Exceptions-NetworkError)                         | `Exceptions`           | Network error types for the OpenFGA SDK.                                    |
| [`OnDuplicateWrites`](API-Models-Enums-OnDuplicateWrites)             | `Models\Enums`         | How a write treats a tuple that is already stored.                          |
| [`OnMissingDeletes`](API-Models-Enums-OnMissingDeletes)               | `Models\Enums`         | How a delete treats a tuple that does not exist in the store.               |
| [`RequestMethod`](API-Network-RequestMethod)                          | `Network`              | HTTP request methods supported by the OpenFGA API.                          |
| [`SchemaVersion`](API-Models-Enums-SchemaVersion)                     | `Models\Enums`         | OpenFGA authorization model schema versions.                                |
| [`SerializationError`](API-Exceptions-SerializationError)             | `Exceptions`           | Serialization error types for the OpenFGA SDK.                              |
| [`TupleOperation`](API-Models-Enums-TupleOperation)                   | `Models\Enums`         | Operations that can be performed on relationship tuples in OpenFGA.         |
| [`TypeName`](API-Models-Enums-TypeName)                               | `Models\Enums`         | Data types supported in OpenFGA condition parameters.                       |
