
[API Documentation](..-README) > Exceptions

Exception hierarchy for type-safe error handling throughout the SDK.

**Total Components:** 13


<p><br /></p>

## Interfaces

| Name | Description |
|------|-------------|
| [`ClientThrowable`](.-ClientThrowable) | Base interface for all OpenFGA SDK exceptions. Extends the standard PHP Throwable interface with ... |
| [`DefaultMessagesInterface`](.-DefaultMessagesInterface) | Interface for mapping exception error enums to their default message keys. Provides a contract fo... |


<p><br /></p>

## Classes

| Name | Description |
|------|-------------|
| [`AuthenticationException`](.-AuthenticationException) | Authentication-related exception for the OpenFGA SDK. Thrown when authentication failures occur, ... |
| [`ClientException`](.-ClientException) | General client exception for the OpenFGA SDK. Thrown for high-level client errors that can be cat... |
| [`ConfigurationException`](.-ConfigurationException) | Configuration-related exception for the OpenFGA SDK. Thrown when configuration errors occur, typi... |
| [`DefaultMessages`](.-DefaultMessages) | Maps exception error enums to their default message keys. This class provides the concrete implem... |
| [`NetworkException`](.-NetworkException) | Network-related exception for the OpenFGA SDK. Thrown when network or HTTP communication errors o... |
| [`SerializationException`](.-SerializationException) | Serialization-related exception for the OpenFGA SDK. Thrown when data serialization, deserializat... |


<p><br /></p>

## Enumerations

| Name | Description |
|------|-------------|
| [`AuthenticationError`](.-AuthenticationError) | Authentication error types for the OpenFGA SDK. Defines specific authentication failure scenarios... |
| [`ClientError`](.-ClientError) | General client error types for the OpenFGA SDK. Defines high-level error categories that can occu... |
| [`ConfigurationError`](.-ConfigurationError) | Configuration error types for the OpenFGA SDK. Defines specific configuration-related failures th... |
| [`NetworkError`](.-NetworkError) | Network error types for the OpenFGA SDK. Defines specific network and HTTP-related failures that ... |
| [`SerializationError`](.-SerializationError) | Serialization error types for the OpenFGA SDK. Defines specific serialization and data processing... |

