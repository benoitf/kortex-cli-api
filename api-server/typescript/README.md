# Kaiden local API server spec

[![npm version](https://img.shields.io/npm/v/@openkaiden/api-server-openapi-spec.svg)](https://www.npmjs.com/package/@openkaiden/api-server-openapi-spec)
[![Apache-2.0](https://shields.io/badge/license-Apache%202-yellow.svg)](https://opensource.org/license/apache-2-0)

OpenAPI specification of the [Kaiden](https://github.com/openkaiden/kaiden) local API server, with its TypeScript types and JSON schema validators.

## Installation

```bash
npm install @openkaiden/api-server-openapi-spec
```

## Usage

```typescript
import { createValidator, spec, type components } from '@openkaiden/api-server-openapi-spec';

type Sandbox = components['schemas']['Sandbox'];

// the specification itself, for example to register one route per operation
const paths = Object.keys(spec.paths);

// validators resolve references to the schemas of the specification
const isName = createValidator<string>({ $ref: '#/components/schemas/Name' });
isName('my-sandbox');
```

## License

This project is licensed under the Apache 2.0 License - see the [LICENSE](LICENSE) file for details.
