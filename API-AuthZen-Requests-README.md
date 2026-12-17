
[API Documentation](API-README) > AuthZen > Requests

**Total Components:** 12


<p><br /></p>

## Interfaces

| Name | Description |
|------|-------------|
| [`ActionSearchRequestInterface`](API-AuthZen-Requests-ActionSearchRequestInterface) | Finds the actions a subject may perform on a resource, the AuthZEN way. This is AuthZEN's Action ... |
| [`ConfigurationRequestInterface`](API-AuthZen-Requests-ConfigurationRequestInterface) | Reads a store's AuthZEN configuration: the Policy Decision Point and the endpoints it serves. Thi... |
| [`EvaluationRequestInterface`](API-AuthZen-Requests-EvaluationRequestInterface) | Asks whether one subject may perform one action on one resource, the AuthZEN way. This is AuthZEN... |
| [`EvaluationsRequestInterface`](API-AuthZen-Requests-EvaluationsRequestInterface) | Asks several AuthZEN access questions in one request. This is AuthZEN's Access Evaluations API. S... |
| [`ResourceSearchRequestInterface`](API-AuthZen-Requests-ResourceSearchRequestInterface) | Finds the resources a subject may perform an action on, the AuthZEN way. This is AuthZEN's Resour... |
| [`SubjectSearchRequestInterface`](API-AuthZen-Requests-SubjectSearchRequestInterface) | Finds the subjects that may perform an action on a resource, the AuthZEN way. This is AuthZEN's S... |


<p><br /></p>

## Classes

| Name | Description |
|------|-------------|
| [`ActionSearchRequest`](API-AuthZen-Requests-ActionSearchRequest) | Request for an AuthZEN action search: which actions may this subject perform on this resource? Th... |
| [`ConfigurationRequest`](API-AuthZen-Requests-ConfigurationRequest) | Request for a store's AuthZEN configuration. The request is sent to `GET /.well-known/authzen-con... |
| [`EvaluationRequest`](API-AuthZen-Requests-EvaluationRequest) | Request for an AuthZEN access evaluation: may this subject perform this action on this resource? ... |
| [`EvaluationsRequest`](API-AuthZen-Requests-EvaluationsRequest) | Request for a batch of AuthZEN access evaluations that share defaults. The request is sent to `PO... |
| [`ResourceSearchRequest`](API-AuthZen-Requests-ResourceSearchRequest) | Request for an AuthZEN resource search: which resources of a type may this subject perform this a... |
| [`SubjectSearchRequest`](API-AuthZen-Requests-SubjectSearchRequest) | Request for an AuthZEN subject search: which subjects of a type may perform this action on this r... |

---

[← Back to API Documentation](API-README)
