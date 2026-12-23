
[API Documentation](API-README) > Models > Collections

Type-safe collections for managing groups of domain objects.

**Total Components:** 44


<p><br /></p>

## Interfaces

| Name | Description |
|------|-------------|
| [`AssertionsInterface`](API-Models-Collections-AssertionsInterface) | Collection interface for OpenFGA assertion models. |
| [`AuthorizationModelsInterface`](API-Models-Collections-AuthorizationModelsInterface) | Collection interface for OpenFGA authorization model objects. |
| [`BatchCheckItemsInterface`](API-Models-Collections-BatchCheckItemsInterface) | Collection of batch check items for batch authorization requests. |
| [`ComputedsInterface`](API-Models-Collections-ComputedsInterface) | A list of computed usersets, each naming the relation that grants the access. |
| [`ConditionGenericTypesInterface`](API-Models-Collections-ConditionGenericTypesInterface) | The generic types of a condition parameter's list or map type, in order. |
| [`ConditionParametersInterface`](API-Models-Collections-ConditionParametersInterface) | The typed parameters of a condition, keyed by parameter name. |
| [`ConditionsInterface`](API-Models-Collections-ConditionsInterface) | Collection interface for OpenFGA condition objects. |
| [`IndexedCollectionInterface`](API-Models-Collections-IndexedCollectionInterface) | Represents a type-safe collection indexed by integers, similar to a JSON array. |
| [`KeyedCollectionInterface`](API-Models-Collections-KeyedCollectionInterface) | Represents a collection that is indexed by a string, like a JSON object. |
| [`NodesInterface`](API-Models-Collections-NodesInterface) | A list of nodes of a relationship's userset tree. |
| [`RelationMetadataCollectionInterface`](API-Models-Collections-RelationMetadataCollectionInterface) | Collection interface for OpenFGA relation metadata objects. |
| [`RelationReferencesInterface`](API-Models-Collections-RelationReferencesInterface) | A list of the types of user a relation accepts directly. |
| [`StoresInterface`](API-Models-Collections-StoresInterface) | Collection interface for OpenFGA store objects. |
| [`TupleChangesInterface`](API-Models-Collections-TupleChangesInterface) | A list of the changes to a store's relationship tuples. |
| [`TupleKeysInterface`](API-Models-Collections-TupleKeysInterface) | A collection of relationship tuple keys. |
| [`TuplesInterface`](API-Models-Collections-TuplesInterface) | Collection interface for OpenFGA tuple objects. |
| [`TypeDefinitionRelationsInterface`](API-Models-Collections-TypeDefinitionRelationsInterface) | A type definition's relations, keyed by relation name. |
| [`TypeDefinitionsInterface`](API-Models-Collections-TypeDefinitionsInterface) | Collection interface for OpenFGA type definition objects. |
| [`UserTypeFiltersInterface`](API-Models-Collections-UserTypeFiltersInterface) | A list of the types of user a list users request returns. |
| [`UsersInterface`](API-Models-Collections-UsersInterface) | Represents a collection of users in authorization contexts. |
| [`UsersListInterface`](API-Models-Collections-UsersListInterface) | A list of the users at a leaf of a relationship's userset tree. |
| [`UsersetUnionInterface`](API-Models-Collections-UsersetUnionInterface) | Represents a specialized collection for userset union operations. |
| [`UsersetsInterface`](API-Models-Collections-UsersetsInterface) | Represents a collection of usersets used in authorization model operations. |


<p><br /></p>

## Classes

| Name | Description |
|------|-------------|
| [`Assertions`](API-Models-Collections-Assertions) | Collection implementation for OpenFGA assertion models. |
| [`AuthorizationModels`](API-Models-Collections-AuthorizationModels) | Collection implementation for OpenFGA authorization model objects. |
| [`BatchCheckItems`](API-Models-Collections-BatchCheckItems) | Collection of batch check items for batch authorization requests. |
| [`Computeds`](API-Models-Collections-Computeds) | A list of computed usersets, each naming the relation that grants the access. |
| [`ConditionGenericTypes`](API-Models-Collections-ConditionGenericTypes) | The generic types of a condition parameter's list or map type, in order. |
| [`ConditionParameters`](API-Models-Collections-ConditionParameters) | The typed parameters of a condition, keyed by parameter name. |
| [`Conditions`](API-Models-Collections-Conditions) | Collection implementation for OpenFGA condition objects. |
| [`Nodes`](API-Models-Collections-Nodes) | A list of nodes of a relationship's userset tree. |
| [`RelationMetadataCollection`](API-Models-Collections-RelationMetadataCollection) | Collection implementation for OpenFGA relation metadata objects. |
| [`RelationReferences`](API-Models-Collections-RelationReferences) | A list of the types of user a relation accepts directly. |
| [`Stores`](API-Models-Collections-Stores) | Collection implementation for OpenFGA store objects. |
| [`TupleChanges`](API-Models-Collections-TupleChanges) | A list of the changes to a store's relationship tuples. |
| [`TupleKeys`](API-Models-Collections-TupleKeys) | Collection implementation for OpenFGA tuple key objects. |
| [`Tuples`](API-Models-Collections-Tuples) | Collection implementation for OpenFGA tuple objects. |
| [`TypeDefinitionRelations`](API-Models-Collections-TypeDefinitionRelations) | A type definition's relations, keyed by relation name. |
| [`TypeDefinitions`](API-Models-Collections-TypeDefinitions) | Collection implementation for OpenFGA type definition objects. |
| [`UserTypeFilters`](API-Models-Collections-UserTypeFilters) | A list of the types of user a list users request returns. |
| [`Users`](API-Models-Collections-Users) | A list of the users a list users request found. |
| [`UsersList`](API-Models-Collections-UsersList) | A list of the users at a leaf of a relationship's userset tree. |
| [`UsersetUnion`](API-Models-Collections-UsersetUnion) | A list of usersets, where being in any one of them grants access. |
| [`Usersets`](API-Models-Collections-Usersets) | A list of the usersets a union or an intersection combines. |

---

[← Back to API Documentation](API-README)
