
[API Documentation](..-README) > Schemas

JSON schema validation for ensuring data integrity and type safety.

**Total Components:** 14


<p><br /></p>

## Interfaces

| Name | Description |
|------|-------------|
| [`CollectionSchemaInterface`](.-CollectionSchemaInterface) | Interface for collection schema definitions in the OpenFGA system. This interface extends the bas... |
| [`SchemaBuilderInterface`](.-SchemaBuilderInterface) | Interface for building schema definitions using the builder pattern. This interface provides a fl... |
| [`SchemaInterface`](.-SchemaInterface) | Base interface for schema definitions in the OpenFGA system. This interface defines the fundament... |
| [`SchemaPropertyInterface`](.-SchemaPropertyInterface) | Interface for schema property definitions. This interface defines the contract for schema propert... |
| [`SchemaRegistryInterface`](.-SchemaRegistryInterface) | Registry for managing schema definitions in the OpenFGA system. This interface provides a central... |
| [`SchemaValidatorInterface`](.-SchemaValidatorInterface) | Interface for schema validation and object transformation in the OpenFGA system. This interface d... |
| [`ValidationServiceInterface`](.-ValidationServiceInterface) | Service for validating data against schemas. This service encapsulates the validation logic, sepa... |


<p><br /></p>

## Classes

| Name | Description |
|------|-------------|
| [`CollectionSchema`](.-CollectionSchema) | Schema definition specifically for validating and transforming collection data structures. This s... |
| [`Schema`](.-Schema) | JSON schema definition for validating and transforming data structures. This schema defines valid... |
| [`SchemaBuilder`](.-SchemaBuilder) | Fluent builder for creating JSON schemas for data validation and transformation. This builder pro... |
| [`SchemaProperty`](.-SchemaProperty) | Represents a single property definition within a schema. This class defines the validation rules,... |
| [`SchemaRegistry`](.-SchemaRegistry) | Centralized registry for managing schema definitions across the OpenFGA system. This registry pro... |
| [`SchemaValidator`](.-SchemaValidator) | Validates and transforms data according to registered JSON schemas. This validator ensures that A... |
| [`ValidationService`](.-ValidationService) | Service for validating data against schemas. This service encapsulates validation logic, separati... |

