
How a delete treats a tuple that does not exist in the store. OpenFGA rejects a delete of a tuple that is not stored, failing the whole request. When you revoke access that may already be gone, such as while offboarding a user or retrying a delete after a timeout, ignoring missing tuples lets the delete succeed.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Constants](#constants)
- [Cases](#cases)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Models\Enums`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Models/Enums-OnMissingDeletes.php)


<p><br /></p>

## Implements

- `UnitEnum`
- `BackedEnum`


<p><br /></p>

## Constants

| Name     | Value    | Description                                                                                                                                                                                       |
| -------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ERROR`  | `error`  | Fail the delete when a tuple does not exist. This is the server&#039;s default, so the SDK sends nothing for it. Use it when a missing tuple means your application lost track of what it stored. |
| `IGNORE` | `ignore` | Skip a tuple that does not exist and delete the rest. Use it to make a delete safe to repeat.                                                                                                     |


<p><br /></p>

## Cases

| Name     | Value    | Description                                                                                                                                                                                       |
| -------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ERROR`  | `error`  | Fail the delete when a tuple does not exist. This is the server&#039;s default, so the SDK sends nothing for it. Use it when a missing tuple means your application lost track of what it stored. |
| `IGNORE` | `ignore` | Skip a tuple that does not exist and delete the rest. Use it to make a delete safe to repeat.                                                                                                     |
