# Kaiden

This repository contains OpenAPI specifications and generated code for Kaiden components.

## Directory Structure

### [`workspace-configuration/`](workspace-configuration/)
Contains the OpenAPI specification for Kaiden Workspace configuration and generated type definitions.

- **`openapi.yaml`** - OpenAPI specification for workspace configuration
- **`go/`** - Go type definitions for the workspace configuration
- **`typescript/`** - TypeScript type definitions for the workspace configuration

### [`api-server/`](api-server/)
Contains the OpenAPI specification for the local API server of the Kaiden application.

- **`openapi.json`** - OpenAPI specification of the REST API exposed by the Kaiden application on 127.0.0.1
- **`go/`** - Go type definitions for API clients
- **`rust/`** - Rust type definitions for API clients
- **`typescript/`** - TypeScript type definitions, the specification itself and schema validators

## License

This project is licensed under the Apache License 2.0. See the [LICENSE](LICENSE) file for details.
