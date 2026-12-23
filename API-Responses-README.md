
[API Documentation](API-README) > Responses

Response objects containing API results and metadata.

**Total Components:** 37


<p><br /></p>

## Interfaces

| Name | Description |
|------|-------------|
| [`BatchCheckResponseInterface`](API-Responses-BatchCheckResponseInterface) | Response containing the results of a batch authorization check. |
| [`CheckResponseInterface`](API-Responses-CheckResponseInterface) | Interface for permission check response objects. |
| [`CreateAuthorizationModelResponseInterface`](API-Responses-CreateAuthorizationModelResponseInterface) | Interface for authorization model creation response objects. |
| [`CreateStoreResponseInterface`](API-Responses-CreateStoreResponseInterface) | Interface for store creation response objects. |
| [`DeleteStoreResponseInterface`](API-Responses-DeleteStoreResponseInterface) | Interface for store deletion response objects. |
| [`ExpandResponseInterface`](API-Responses-ExpandResponseInterface) | Interface for relationship expansion response objects. |
| [`GetAuthorizationModelResponseInterface`](API-Responses-GetAuthorizationModelResponseInterface) | Interface for authorization model retrieval response objects. |
| [`GetStoreResponseInterface`](API-Responses-GetStoreResponseInterface) | Interface for store retrieval response objects. |
| [`ListAuthorizationModelsResponseInterface`](API-Responses-ListAuthorizationModelsResponseInterface) | Interface for authorization models listing response objects. |
| [`ListObjectsResponseInterface`](API-Responses-ListObjectsResponseInterface) | Interface for object listing response objects. |
| [`ListStoresResponseInterface`](API-Responses-ListStoresResponseInterface) | Interface for stores listing response objects. |
| [`ListTupleChangesResponseInterface`](API-Responses-ListTupleChangesResponseInterface) | Interface for tuple changes listing response objects. |
| [`ListUsersResponseInterface`](API-Responses-ListUsersResponseInterface) | Interface for user listing response objects. |
| [`ReadAssertionsResponseInterface`](API-Responses-ReadAssertionsResponseInterface) | Interface for assertions reading response objects. |
| [`ReadTuplesResponseInterface`](API-Responses-ReadTuplesResponseInterface) | Interface for tuple reading response objects. |
| [`ResponseInterface`](API-Responses-ResponseInterface) | Base interface for all OpenFGA API response objects. |
| [`StreamedListObjectsResponseInterface`](API-Responses-StreamedListObjectsResponseInterface) | Response interface for streaming objects that a user has a specific relationship with. |
| [`WriteAssertionsResponseInterface`](API-Responses-WriteAssertionsResponseInterface) | Interface for assertions writing response objects. |
| [`WriteTuplesResponseInterface`](API-Responses-WriteTuplesResponseInterface) | Interface for tuple writing response objects. |


<p><br /></p>

## Classes

| Name | Description |
|------|-------------|
| [`BatchCheckResponse`](API-Responses-BatchCheckResponse) | Response containing the results of a batch authorization check. |
| [`CheckResponse`](API-Responses-CheckResponse) | Response containing the result of an authorization check. |
| [`CreateAuthorizationModelResponse`](API-Responses-CreateAuthorizationModelResponse) | Response confirming successful creation of a new authorization model. |
| [`CreateStoreResponse`](API-Responses-CreateStoreResponse) | Response confirming successful creation of a new store. |
| [`DeleteStoreResponse`](API-Responses-DeleteStoreResponse) | Response confirming successful deletion of a store. |
| [`ExpandResponse`](API-Responses-ExpandResponse) | Response containing the expanded userset tree for a relationship query. |
| [`GetAuthorizationModelResponse`](API-Responses-GetAuthorizationModelResponse) | Response containing a specific authorization model from the store. |
| [`GetStoreResponse`](API-Responses-GetStoreResponse) | Response containing detailed information about a specific store. |
| [`ListAuthorizationModelsResponse`](API-Responses-ListAuthorizationModelsResponse) | Response containing a paginated list of authorization models. |
| [`ListObjectsResponse`](API-Responses-ListObjectsResponse) | Response containing a list of objects that a user has a specific relationship with. |
| [`ListStoresResponse`](API-Responses-ListStoresResponse) | Response containing a paginated list of available stores. |
| [`ListTupleChangesResponse`](API-Responses-ListTupleChangesResponse) | Response containing a paginated list of tuple changes from the store. |
| [`ListUsersResponse`](API-Responses-ListUsersResponse) | Response containing a list of users that have a specific relationship with an object. |
| [`ReadAssertionsResponse`](API-Responses-ReadAssertionsResponse) | Response containing test assertions associated with an authorization model. |
| [`ReadTuplesResponse`](API-Responses-ReadTuplesResponse) | Response containing a paginated list of relationship tuples. |
| [`StreamedListObjectsResponse`](API-Responses-StreamedListObjectsResponse) | Response containing streaming objects that a user has a specific relationship with. |
| [`WriteAssertionsResponse`](API-Responses-WriteAssertionsResponse) | Response confirming successful writing of test assertions. |
| [`WriteTuplesResponse`](API-Responses-WriteTuplesResponse) | Response for tuple writing operations supporting both transactional and non-transactional modes. |

---

[← Back to API Documentation](API-README)
