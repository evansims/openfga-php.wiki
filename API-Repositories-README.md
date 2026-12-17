
[API Documentation](API-README) > Repositories

Data access interfaces and implementations for managing OpenFGA resources.

**Total Components:** 8


<p><br /></p>

## Interfaces

| Name | Description |
|------|-------------|
| [`AssertionRepositoryInterface`](API-Repositories-AssertionRepositoryInterface) | Repository interface for managing OpenFGA authorization model assertions. This interface provides... |
| [`ModelRepositoryInterface`](API-Repositories-ModelRepositoryInterface) | Repository contract for authorization model operations. This interface defines the contract for m... |
| [`StoreRepositoryInterface`](API-Repositories-StoreRepositoryInterface) | Repository interface for store operations. This interface defines the contract for store reposito... |
| [`TupleRepositoryInterface`](API-Repositories-TupleRepositoryInterface) | Repository contract for relationship tuple operations. This interface defines the contract for ma... |


<p><br /></p>

## Classes

| Name | Description |
|------|-------------|
| [`HttpAssertionRepository`](API-Repositories-HttpAssertionRepository) | HTTP implementation of assertion repository for OpenFGA API communication. This repository handle... |
| [`HttpModelRepository`](API-Repositories-HttpModelRepository) | HTTP implementation of the model repository. This repository handles authorization model operatio... |
| [`HttpStoreRepository`](API-Repositories-HttpStoreRepository) | HTTP implementation of the store repository. This repository provides a domain-focused abstractio... |
| [`HttpTupleRepository`](API-Repositories-HttpTupleRepository) | HTTP implementation of the tuple repository. This repository handles tuple operations via HTTP re... |

---

[← Back to API Documentation](API-README)
