
The resources an AuthZEN resource search found, a page at a time. Read `getResults()` for the resources in this page and `getPage()` for the token of the next one. An empty next token means this is the last page. The SDK does not fetch further pages for you.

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

[View source code](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/ResourceSearchResponseInterface.php)


<p><br /></p>

## Implements

- [`ResponseInterface`](API-Responses-ResponseInterface)


<p><br /></p>

## Related Classes

- [ResourceSearchResponse](API-AuthZen-Responses-ResourceSearchResponse) (implementation)
- [ResourceSearchRequestInterface](API-AuthZen-Requests-ResourceSearchRequestInterface) (request)


<p><br /></p>

## Methods

### getPage

```php
public function getPage(): PageInterface|null

```

Get the paging details of this page.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/ResourceSearchResponseInterface.php#L42)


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
public function getResults(): ResourcesInterface

```

Get the resources in this page. The searched subject may perform the searched action on each resource.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/ResourceSearchResponseInterface.php#L53)


<br />

#### Returns

`ResourcesInterface` — The resources, empty when nothing matched
