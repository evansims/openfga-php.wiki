
[API Documentation](API-README) > AuthZen > Responses

**Total Components:** 12


<p><br /></p>

## Interfaces

| Name | Description |
|------|-------------|
| [`ActionSearchResponseInterface`](API-AuthZen-Responses-ActionSearchResponseInterface) | The actions an AuthZEN action search found, a page at a time. Read `getResults()` for the actions... |
| [`ConfigurationResponseInterface`](API-AuthZen-Responses-ConfigurationResponseInterface) | A store's AuthZEN configuration: the Policy Decision Point and the endpoints it serves. OpenFGA r... |
| [`EvaluationResponseInterface`](API-AuthZen-Responses-EvaluationResponseInterface) | The answer to an AuthZEN access evaluation. Read `getDecision()` to learn whether the subject may... |
| [`EvaluationsResponseInterface`](API-AuthZen-Responses-EvaluationsResponseInterface) | The answers to a batch of AuthZEN access evaluations. The results are in the order of the evaluat... |
| [`ResourceSearchResponseInterface`](API-AuthZen-Responses-ResourceSearchResponseInterface) | The resources an AuthZEN resource search found, a page at a time. Read `getResults()` for the res... |
| [`SubjectSearchResponseInterface`](API-AuthZen-Responses-SubjectSearchResponseInterface) | The subjects an AuthZEN subject search found, a page at a time. Read `getResults()` for the subje... |


<p><br /></p>

## Classes

| Name | Description |
|------|-------------|
| [`ActionSearchResponse`](API-AuthZen-Responses-ActionSearchResponse) | The actions an AuthZEN action search found, decoded from the server's response. A response withou... |
| [`ConfigurationResponse`](API-AuthZen-Responses-ConfigurationResponse) | A store's AuthZEN configuration, decoded from the server's response. |
| [`EvaluationResponse`](API-AuthZen-Responses-EvaluationResponse) | The answer to an AuthZEN access evaluation, decoded from the server's response. |
| [`EvaluationsResponse`](API-AuthZen-Responses-EvaluationsResponse) | The answers to a batch of AuthZEN access evaluations, decoded from the server's response. A respo... |
| [`ResourceSearchResponse`](API-AuthZen-Responses-ResourceSearchResponse) | The resources an AuthZEN resource search found, decoded from the server's response. A response wi... |
| [`SubjectSearchResponse`](API-AuthZen-Responses-SubjectSearchResponse) | The subjects an AuthZEN subject search found, decoded from the server's response. A response with... |

---

[← Back to API Documentation](API-README)
