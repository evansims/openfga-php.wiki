
[API Documentation](API-README) > Models

Domain models representing OpenFGA entities like stores, tuples, and authorization models.

**Total Components:** 77


<p><br /></p>

## Subdirectories

| Directory | Description |
|-----------|-------------|
| [`Collections`](API-Models-Collections-README) | Type-safe collections for managing groups of domain objects. |
| [`Enums`](API-Models-Enums-README) | Enumeration types for consistent value constraints across the SDK. |


<p><br /></p>

## Interfaces

| Name | Description |
|------|-------------|
| [`AssertionInterface`](API-Models-AssertionInterface) | Represents an assertion used to test authorization model correctness. |
| [`AssertionTupleKeyInterface`](API-Models-AssertionTupleKeyInterface) | Defines the contract for assertion tuple keys used in authorization model testing. |
| [`AuthorizationModelInterface`](API-Models-AuthorizationModelInterface) | Represents an OpenFGA authorization model that defines permission structures. |
| [`BatchCheckItemInterface`](API-Models-BatchCheckItemInterface) | Represents a single item in a batch check request. |
| [`BatchCheckSingleResultInterface`](API-Models-BatchCheckSingleResultInterface) | Represents the result of a single check within a batch check response. |
| [`BatchTupleOperationInterface`](API-Models-BatchTupleOperationInterface) | Interface for batch tuple operations. |
| [`BatchTupleResultInterface`](API-Models-BatchTupleResultInterface) | Interface for batch tuple operation results. |
| [`CheckErrorInterface`](API-Models-CheckErrorInterface) | Represents the error OpenFGA reports for one check of a batch check. |
| [`ComputedInterface`](API-Models-ComputedInterface) | Represents a computed userset in OpenFGA authorization models. |
| [`ConditionInterface`](API-Models-ConditionInterface) | Represents a condition that enables dynamic authorization in OpenFGA. |
| [`ConditionMetadataInterface`](API-Models-ConditionMetadataInterface) | Defines metadata information for conditions in OpenFGA authorization models. |
| [`ConditionParameterInterface`](API-Models-ConditionParameterInterface) | Defines a parameter type for use in authorization conditions. |
| [`DifferenceV1Interface`](API-Models-DifferenceV1Interface) | Defines a difference operation between two usersets in authorization models. |
| [`LeafInterface`](API-Models-LeafInterface) | Represents a leaf node in OpenFGA's userset tree structure. |
| [`MetadataInterface`](API-Models-MetadataInterface) | Represents metadata associated with OpenFGA authorization model components. |
| [`ModelInterface`](API-Models-ModelInterface) | Base interface for all OpenFGA model objects. |
| [`NodeInterface`](API-Models-NodeInterface) | Represents a node in a userset tree structure. |
| [`NodeUnionInterface`](API-Models-NodeUnionInterface) | Represents a union operation between multiple nodes in a userset tree. |
| [`ObjectRelationInterface`](API-Models-ObjectRelationInterface) | Represents an object-relation pair in OpenFGA authorization models. |
| [`RelationMetadataInterface`](API-Models-RelationMetadataInterface) | Represents metadata associated with a relation in OpenFGA authorization models. |
| [`RelationReferenceInterface`](API-Models-RelationReferenceInterface) | Defines the contract for relation references with optional conditions. |
| [`RelationshipConditionInterface`](API-Models-RelationshipConditionInterface) | Represents the condition a relationship tuple is written with. |
| [`SourceInfoInterface`](API-Models-SourceInfoInterface) | Represents source file information for OpenFGA model elements. |
| [`StoreInterface`](API-Models-StoreInterface) | Represents an OpenFGA store that contains authorization models and relationship tuples. |
| [`TupleChangeInterface`](API-Models-TupleChangeInterface) | Represents a change event for a relationship tuple in OpenFGA. |
| [`TupleInterface`](API-Models-TupleInterface) | Represents a relationship tuple in the OpenFGA authorization system. |
| [`TupleKeyInterface`](API-Models-TupleKeyInterface) | Represents a tuple key that defines the components of a relationship in OpenFGA. |
| [`TupleToUsersetV1Interface`](API-Models-TupleToUsersetV1Interface) | Defines a tuple-to-userset operation in authorization models. |
| [`TypeDefinitionInterface`](API-Models-TypeDefinitionInterface) | Represents a type definition in an OpenFGA authorization model. |
| [`TypedWildcardInterface`](API-Models-TypedWildcardInterface) | Defines the contract for typed wildcard specifications. |
| [`UserInterface`](API-Models-UserInterface) | Represents a user in an OpenFGA authorization model. |
| [`UserObjectInterface`](API-Models-UserObjectInterface) | Represents a user object in OpenFGA authorization model. |
| [`UserTypeFilterInterface`](API-Models-UserTypeFilterInterface) | Represents the type of user a list users request returns. |
| [`UsersListUserInterface`](API-Models-UsersListUserInterface) | Represents a user in a list context for authorization operations. |
| [`UsersetInterface`](API-Models-UsersetInterface) | Defines the contract for userset specifications in authorization models. |
| [`UsersetTreeDifferenceInterface`](API-Models-UsersetTreeDifferenceInterface) | Defines a difference operation node in authorization evaluation trees. |
| [`UsersetTreeInterface`](API-Models-UsersetTreeInterface) | Defines a tree structure for representing complex userset operations. |
| [`UsersetTreeTupleToUsersetInterface`](API-Models-UsersetTreeTupleToUsersetInterface) | Defines a tuple-to-userset operation node in authorization evaluation trees. |
| [`UsersetUserInterface`](API-Models-UsersetUserInterface) | Defines the contract for userset user specifications. |


<p><br /></p>

## Classes

| Name | Description |
|------|-------------|
| [`Assertion`](API-Models-Assertion) | Tests whether your authorization model behaves correctly for specific scenarios. |
| [`AssertionTupleKey`](API-Models-AssertionTupleKey) | Represents a tuple key used for testing authorization model assertions. |
| [`AuthorizationModel`](API-Models-AuthorizationModel) | Defines the authorization rules and relationships for your application. |
| [`BatchCheckItem`](API-Models-BatchCheckItem) | Represents a single item in a batch check request. |
| [`BatchCheckSingleResult`](API-Models-BatchCheckSingleResult) | Represents the result of a single check within a batch check response. |
| [`BatchTupleOperation`](API-Models-BatchTupleOperation) | Represents a batch tuple operation containing both writes and deletes. |
| [`BatchTupleResult`](API-Models-BatchTupleResult) | Represents the result of a batch tuple operation. |
| [`CheckError`](API-Models-CheckError) | The error OpenFGA reports for one check of a batch check. |
| [`Computed`](API-Models-Computed) | Represents a computed userset reference in authorization evaluation trees. |
| [`Condition`](API-Models-Condition) | Represents an ABAC (Attribute-Based Access Control) condition in your authorization model. |
| [`ConditionMetadata`](API-Models-ConditionMetadata) | Contains metadata information about conditions in your authorization model. |
| [`ConditionParameter`](API-Models-ConditionParameter) | Represents a parameter type definition for ABAC conditions. |
| [`DifferenceV1`](API-Models-DifferenceV1) | Represents a set difference operation between two usersets. |
| [`Leaf`](API-Models-Leaf) | Represents a leaf node in authorization evaluation trees containing specific users. |
| [`Metadata`](API-Models-Metadata) | Contains metadata information about type definitions in your authorization model. |
| [`Node`](API-Models-Node) | Represents a node in the authorization evaluation tree structure. |
| [`NodeUnion`](API-Models-NodeUnion) | Represents a union of multiple nodes in an authorization model tree. |
| [`ObjectRelation`](API-Models-ObjectRelation) | Represents a reference to a specific relation on an object. |
| [`RelationMetadata`](API-Models-RelationMetadata) | Contains metadata information about a relation in your authorization model. |
| [`RelationReference`](API-Models-RelationReference) | Represents a reference to a specific relation with optional conditions. |
| [`RelationshipCondition`](API-Models-RelationshipCondition) | The condition a relationship tuple is written with: a condition's name and the context stored... |
| [`SourceInfo`](API-Models-SourceInfo) | Represents source file information for debugging and development tools. |
| [`Store`](API-Models-Store) | Represents an OpenFGA authorization store that contains your permission data. |
| [`Tuple`](API-Models-Tuple) | Represents a stored relationship tuple in your authorization system. |
| [`TupleChange`](API-Models-TupleChange) | Represents a change to a relationship tuple in your authorization store. |
| [`TupleKey`](API-Models-TupleKey) | Represents a relationship tuple key defining a connection between user, relation, and object. |
| [`TupleToUsersetV1`](API-Models-TupleToUsersetV1) | Represents a tuple-to-userset relationship that derives permissions from related objects. |
| [`TypeDefinition`](API-Models-TypeDefinition) | Represents a type definition in your authorization model. |
| [`TypedWildcard`](API-Models-TypedWildcard) | Represents a wildcard that matches all users of a specific type. |
| [`User`](API-Models-User) | Represents a user or user specification in authorization contexts. |
| [`UserObject`](API-Models-UserObject) | Represents a specific user object with type and identifier. |
| [`UserTypeFilter`](API-Models-UserTypeFilter) | Represents a filter for limiting users by type and optional relation. |
| [`UsersListUser`](API-Models-UsersListUser) | Represents a user entry in a users list response. |
| [`Userset`](API-Models-Userset) | Represents a userset specification for computing groups of users. |
| [`UsersetTree`](API-Models-UsersetTree) | Represents the evaluation tree for determining user access. |
| [`UsersetTreeDifference`](API-Models-UsersetTreeDifference) | Represents a difference operation node in authorization evaluation trees. |
| [`UsersetTreeTupleToUserset`](API-Models-UsersetTreeTupleToUserset) | Represents a tuple-to-userset operation node in authorization evaluation trees. |
| [`UsersetUser`](API-Models-UsersetUser) | Represents a user reference through a userset relationship. |

---

[← Back to API Documentation](API-README)
