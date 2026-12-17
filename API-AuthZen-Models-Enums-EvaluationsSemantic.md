
How an AuthZEN batch evaluation proceeds after each decision. By default every evaluation in a batch runs. Choose a short-circuit semantic when you only need to know whether any evaluation is denied, or whether any is permitted: the server stops at the first such decision.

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

`OpenFGA\AuthZen\Models\Enums`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Models/Enums-EvaluationsSemantic.php)


<p><br /></p>

## Implements

- `UnitEnum`
- `BackedEnum`


<p><br /></p>

## Constants

| Name                     | Value                    | Description                                                   |
| ------------------------ | ------------------------ | ------------------------------------------------------------- |
| `DENY_ON_FIRST_DENY`     | `deny_on_first_deny`     | Stop at the first evaluation that is denied.                  |
| `EXECUTE_ALL`            | `execute_all`            | Run every evaluation in the batch, the server&#039;s default. |
| `PERMIT_ON_FIRST_PERMIT` | `permit_on_first_permit` | Stop at the first evaluation that is permitted.               |


<p><br /></p>

## Cases

| Name                     | Value                    | Description                                                   |
| ------------------------ | ------------------------ | ------------------------------------------------------------- |
| `DENY_ON_FIRST_DENY`     | `deny_on_first_deny`     | Stop at the first evaluation that is denied.                  |
| `EXECUTE_ALL`            | `execute_all`            | Run every evaluation in the batch, the server&#039;s default. |
| `PERMIT_ON_FIRST_PERMIT` | `permit_on_first_permit` | Stop at the first evaluation that is permitted.               |
