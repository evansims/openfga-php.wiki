
The actions an AuthZEN action search found, a page at a time. Read `getResults()` for the actions in this page and `getPage()` for the token of the next one. An empty next token means this is the last page. The SDK does not fetch further pages for you.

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

[View source code](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/ActionSearchResponseInterface.php)


<p><br /></p>

## Implements

- [`ResponseInterface`](API-Responses-ResponseInterface)


<p><br /></p>

## Related Classes

- [ActionSearchResponse](API-AuthZen-Responses-ActionSearchResponse) (implementation)
- [ActionSearchRequestInterface](API-AuthZen-Requests-ActionSearchRequestInterface) (request)


<p><br /></p>

## Methods

### getPage

```php
public function getPage(): PageInterface|null

```

Get the paging details of this page.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/ActionSearchResponseInterface.php#L42)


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
public function getResults(): ActionsInterface

```

Get the actions in this page. The searched subject may perform each action on the searched resource.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/ActionSearchResponseInterface.php#L53)


<br />

#### Returns

`ActionsInterface` — The actions, empty when nothing matched
