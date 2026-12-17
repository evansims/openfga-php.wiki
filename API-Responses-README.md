
[API Documentation](API-README) > Responses

Response objects containing API results and metadata.

**Total Components:** 37


<p><br /></p>

## Interfaces

| Name | Description |
|------|-------------|
| [`BatchCheckResponseInterface`](API-Responses-BatchCheckResponseInterface) | Response containing the results of a batch authorization check. This response contains a map of c... |
| [`CheckResponseInterface`](API-Responses-CheckResponseInterface) | Interface for permission check response objects. This interface defines the contract for response... |
| [`CreateAuthorizationModelResponseInterface`](API-Responses-CreateAuthorizationModelResponseInterface) | Interface for authorization model creation response objects. This interface defines the contract ... |
| [`CreateStoreResponseInterface`](API-Responses-CreateStoreResponseInterface) | Interface for store creation response objects. This interface defines the contract for responses ... |
| [`DeleteStoreResponseInterface`](API-Responses-DeleteStoreResponseInterface) | Interface for store deletion response objects. This interface defines the contract for responses ... |
| [`ExpandResponseInterface`](API-Responses-ExpandResponseInterface) | Interface for relationship expansion response objects. This interface defines the contract for re... |
| [`GetAuthorizationModelResponseInterface`](API-Responses-GetAuthorizationModelResponseInterface) | Interface for authorization model retrieval response objects. This interface defines the contract... |
| [`GetStoreResponseInterface`](API-Responses-GetStoreResponseInterface) | Interface for store retrieval response objects. This interface defines the contract for responses... |
| [`ListAuthorizationModelsResponseInterface`](API-Responses-ListAuthorizationModelsResponseInterface) | Interface for authorization models listing response objects. This interface defines the contract ... |
| [`ListObjectsResponseInterface`](API-Responses-ListObjectsResponseInterface) | Interface for object listing response objects. This interface defines the contract for responses ... |
| [`ListStoresResponseInterface`](API-Responses-ListStoresResponseInterface) | Interface for stores listing response objects. This interface defines the contract for responses ... |
| [`ListTupleChangesResponseInterface`](API-Responses-ListTupleChangesResponseInterface) | Interface for tuple changes listing response objects. This interface defines the contract for res... |
| [`ListUsersResponseInterface`](API-Responses-ListUsersResponseInterface) | Interface for user listing response objects. This interface defines the contract for responses re... |
| [`ReadAssertionsResponseInterface`](API-Responses-ReadAssertionsResponseInterface) | Interface for assertions reading response objects. This interface defines the contract for respon... |
| [`ReadTuplesResponseInterface`](API-Responses-ReadTuplesResponseInterface) | Interface for tuple reading response objects. This interface defines the contract for responses r... |
| [`ResponseInterface`](API-Responses-ResponseInterface) | Base interface for all OpenFGA API response objects. This interface establishes the foundational ... |
| [`StreamedListObjectsResponseInterface`](API-Responses-StreamedListObjectsResponseInterface) | Response interface for streaming objects that a user has a specific relationship with. This respo... |
| [`WriteAssertionsResponseInterface`](API-Responses-WriteAssertionsResponseInterface) | Interface for assertions writing response objects. This interface defines the contract for respon... |
| [`WriteTuplesResponseInterface`](API-Responses-WriteTuplesResponseInterface) | Interface for tuple writing response objects. This interface defines the contract for responses r... |


<p><br /></p>

## Classes

| Name | Description |
|------|-------------|
| [`BatchCheckResponse`](API-Responses-BatchCheckResponse) | Response containing the results of a batch authorization check. This response contains a map of c... |
| [`CheckResponse`](API-Responses-CheckResponse) | Response containing the result of an authorization check. This response indicates whether a user ... |
| [`CreateAuthorizationModelResponse`](API-Responses-CreateAuthorizationModelResponse) | Response confirming successful creation of a new authorization model. This response provides the ... |
| [`CreateStoreResponse`](API-Responses-CreateStoreResponse) | Response confirming successful creation of a new store. This response provides the details of the... |
| [`DeleteStoreResponse`](API-Responses-DeleteStoreResponse) | Response confirming successful deletion of a store. This response is returned when a store has be... |
| [`ExpandResponse`](API-Responses-ExpandResponse) | Response containing the expanded userset tree for a relationship query. This response provides a ... |
| [`GetAuthorizationModelResponse`](API-Responses-GetAuthorizationModelResponse) | Response containing a specific authorization model from the store. This response provides the com... |
| [`GetStoreResponse`](API-Responses-GetStoreResponse) | Response containing detailed information about a specific store. This response provides comprehen... |
| [`ListAuthorizationModelsResponse`](API-Responses-ListAuthorizationModelsResponse) | Response containing a paginated list of authorization models. This response provides access to au... |
| [`ListObjectsResponse`](API-Responses-ListObjectsResponse) | Response containing a list of objects that a user has a specific relationship with. This response... |
| [`ListStoresResponse`](API-Responses-ListStoresResponse) | Response containing a paginated list of available stores. This response provides access to stores... |
| [`ListTupleChangesResponse`](API-Responses-ListTupleChangesResponse) | Response containing a paginated list of tuple changes from the store. This response provides a co... |
| [`ListUsersResponse`](API-Responses-ListUsersResponse) | Response containing a list of users that have a specific relationship with an object. This respon... |
| [`ReadAssertionsResponse`](API-Responses-ReadAssertionsResponse) | Response containing test assertions associated with an authorization model. This response provide... |
| [`ReadTuplesResponse`](API-Responses-ReadTuplesResponse) | Response containing a paginated list of relationship tuples. This response provides access to rel... |
| [`StreamedListObjectsResponse`](API-Responses-StreamedListObjectsResponse) | Response containing streaming objects that a user has a specific relationship with. This response... |
| [`WriteAssertionsResponse`](API-Responses-WriteAssertionsResponse) | Response confirming successful writing of test assertions. This response indicates that test asse... |
| [`WriteTuplesResponse`](API-Responses-WriteTuplesResponse) | Response for tuple writing operations supporting both transactional and non-transactional modes. ... |

---

[← Back to API Documentation](API-README)
