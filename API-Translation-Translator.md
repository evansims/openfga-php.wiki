
Translation service for OpenFGA SDK messages. This implementation provides centralized message translation with parameter substitution without external dependencies. It supports multiple locales, domain-based organization, and automatic fallback to default locale when translations are missing. The service uses a singleton pattern to maintain translation state across the application lifecycle and supports parameter substitution using %parameter% placeholder format for compatibility with existing message definitions.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)

- [`addResource()`](#addresource)
  - [`getDefaultLanguage()`](#getdefaultlanguage)
  - [`getDefaultLocale()`](#getdefaultlocale)
  - [`has()`](#has)
  - [`reset()`](#reset)
  - [`setDefaultLanguage()`](#setdefaultlanguage)
  - [`setDefaultLocale()`](#setdefaultlocale)
  - [`trans()`](#trans)
  - [`transKey()`](#transkey)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Translation`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Translation/Translator.php)


<p><br /></p>

## Implements

- [`TranslatorInterface`](API-Translation-TranslatorInterface)


<p><br /></p>

## Related Classes

- [TranslatorInterface](API-Translation-TranslatorInterface) (interface)


<p><br /></p>

## Methods

### addResource

*<small>Implements Translation\TranslatorInterface</small>*

```php
public function addResource(
    string $format,
    string $resource,
    string $locale,
    string $domain = 'messages',
): void

```

Add a translation resource to the translator. Merges a translation file into the messages already loaded for its locale and domain, so you can reword a few messages without copying the whole file. A key in the file replaces the same key already loaded, every other message is kept, and the file added last wins. The SDK&#039;s bundled translations load first, even when you call this before the first translation, so your messages always take precedence over the bundled ones.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Translation/TranslatorInterface.php#L41)


<br />

#### Parameters

| Name        | Type     | Description                                                                        |
| ----------- | -------- | ---------------------------------------------------------------------------------- |
| `$format`   | `string` | The file format (for example, &#039;yaml&#039;, &#039;json&#039;, &#039;php&#039;) |
| `$resource` | `string` | The path to the translation file                                                   |
| `$locale`   | `string` | The locale code (for example, &#039;en&#039;, &#039;es&#039;, &#039;fr&#039;)      |
| `$domain`   | `string` | The translation domain (defaults to &#039;messages&#039;)                          |


<br />

#### Returns

`void`


<br />

### getDefaultLanguage

*<small>Implements Translation\TranslatorInterface</small>*

```php
public function getDefaultLanguage(): Language

```

Get the current default language. Returns the Language enum representing the current default locale.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Translation/TranslatorInterface.php#L50)


<br />

#### Returns

[`Language`](API-Language) — The current default language


<br />

### getDefaultLocale

*<small>Implements Translation\TranslatorInterface</small>*

```php
public function getDefaultLocale(): string

```

Get the current default locale.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Translation/TranslatorInterface.php#L57)


<br />

#### Returns

`string` — The current default locale code


<br />

### has

*<small>Implements Translation\TranslatorInterface</small>*

```php
public function has(Messages $message, string|null $locale = NULL): bool

```

Check if a translation exists for the given message. Determines whether a specific message has been translated in the given locale. This is useful for conditional messaging or fallback handling when translations may not be available for all locales. The translator skips a translation file that cannot be loaded, so this returns false for that file&#039;s locale instead of throwing.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Translation/TranslatorInterface.php#L71)


<br />

#### Parameters

| Name       | Type                         | Description                                     |
| ---------- | ---------------------------- | ----------------------------------------------- |
| `$message` | [`Messages`](API-Messages) | The message enum case to check                  |
| `$locale`  | `string` &#124; `null`       | Locale to check (defaults to configured locale) |


<br />

#### Returns

`bool` — True if translation exists, false otherwise


<br />

### reset

*<small>Implements Translation\TranslatorInterface</small>*

```php
public function reset(): void

```

Reset the translator instance. Drops every translation you added, restores English as the default language, and reloads the SDK&#039;s bundled translations on next use. This is particularly useful for testing scenarios where you need to start with a clean slate or when dynamically switching translation configurations.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Translation/TranslatorInterface.php#L81)


<br />

#### Returns

`void`


<br />

### setDefaultLanguage

*<small>Implements Translation\TranslatorInterface</small>*

```php
public function setDefaultLanguage(Language $language): void

```

Set the default language for translations. Configures the default language that is used for all translation operations when no specific language is provided. This method provides type-safe language configuration using the Language enum.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Translation/TranslatorInterface.php#L92)


<br />

#### Parameters

| Name        | Type                         | Description                    |
| ----------- | ---------------------------- | ------------------------------ |
| `$language` | [`Language`](API-Language) | The language to set as default |


<br />

#### Returns

`void`


<br />

### setDefaultLocale

*<small>Implements Translation\TranslatorInterface</small>*

```php
public function setDefaultLocale(string $locale): void

```

Set the default locale for translations. Configures the default locale that is used for all translation operations when no specific locale is provided. This setting affects the behavior of all translation methods and determines fallback behavior.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Translation/TranslatorInterface.php#L103)


<br />

#### Parameters

| Name      | Type     | Description                                                                   |
| --------- | -------- | ----------------------------------------------------------------------------- |
| `$locale` | `string` | The locale code (for example, &#039;en&#039;, &#039;es&#039;, &#039;fr&#039;) |


<br />

#### Returns

`void`


<br />

### trans

*<small>Implements Translation\TranslatorInterface</small>*

```php
public function trans(Messages $message, array<string, mixed> $parameters = [], Language|null $language = NULL): string

```

Translate a message using a Messages enum case with Language enum. Provides type-safe message translation using both the Messages and Language enums for maximum compile-time safety and better developer experience. This is the preferred method for translating SDK messages. If a translation file cannot be loaded, this skips it and falls back to the default language, then to the message key.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Translation/TranslatorInterface.php#L118)


<br />

#### Parameters

| Name          | Type                                       | Description                                       |
| ------------- | ------------------------------------------ | ------------------------------------------------- |
| `$message`    | [`Messages`](API-Messages)               | The message enum case to translate                |
| `$parameters` | `array`&lt;`string`, `mixed`&gt;           |                                                   |
| `$language`   | [`Language`](API-Language) &#124; `null` | Language to use (defaults to configured language) |


<br />

#### Returns

`string` — The translated and parameterized message


<br />

### transKey

*<small>Implements Translation\TranslatorInterface</small>*

```php
public function transKey(string $key, array<string, mixed> $parameters = [], string|null $locale = NULL): string

```

Translate a message using a translation key string. Provides direct translation access using string keys instead of the Messages enum. This method is useful for dynamic translations or when integrating with external translation keys that are not defined in the Messages enum.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Translation/TranslatorInterface.php#L132)


<br />

#### Parameters

| Name          | Type                             | Description                                   |
| ------------- | -------------------------------- | --------------------------------------------- |
| `$key`        | `string`                         | The translation key to look up                |
| `$parameters` | `array`&lt;`string`, `mixed`&gt; |                                               |
| `$locale`     | `string` &#124; `null`           | Locale to use (defaults to configured locale) |


<br />

#### Returns

`string` — The translated and parameterized message, or the key itself if no translation found
