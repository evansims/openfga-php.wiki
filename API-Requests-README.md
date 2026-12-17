
[API Documentation](API-README) > Requests

Request objects for all OpenFGA API operations.

**Total Components:** 37


<p><br /></p>

## Interfaces

| Name | Description |
|------|-------------|
| [`BatchCheckRequestInterface`](API-Requests-BatchCheckRequestInterface) | Request for performing multiple authorization checks in a single batch. This request allows check... |
| [`CheckRequestInterface`](API-Requests-CheckRequestInterface) | Interface for authorization check request specifications. This interface defines the contract for... |
| [`CreateAuthorizationModelRequestInterface`](API-Requests-CreateAuthorizationModelRequestInterface) | Interface for creating new authorization models in OpenFGA. This interface defines the contract f... |
| [`CreateStoreRequestInterface`](API-Requests-CreateStoreRequestInterface) | Interface for creating a new OpenFGA store. This interface defines the contract for requests that... |
| [`DeleteStoreRequestInterface`](API-Requests-DeleteStoreRequestInterface) | Interface for deleting an OpenFGA store. This interface defines the contract for requests that pe... |
| [`ExpandRequestInterface`](API-Requests-ExpandRequestInterface) | Interface for expanding relationship graphs in OpenFGA. This interface defines the contract for r... |
| [`GetAuthorizationModelRequestInterface`](API-Requests-GetAuthorizationModelRequestInterface) | Interface for retrieving a specific authorization model. This interface defines the contract for ... |
| [`GetStoreRequestInterface`](API-Requests-GetStoreRequestInterface) | Interface for retrieving information about an OpenFGA store. This interface defines the contract ... |
| [`ListAuthorizationModelsRequestInterface`](API-Requests-ListAuthorizationModelsRequestInterface) | Interface for listing authorization models in a store. This interface defines the contract for re... |
| [`ListObjectsRequestInterface`](API-Requests-ListObjectsRequestInterface) | Interface for listing objects that a user has access to. This interface defines the contract for ... |
| [`ListStoresRequestInterface`](API-Requests-ListStoresRequestInterface) | Interface for listing available OpenFGA stores. This interface defines the contract for requests ... |
| [`ListTupleChangesRequestInterface`](API-Requests-ListTupleChangesRequestInterface) | Interface for listing historical changes to relationship tuples. This interface defines the contr... |
| [`ListUsersRequestInterface`](API-Requests-ListUsersRequestInterface) | Interface for listing users who have a specific relation to an object. This interface defines the... |
| [`ReadAssertionsRequestInterface`](API-Requests-ReadAssertionsRequestInterface) | Interface for reading test assertions from an authorization model. This interface defines the con... |
| [`ReadTuplesRequestInterface`](API-Requests-ReadTuplesRequestInterface) | Interface for reading relationship tuples from an OpenFGA store. This interface defines the contr... |
| [`RequestInterface`](API-Requests-RequestInterface) | Base interface for all OpenFGA API request objects. This interface defines the core contract that... |
| [`StreamedListObjectsRequestInterface`](API-Requests-StreamedListObjectsRequestInterface) | Request interface for streaming objects that a user has a specific relationship with. This reques... |
| [`WriteAssertionsRequestInterface`](API-Requests-WriteAssertionsRequestInterface) | Interface for writing test assertions to an authorization model. This interface defines the contr... |
| [`WriteTuplesRequestInterface`](API-Requests-WriteTuplesRequestInterface) | Interface for writing relationship tuples to an OpenFGA store. This interface defines the contrac... |


<p><br /></p>

## Classes

| Name | Description |
|------|-------------|
| [`BatchCheckRequest`](API-Requests-BatchCheckRequest) | Request for performing multiple authorization checks in a single batch. This request allows check... |
| [`CheckRequest`](API-Requests-CheckRequest) | Request for performing authorization checks in OpenFGA. This request determines whether a user ha... |
| [`CreateAuthorizationModelRequest`](API-Requests-CreateAuthorizationModelRequest) | Request for creating a new authorization model in OpenFGA. Authorization models define the permis... |
| [`CreateStoreRequest`](API-Requests-CreateStoreRequest) | Request for creating a new OpenFGA store. Stores provide data isolation for different application... |
| [`DeleteStoreRequest`](API-Requests-DeleteStoreRequest) | Request for permanently deleting a store and all its data. This request removes the entire store,... |
| [`ExpandRequest`](API-Requests-ExpandRequest) | Request for expanding a relationship to show all users who have that relationship. This request r... |
| [`GetAuthorizationModelRequest`](API-Requests-GetAuthorizationModelRequest) | Request for retrieving a specific authorization model by its ID. This request fetches the complet... |
| [`GetStoreRequest`](API-Requests-GetStoreRequest) | Request for retrieving store information by its ID. This request fetches the details of a specifi... |
| [`ListAuthorizationModelsRequest`](API-Requests-ListAuthorizationModelsRequest) | Request for listing all authorization models in a store. This request retrieves a paginated list ... |
| [`ListObjectsRequest`](API-Requests-ListObjectsRequest) | Request for listing objects that a user has a specific relationship with. This request finds all ... |
| [`ListStoresRequest`](API-Requests-ListStoresRequest) | Request for listing all available stores with pagination support. This request retrieves a pagina... |
| [`ListTupleChangesRequest`](API-Requests-ListTupleChangesRequest) | Request for listing changes to relationship tuples over time. This request retrieves a chronologi... |
| [`ListUsersRequest`](API-Requests-ListUsersRequest) | Request for listing users who have a specific relationship with an object. This request finds all... |
| [`ReadAssertionsRequest`](API-Requests-ReadAssertionsRequest) | Request for reading test assertions associated with an authorization model. This request retrieve... |
| [`ReadTuplesRequest`](API-Requests-ReadTuplesRequest) | Request for reading relationship tuples that match specified criteria. This request retrieves tup... |
| [`StreamedListObjectsRequest`](API-Requests-StreamedListObjectsRequest) | Request for streaming objects that a user has a specific relationship with. This request finds al... |
| [`WriteAssertionsRequest`](API-Requests-WriteAssertionsRequest) | Request for writing test assertions to validate authorization model behavior. This request stores... |
| [`WriteTuplesRequest`](API-Requests-WriteTuplesRequest) | Request for writing and deleting relationship tuples in OpenFGA. This request enables batch creat... |

---

[← Back to API Documentation](API-README)
