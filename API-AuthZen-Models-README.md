
[API Documentation](API-README) > AuthZen > Models

**Total Components:** 16


<p><br /></p>

## Subdirectories

| Directory | Description |
|-----------|-------------|
| [`Collections`](API-AuthZen-Models-Collections-README) |  |
| [`Enums`](API-AuthZen-Models-Enums-README) |  |


<p><br /></p>

## Interfaces

| Name | Description |
|------|-------------|
| [`ActionInterface`](API-AuthZen-Models-ActionInterface) | Represents the action of an AuthZEN request: what a subject wants to do with a resource. OpenFGA ... |
| [`EvaluationItemInterface`](API-AuthZen-Models-EvaluationItemInterface) | Represents one evaluation in an AuthZEN batch request. A batch request can set a subject, action,... |
| [`EvaluationResultInterface`](API-AuthZen-Models-EvaluationResultInterface) | Represents the answer to one AuthZEN evaluation: whether the subject may perform the action on th... |
| [`PageInterface`](API-AuthZen-Models-PageInterface) | Represents where an AuthZEN search page sits in the full result set. A search returns its results... |
| [`ResourceFilterInterface`](API-AuthZen-Models-ResourceFilterInterface) | Represents the resource side of an AuthZEN resource search: the type of resource you want back. A... |
| [`ResourceInterface`](API-AuthZen-Models-ResourceInterface) | Represents the resource of an AuthZEN request: the object a subject wants to act on. A resource i... |
| [`SubjectFilterInterface`](API-AuthZen-Models-SubjectFilterInterface) | Represents the subject side of an AuthZEN subject search: the type of subject you want back. A su... |
| [`SubjectInterface`](API-AuthZen-Models-SubjectInterface) | Represents the subject of an AuthZEN request: the user, service or other principal asking for acc... |


<p><br /></p>

## Classes

| Name | Description |
|------|-------------|
| [`Action`](API-AuthZen-Models-Action) | The action an AuthZEN request asks about, named after a relation in your authorization model. Cre... |
| [`EvaluationItem`](API-AuthZen-Models-EvaluationItem) | One evaluation in an AuthZEN batch request, setting only what differs from the request's defaults... |
| [`EvaluationResult`](API-AuthZen-Models-EvaluationResult) | The answer to one AuthZEN evaluation, as the server returns it. Read `getDecision()` to learn whe... |
| [`Page`](API-AuthZen-Models-Page) | The paging details an AuthZEN search returns with its results. An empty next token means there ar... |
| [`Resource`](API-AuthZen-Models-Resource) | The object an AuthZEN request asks about, such as a document, folder or repository. Create one wi... |
| [`ResourceFilter`](API-AuthZen-Models-ResourceFilter) | The type of resource an AuthZEN resource search returns. Use one to ask, for example, which docum... |
| [`Subject`](API-AuthZen-Models-Subject) | The user, service or other principal an AuthZEN request asks about. Create one with the type and ... |
| [`SubjectFilter`](API-AuthZen-Models-SubjectFilter) | The type of subject an AuthZEN subject search returns. Use one to ask, for example, which users m... |

---

[← Back to API Documentation](API-README)
