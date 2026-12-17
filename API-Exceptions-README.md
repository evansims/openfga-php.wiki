
[API Documentation](API-README) > Exceptions

Exception hierarchy for type-safe error handling throughout the SDK.

**Total Components:** 13


<p><br /></p>

## Interfaces

| Name | Description |
|------|-------------|
| [`ClientThrowable`](API-Exceptions-ClientThrowable) | Base interface for all OpenFGA SDK exceptions. Extends the standard PHP Throwable interface with ... |
| [`DefaultMessagesInterface`](API-Exceptions-DefaultMessagesInterface) | Interface for mapping exception error enums to their default message keys. Provides a contract fo... |


<p><br /></p>

## Classes

| Name | Description |
|------|-------------|
| [`AuthenticationException`](API-Exceptions-AuthenticationException) | Authentication-related exception for the OpenFGA SDK. Thrown when authentication failures occur, ... |
| [`ClientException`](API-Exceptions-ClientException) | General client exception for the OpenFGA SDK. Thrown for high-level client errors that can be cat... |
| [`ConfigurationException`](API-Exceptions-ConfigurationException) | Configuration-related exception for the OpenFGA SDK. Thrown when configuration errors occur, typi... |
| [`DefaultMessages`](API-Exceptions-DefaultMessages) | Maps exception error enums to their default message keys. This class provides the concrete implem... |
| [`NetworkException`](API-Exceptions-NetworkException) | Network-related exception for the OpenFGA SDK. Thrown when network or HTTP communication errors o... |
| [`SerializationException`](API-Exceptions-SerializationException) | Serialization-related exception for the OpenFGA SDK. Thrown when data serialization, deserializat... |


<p><br /></p>

## Enumerations

| Name | Description |
|------|-------------|
| [`AuthenticationError`](API-Exceptions-AuthenticationError) | Authentication error types for the OpenFGA SDK. Defines specific authentication failure scenarios... |
| [`ClientError`](API-Exceptions-ClientError) | General client error types for the OpenFGA SDK. Defines high-level error categories that can occu... |
| [`ConfigurationError`](API-Exceptions-ConfigurationError) | Configuration error types for the OpenFGA SDK. Defines specific configuration-related failures th... |
| [`NetworkError`](API-Exceptions-NetworkError) | Network error types for the OpenFGA SDK. Defines specific network and HTTP-related failures that ... |
| [`SerializationError`](API-Exceptions-SerializationError) | Serialization error types for the OpenFGA SDK. Defines specific serialization and data processing... |

---

[← Back to API Documentation](API-README)
