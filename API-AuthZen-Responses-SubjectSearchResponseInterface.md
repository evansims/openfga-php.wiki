
The subjects an AuthZEN subject search found, a page at a time. Read `getResults()` for the subjects in this page and `getPage()` for the token of the next one. An empty next token means this is the last page. The SDK does not fetch further pages for you.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)

- [`getPage()`](#getpage)
  - [`getResults()`](#getresults)

</details>


<p><br /></p>

## Namespace

`OpenFGA\AuthZen\Responses`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/SubjectSearchResponseInterface.php)


<p><br /></p>

## Implements

- [`ResponseInterface`](API-Responses-ResponseInterface)


<p><br /></p>

## Related Classes

- [SubjectSearchResponse](API-AuthZen-Responses-SubjectSearchResponse) (implementation)
- [SubjectSearchRequestInterface](API-AuthZen-Requests-SubjectSearchRequestInterface) (request)


<p><br /></p>

## Methods

### getPage

```php
public function getPage(): PageInterface|null

```

Get the paging details of this page.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/SubjectSearchResponseInterface.php#L42)


<br />

#### Returns

`PageInterface` &#124; `null`

```php
The page, whose next token is empty on the last page, or null when the server does
not page its results

```


<br />

### getResults

```php
public function getResults(): SubjectsInterface

```

Get the subjects in this page. Each subject may perform the searched action on the searched resource.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/SubjectSearchResponseInterface.php#L53)


<br />

#### Returns

`SubjectsInterface` — The subjects, empty when nothing matched
