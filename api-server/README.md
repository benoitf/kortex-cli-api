# Kaiden local API server

This directory contains the OpenAPI specification for the local API server of the Kaiden application.

## OpenAPI Specification

The `openapi.json` file describes the REST API that a running Kaiden application exposes on `127.0.0.1`.
The port and the bearer token are read from the owner-only `api-port` file in the Kaiden data directory.

The Kaiden application builds its routes and validates requests from this specification, and clients such as the Kaiden CLI (kdn) use the generated types.

The WebSocket terminal endpoint is not a REST operation and is not part of the specification.
