
Interface for mapping exception error enums to their default message keys.

Provides a contract for retrieving default translation message keys for various types of exceptions in the OpenFGA SDK. This interface enables consistent error messaging across the SDK by centralizing the mapping between error types and their corresponding human-readable messages, supporting internationalization and localization.

The interface handles all major error categories in the OpenFGA SDK: authentication, client, configuration, network, and serialization errors. Each method returns a Messages enum that can be used with the translation system to generate localized error messages.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Related Classes](#related-classes)
- [Methods](#methods)
  - [`forAuthenticationError()`](#forauthenticationerror)
  - [`forClientError()`](#forclienterror)
  - [`forConfigurationError()`](#forconfigurationerror)
  - [`forError()`](#forerror)
  - [`forNetworkError()`](#fornetworkerror)
  - [`forSerializationError()`](#forserializationerror)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Exceptions`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Exceptions/DefaultMessagesInterface.php)


<p><br /></p>

## Related Classes

- [DefaultMessages](API-Exceptions-DefaultMessages) (implementation)


<p><br /></p>

## Methods

### forAuthenticationError

```php
public static function forAuthenticationError(AuthenticationError $error): Messages
```

Get the default message key for an authentication error.

Maps authentication-related error types (such as expired tokens or invalid credentials) to their corresponding message keys. These messages typically guide users on how to resolve authentication issues with the OpenFGA service.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Exceptions/DefaultMessagesInterface.php#L40)


<br />

#### Parameters

| Name     | Type                                            | Description                                          |
| -------- | ----------------------------------------------- | ---------------------------------------------------- |
| `$error` | [`AuthenticationError`](API-Exceptions-AuthenticationError) | The specific authentication error type that occurred |


<br />

#### Returns

[`Messages`](API-Messages) — The corresponding message enum case for translation


<br />

### forClientError

```php
public static function forClientError(ClientError $error): Messages
```

Get the default message key for a general client error.

Maps high-level client error categories to their corresponding message keys. These are broad error classifications that encompass various types of SDK usage and operational failures.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Exceptions/DefaultMessagesInterface.php#L52)


<br />

#### Parameters

| Name     | Type                            | Description                                  |
| -------- | ------------------------------- | -------------------------------------------- |
| `$error` | [`ClientError`](API-Exceptions-ClientError) | The specific client error type that occurred |


<br />

#### Returns

[`Messages`](API-Messages) — The corresponding message enum case for translation


<br />

### forConfigurationError

```php
public static function forConfigurationError(ConfigurationError $error): Messages
```

Get the default message key for a configuration error.

Maps configuration-related error types (such as missing PSR components or invalid setup) to their corresponding message keys. These messages typically provide guidance on proper SDK configuration and setup.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Exceptions/DefaultMessagesInterface.php#L64)


<br />

#### Parameters

| Name     | Type                                          | Description                                         |
| -------- | --------------------------------------------- | --------------------------------------------------- |
| `$error` | [`ConfigurationError`](API-Exceptions-ConfigurationError) | The specific configuration error type that occurred |


<br />

#### Returns

[`Messages`](API-Messages) — The corresponding message enum case for translation


<br />

### forError

```php
public static function forError(
    AuthenticationError|ClientError|ConfigurationError|NetworkError|SerializationError $error,
): Messages
```

Get the default message key for any supported error type.

Generic method that accepts any error enum type and routes it to the appropriate specific method. This provides a unified interface for error message lookup when the specific error type is not known at compile time.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Exceptions/DefaultMessagesInterface.php#L77)


<br />

#### Parameters

| Name     | Type                                                                                                                                                                                                                                      | Description                          |
| -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------ |
| `$error` | [`AuthenticationError`](API-Exceptions-AuthenticationError) &#124; [`ClientError`](API-Exceptions-ClientError) &#124; [`ConfigurationError`](API-Exceptions-ConfigurationError) &#124; [`NetworkError`](API-Exceptions-NetworkError) &#124; [`SerializationError`](API-Exceptions-SerializationError) | The error enum of any supported type |


<br />

#### Returns

[`Messages`](API-Messages) — The corresponding message enum case for translation


<br />

### forNetworkError

```php
public static function forNetworkError(NetworkError $error): Messages
```

Get the default message key for a network error.

Maps network and HTTP-related error types (such as timeouts, HTTP status codes, or connectivity issues) to their corresponding message keys. These messages often include information about retry strategies and network troubleshooting.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Exceptions/DefaultMessagesInterface.php#L90)


<br />

#### Parameters

| Name     | Type                              | Description                                   |
| -------- | --------------------------------- | --------------------------------------------- |
| `$error` | [`NetworkError`](API-Exceptions-NetworkError) | The specific network error type that occurred |


<br />

#### Returns

[`Messages`](API-Messages) — The corresponding message enum case for translation


<br />

### forSerializationError

```php
public static function forSerializationError(SerializationError $error): Messages
```

Get the default message key for a serialization error.

Maps data serialization and validation error types (such as JSON parsing failures or schema validation errors) to their corresponding message keys. These messages typically provide details about data format issues and validation failures.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Exceptions/DefaultMessagesInterface.php#L103)


<br />

#### Parameters

| Name     | Type                                          | Description                                         |
| -------- | --------------------------------------------- | --------------------------------------------------- |
| `$error` | [`SerializationError`](API-Exceptions-SerializationError) | The specific serialization error type that occurred |


<br />

#### Returns

[`Messages`](API-Messages) — The corresponding message enum case for translation
