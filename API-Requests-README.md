
[API Documentation](API-README) > Requests

Request objects for all OpenFGA API operations.

**Total Components:** 37


<p><br /></p>

## Interfaces

| Name | Description |
|------|-------------|
| [`BatchCheckRequestInterface`](API-Requests-BatchCheckRequestInterface) | Request for performing multiple authorization checks in a single batch. |
| [`CheckRequestInterface`](API-Requests-CheckRequestInterface) | Interface for authorization check request specifications. |
| [`CreateAuthorizationModelRequestInterface`](API-Requests-CreateAuthorizationModelRequestInterface) | Interface for creating new authorization models in OpenFGA. |
| [`CreateStoreRequestInterface`](API-Requests-CreateStoreRequestInterface) | Interface for creating a new OpenFGA store. |
| [`DeleteStoreRequestInterface`](API-Requests-DeleteStoreRequestInterface) | Interface for deleting an OpenFGA store. |
| [`ExpandRequestInterface`](API-Requests-ExpandRequestInterface) | Interface for expanding relationship graphs in OpenFGA. |
| [`GetAuthorizationModelRequestInterface`](API-Requests-GetAuthorizationModelRequestInterface) | Interface for retrieving a specific authorization model. |
| [`GetStoreRequestInterface`](API-Requests-GetStoreRequestInterface) | Interface for retrieving information about an OpenFGA store. |
| [`ListAuthorizationModelsRequestInterface`](API-Requests-ListAuthorizationModelsRequestInterface) | Interface for listing authorization models in a store. |
| [`ListObjectsRequestInterface`](API-Requests-ListObjectsRequestInterface) | Interface for listing objects that a user has access to. |
| [`ListStoresRequestInterface`](API-Requests-ListStoresRequestInterface) | Interface for listing available OpenFGA stores. |
| [`ListTupleChangesRequestInterface`](API-Requests-ListTupleChangesRequestInterface) | Interface for listing historical changes to relationship tuples. |
| [`ListUsersRequestInterface`](API-Requests-ListUsersRequestInterface) | Interface for listing users who have a specific relation to an object. |
| [`ReadAssertionsRequestInterface`](API-Requests-ReadAssertionsRequestInterface) | Interface for reading test assertions from an authorization model. |
| [`ReadTuplesRequestInterface`](API-Requests-ReadTuplesRequestInterface) | Interface for reading relationship tuples from an OpenFGA store. |
| [`RequestInterface`](API-Requests-RequestInterface) | Base interface for all OpenFGA API request objects. |
| [`StreamedListObjectsRequestInterface`](API-Requests-StreamedListObjectsRequestInterface) | Request interface for streaming objects that a user has a specific relationship with. |
| [`WriteAssertionsRequestInterface`](API-Requests-WriteAssertionsRequestInterface) | Interface for writing test assertions to an authorization model. |
| [`WriteTuplesRequestInterface`](API-Requests-WriteTuplesRequestInterface) | Interface for writing relationship tuples to an OpenFGA store. |


<p><br /></p>

## Classes

| Name | Description |
|------|-------------|
| [`BatchCheckRequest`](API-Requests-BatchCheckRequest) | Request for performing multiple authorization checks in a single batch. |
| [`CheckRequest`](API-Requests-CheckRequest) | Request for performing authorization checks in OpenFGA. |
| [`CreateAuthorizationModelRequest`](API-Requests-CreateAuthorizationModelRequest) | Request for creating a new authorization model in OpenFGA. |
| [`CreateStoreRequest`](API-Requests-CreateStoreRequest) | Request for creating a new OpenFGA store. |
| [`DeleteStoreRequest`](API-Requests-DeleteStoreRequest) | Request for permanently deleting a store and all its data. |
| [`ExpandRequest`](API-Requests-ExpandRequest) | Request for expanding a relationship to show all users who have that relationship. |
| [`GetAuthorizationModelRequest`](API-Requests-GetAuthorizationModelRequest) | Request for retrieving a specific authorization model by its ID. |
| [`GetStoreRequest`](API-Requests-GetStoreRequest) | Request for retrieving store information by its ID. |
| [`ListAuthorizationModelsRequest`](API-Requests-ListAuthorizationModelsRequest) | Request for listing all authorization models in a store. |
| [`ListObjectsRequest`](API-Requests-ListObjectsRequest) | Request for listing objects that a user has a specific relationship with. |
| [`ListStoresRequest`](API-Requests-ListStoresRequest) | Request for listing all available stores with pagination support. |
| [`ListTupleChangesRequest`](API-Requests-ListTupleChangesRequest) | Request for listing changes to relationship tuples over time. |
| [`ListUsersRequest`](API-Requests-ListUsersRequest) | Request for listing users who have a specific relationship with an object. |
| [`ReadAssertionsRequest`](API-Requests-ReadAssertionsRequest) | Request for reading test assertions associated with an authorization model. |
| [`ReadTuplesRequest`](API-Requests-ReadTuplesRequest) | Request for reading relationship tuples that match specified criteria. |
| [`StreamedListObjectsRequest`](API-Requests-StreamedListObjectsRequest) | Request for streaming objects that a user has a specific relationship with. |
| [`WriteAssertionsRequest`](API-Requests-WriteAssertionsRequest) | Request for writing test assertions to validate authorization model behavior. |
| [`WriteTuplesRequest`](API-Requests-WriteTuplesRequest) | Request for writing and deleting relationship tuples in OpenFGA. |

---

[← Back to API Documentation](API-README)
