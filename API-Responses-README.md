
[API Documentation](..-README) > Responses

Response objects containing API results and metadata.

**Total Components:** 37


<p><br /></p>

## Interfaces

| Name | Description |
|------|-------------|
| [`BatchCheckResponseInterface`](.-BatchCheckResponseInterface) | Response containing the results of a batch authorization check. This response contains a map of c... |
| [`CheckResponseInterface`](.-CheckResponseInterface) | Interface for permission check response objects. This interface defines the contract for response... |
| [`CreateAuthorizationModelResponseInterface`](.-CreateAuthorizationModelResponseInterface) | Interface for authorization model creation response objects. This interface defines the contract ... |
| [`CreateStoreResponseInterface`](.-CreateStoreResponseInterface) | Interface for store creation response objects. This interface defines the contract for responses ... |
| [`DeleteStoreResponseInterface`](.-DeleteStoreResponseInterface) | Interface for store deletion response objects. This interface defines the contract for responses ... |
| [`ExpandResponseInterface`](.-ExpandResponseInterface) | Interface for relationship expansion response objects. This interface defines the contract for re... |
| [`GetAuthorizationModelResponseInterface`](.-GetAuthorizationModelResponseInterface) | Interface for authorization model retrieval response objects. This interface defines the contract... |
| [`GetStoreResponseInterface`](.-GetStoreResponseInterface) | Interface for store retrieval response objects. This interface defines the contract for responses... |
| [`ListAuthorizationModelsResponseInterface`](.-ListAuthorizationModelsResponseInterface) | Interface for authorization models listing response objects. This interface defines the contract ... |
| [`ListObjectsResponseInterface`](.-ListObjectsResponseInterface) | Interface for object listing response objects. This interface defines the contract for responses ... |
| [`ListStoresResponseInterface`](.-ListStoresResponseInterface) | Interface for stores listing response objects. This interface defines the contract for responses ... |
| [`ListTupleChangesResponseInterface`](.-ListTupleChangesResponseInterface) | Interface for tuple changes listing response objects. This interface defines the contract for res... |
| [`ListUsersResponseInterface`](.-ListUsersResponseInterface) | Interface for user listing response objects. This interface defines the contract for responses re... |
| [`ReadAssertionsResponseInterface`](.-ReadAssertionsResponseInterface) | Interface for assertions reading response objects. This interface defines the contract for respon... |
| [`ReadTuplesResponseInterface`](.-ReadTuplesResponseInterface) | Interface for tuple reading response objects. This interface defines the contract for responses r... |
| [`ResponseInterface`](.-ResponseInterface) | Base interface for all OpenFGA API response objects. This interface establishes the foundational ... |
| [`StreamedListObjectsResponseInterface`](.-StreamedListObjectsResponseInterface) | Response interface for streaming objects that a user has a specific relationship with. This respo... |
| [`WriteAssertionsResponseInterface`](.-WriteAssertionsResponseInterface) | Interface for assertions writing response objects. This interface defines the contract for respon... |
| [`WriteTuplesResponseInterface`](.-WriteTuplesResponseInterface) | Interface for tuple writing response objects. This interface defines the contract for responses r... |


<p><br /></p>

## Classes

| Name | Description |
|------|-------------|
| [`BatchCheckResponse`](.-BatchCheckResponse) | Response containing the results of a batch authorization check. This response contains a map of c... |
| [`CheckResponse`](.-CheckResponse) | Response containing the result of an authorization check. This response indicates whether a user ... |
| [`CreateAuthorizationModelResponse`](.-CreateAuthorizationModelResponse) | Response confirming successful creation of a new authorization model. This response provides the ... |
| [`CreateStoreResponse`](.-CreateStoreResponse) | Response confirming successful creation of a new store. This response provides the details of the... |
| [`DeleteStoreResponse`](.-DeleteStoreResponse) | Response confirming successful deletion of a store. This response is returned when a store has be... |
| [`ExpandResponse`](.-ExpandResponse) | Response containing the expanded userset tree for a relationship query. This response provides a ... |
| [`GetAuthorizationModelResponse`](.-GetAuthorizationModelResponse) | Response containing a specific authorization model from the store. This response provides the com... |
| [`GetStoreResponse`](.-GetStoreResponse) | Response containing detailed information about a specific store. This response provides comprehen... |
| [`ListAuthorizationModelsResponse`](.-ListAuthorizationModelsResponse) | Response containing a paginated list of authorization models. This response provides access to au... |
| [`ListObjectsResponse`](.-ListObjectsResponse) | Response containing a list of objects that a user has a specific relationship with. This response... |
| [`ListStoresResponse`](.-ListStoresResponse) | Response containing a paginated list of available stores. This response provides access to stores... |
| [`ListTupleChangesResponse`](.-ListTupleChangesResponse) | Response containing a paginated list of tuple changes from the store. This response provides a co... |
| [`ListUsersResponse`](.-ListUsersResponse) | Response containing a list of users that have a specific relationship with an object. This respon... |
| [`ReadAssertionsResponse`](.-ReadAssertionsResponse) | Response containing test assertions associated with an authorization model. This response provide... |
| [`ReadTuplesResponse`](.-ReadTuplesResponse) | Response containing a paginated list of relationship tuples. This response provides access to rel... |
| [`StreamedListObjectsResponse`](.-StreamedListObjectsResponse) | Response containing streaming objects that a user has a specific relationship with. This response... |
| [`WriteAssertionsResponse`](.-WriteAssertionsResponse) | Response confirming successful writing of test assertions. This response indicates that test asse... |
| [`WriteTuplesResponse`](.-WriteTuplesResponse) | Response for tuple writing operations supporting both transactional and non-transactional modes. ... |

