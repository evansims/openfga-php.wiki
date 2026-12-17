
[API Documentation](API-README) > Schemas

JSON schema validation for ensuring data integrity and type safety.

**Total Components:** 14


<p><br /></p>

## Interfaces

| Name | Description |
|------|-------------|
| [`CollectionSchemaInterface`](API-Schemas-CollectionSchemaInterface) | Interface for collection schema definitions in the OpenFGA system. This interface extends the bas... |
| [`SchemaBuilderInterface`](API-Schemas-SchemaBuilderInterface) | Interface for building schema definitions using the builder pattern. This interface provides a fl... |
| [`SchemaInterface`](API-Schemas-SchemaInterface) | Base interface for schema definitions in the OpenFGA system. This interface defines the fundament... |
| [`SchemaPropertyInterface`](API-Schemas-SchemaPropertyInterface) | Interface for schema property definitions. This interface defines the contract for schema propert... |
| [`SchemaRegistryInterface`](API-Schemas-SchemaRegistryInterface) | Registry for managing schema definitions in the OpenFGA system. This interface provides a central... |
| [`SchemaValidatorInterface`](API-Schemas-SchemaValidatorInterface) | Interface for schema validation and object transformation in the OpenFGA system. This interface d... |
| [`ValidationServiceInterface`](API-Schemas-ValidationServiceInterface) | Service for validating data against schemas. This service encapsulates the validation logic, sepa... |


<p><br /></p>

## Classes

| Name | Description |
|------|-------------|
| [`CollectionSchema`](API-Schemas-CollectionSchema) | Schema definition specifically for validating and transforming collection data structures. This s... |
| [`Schema`](API-Schemas-Schema) | JSON schema definition for validating and transforming data structures. This schema defines valid... |
| [`SchemaBuilder`](API-Schemas-SchemaBuilder) | Fluent builder for creating JSON schemas for data validation and transformation. This builder pro... |
| [`SchemaProperty`](API-Schemas-SchemaProperty) | Represents a single property definition within a schema. This class defines the validation rules,... |
| [`SchemaRegistry`](API-Schemas-SchemaRegistry) | Centralized registry for managing schema definitions across the OpenFGA system. This registry pro... |
| [`SchemaValidator`](API-Schemas-SchemaValidator) | Validates and transforms data according to registered JSON schemas. This validator ensures that A... |
| [`ValidationService`](API-Schemas-ValidationService) | Service for validating data against schemas. This service encapsulates validation logic, separati... |

---

[← Back to API Documentation](API-README)
