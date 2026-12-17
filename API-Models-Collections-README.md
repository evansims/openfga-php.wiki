
[API Documentation](..-README) > Models > Collections

Type-safe collections for managing groups of domain objects.

**Total Components:** 44


<p><br /></p>

## Interfaces

| Name | Description |
|------|-------------|
| [`AssertionsInterface`](.-AssertionsInterface) | Collection interface for OpenFGA assertion models. This interface defines a collection that holds... |
| [`AuthorizationModelsInterface`](.-AuthorizationModelsInterface) | Collection interface for OpenFGA authorization model objects. This interface defines a collection... |
| [`BatchCheckItemsInterface`](.-BatchCheckItemsInterface) | Collection of batch check items for batch authorization requests. This collection maintains a lis... |
| [`ComputedsInterface`](.-ComputedsInterface) |  |
| [`ConditionGenericTypesInterface`](.-ConditionGenericTypesInterface) | The generic types of a condition parameter's list or map type, in order. Use this to give the ele... |
| [`ConditionParametersInterface`](.-ConditionParametersInterface) | The typed parameters of a condition, keyed by parameter name. A condition's expression reads its ... |
| [`ConditionsInterface`](.-ConditionsInterface) | Collection interface for OpenFGA condition objects. This interface defines a collection that hold... |
| [`IndexedCollectionInterface`](.-IndexedCollectionInterface) | Represents a type-safe collection indexed by integers, similar to a JSON array. This interface pr... |
| [`KeyedCollectionInterface`](.-KeyedCollectionInterface) | Represents a collection that is indexed by a string, like a JSON object. |
| [`NodesInterface`](.-NodesInterface) |  |
| [`RelationMetadataCollectionInterface`](.-RelationMetadataCollectionInterface) | Collection interface for OpenFGA relation metadata objects. This interface defines a keyed collec... |
| [`RelationReferencesInterface`](.-RelationReferencesInterface) |  |
| [`StoresInterface`](.-StoresInterface) | Collection interface for OpenFGA store objects. This interface defines a collection that holds st... |
| [`TupleChangesInterface`](.-TupleChangesInterface) |  |
| [`TupleKeysInterface`](.-TupleKeysInterface) | A collection of relationship tuple keys. This interface represents a type-safe collection of tupl... |
| [`TuplesInterface`](.-TuplesInterface) | Collection interface for OpenFGA tuple objects. This interface defines a collection that holds tu... |
| [`TypeDefinitionRelationsInterface`](.-TypeDefinitionRelationsInterface) |  |
| [`TypeDefinitionsInterface`](.-TypeDefinitionsInterface) | Collection interface for OpenFGA type definition objects. This interface defines a collection tha... |
| [`UserTypeFiltersInterface`](.-UserTypeFiltersInterface) |  |
| [`UsersInterface`](.-UsersInterface) | Represents a collection of users in authorization contexts. This collection manages users who hav... |
| [`UsersListInterface`](.-UsersListInterface) |  |
| [`UsersetUnionInterface`](.-UsersetUnionInterface) | Represents a specialized collection for userset union operations. This collection is specifically... |
| [`UsersetsInterface`](.-UsersetsInterface) | Represents a collection of usersets used in authorization model operations. This collection manag... |


<p><br /></p>

## Classes

| Name | Description |
|------|-------------|
| [`Assertions`](.-Assertions) | Collection implementation for OpenFGA assertion models. |
| [`AuthorizationModels`](.-AuthorizationModels) | Collection implementation for OpenFGA authorization model objects. This class provides a concrete... |
| [`BatchCheckItems`](.-BatchCheckItems) | Collection of batch check items for batch authorization requests. This collection maintains a lis... |
| [`Computeds`](.-Computeds) |  |
| [`ConditionGenericTypes`](.-ConditionGenericTypes) | The generic types of a condition parameter's list or map type, in order. A `list<string>` paramet... |
| [`ConditionParameters`](.-ConditionParameters) | The typed parameters of a condition, keyed by parameter name. A condition's CEL expression refers... |
| [`Conditions`](.-Conditions) | Collection implementation for OpenFGA condition objects. This class provides a concrete implement... |
| [`Nodes`](.-Nodes) |  |
| [`RelationMetadataCollection`](.-RelationMetadataCollection) | Collection implementation for OpenFGA relation metadata objects. This class provides a concrete i... |
| [`RelationReferences`](.-RelationReferences) |  |
| [`Stores`](.-Stores) | Collection implementation for OpenFGA store objects. This class provides a concrete implementatio... |
| [`TupleChanges`](.-TupleChanges) |  |
| [`TupleKeys`](.-TupleKeys) | Collection implementation for OpenFGA tuple key objects. This class provides a concrete implement... |
| [`Tuples`](.-Tuples) | Collection implementation for OpenFGA tuple objects. This class provides a concrete implementatio... |
| [`TypeDefinitionRelations`](.-TypeDefinitionRelations) |  |
| [`TypeDefinitions`](.-TypeDefinitions) | Collection implementation for OpenFGA type definition objects. This class provides a concrete imp... |
| [`UserTypeFilters`](.-UserTypeFilters) |  |
| [`Users`](.-Users) |  |
| [`UsersList`](.-UsersList) |  |
| [`UsersetUnion`](.-UsersetUnion) |  |
| [`Usersets`](.-Usersets) |  |

