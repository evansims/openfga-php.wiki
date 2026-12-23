
Simple YAML parser for translation files.

This lightweight YAML parser handles the specific structure used by OpenFGA translation files. It supports basic key-value pairs, nested structures, and simple comments. It does not support advanced YAML features like anchors, references, or complex data types.

The parser is optimized for the simple, flat-ish structure of translation files and provides better performance than a full YAML library for this specific use case.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Methods](#methods)
  - [`parseFile()`](#parsefile)
  - [`parseString()`](#parsestring)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Translation`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Translation/YamlParser.php)


<p><br /></p>

## Methods

### parseFile

```php
public static function parseFile(string $filename): array<string, mixed>
```

Parse a YAML file and return the structured data.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Translation/YamlParser.php#L46)


<br />

#### Parameters

| Name        | Type     | Description                    |
| ----------- | -------- | ------------------------------ |
| `$filename` | `string` | Path to the YAML file to parse |


<br />

#### Returns

`array`&lt;`string`, `mixed`&gt; — The parsed YAML data


<br />

#### Throws

- [`ClientThrowable`](API-Exceptions-ClientThrowable) — If the file cannot be read or parsed
- `InvalidArgumentException` — If message translation parameters are invalid
- `ReflectionException` — If exception location capture fails


<br />

### parseString

```php
public static function parseString(string $yamlString): array<string, mixed>
```

Parse a YAML string and return the structured data.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Translation/YamlParser.php#L76)


<br />

#### Parameters

| Name          | Type     | Description               |
| ------------- | -------- | ------------------------- |
| `$yamlString` | `string` | The YAML content to parse |


<br />

#### Returns

`array`&lt;`string`, `mixed`&gt; — The parsed YAML data


<br />

#### Throws

- [`ClientThrowable`](API-Exceptions-ClientThrowable) — If the YAML cannot be parsed
- `InvalidArgumentException` — If message translation parameters are invalid
- `ReflectionException` — If exception location capture fails
