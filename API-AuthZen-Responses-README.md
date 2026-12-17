
[API Documentation](..-README) > AuthZen > Responses

**Total Components:** 12


<p><br /></p>

## Interfaces

| Name | Description |
|------|-------------|
| [`ActionSearchResponseInterface`](.-ActionSearchResponseInterface) | The actions an AuthZEN action search found, a page at a time. Read `getResults()` for the actions... |
| [`ConfigurationResponseInterface`](.-ConfigurationResponseInterface) | A store's AuthZEN configuration: the Policy Decision Point and the endpoints it serves. OpenFGA r... |
| [`EvaluationResponseInterface`](.-EvaluationResponseInterface) | The answer to an AuthZEN access evaluation. Read `getDecision()` to learn whether the subject may... |
| [`EvaluationsResponseInterface`](.-EvaluationsResponseInterface) | The answers to a batch of AuthZEN access evaluations. The results are in the order of the evaluat... |
| [`ResourceSearchResponseInterface`](.-ResourceSearchResponseInterface) | The resources an AuthZEN resource search found, a page at a time. Read `getResults()` for the res... |
| [`SubjectSearchResponseInterface`](.-SubjectSearchResponseInterface) | The subjects an AuthZEN subject search found, a page at a time. Read `getResults()` for the subje... |


<p><br /></p>

## Classes

| Name | Description |
|------|-------------|
| [`ActionSearchResponse`](.-ActionSearchResponse) | The actions an AuthZEN action search found, decoded from the server's response. A response withou... |
| [`ConfigurationResponse`](.-ConfigurationResponse) | A store's AuthZEN configuration, decoded from the server's response. |
| [`EvaluationResponse`](.-EvaluationResponse) | The answer to an AuthZEN access evaluation, decoded from the server's response. |
| [`EvaluationsResponse`](.-EvaluationsResponse) | The answers to a batch of AuthZEN access evaluations, decoded from the server's response. A respo... |
| [`ResourceSearchResponse`](.-ResourceSearchResponse) | The resources an AuthZEN resource search found, decoded from the server's response. A response wi... |
| [`SubjectSearchResponse`](.-SubjectSearchResponse) | The subjects an AuthZEN subject search found, decoded from the server's response. A response with... |

