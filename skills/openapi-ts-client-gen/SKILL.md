---
name: openapi-ts-client-gen
description: Production-safe implementation guide for OpenAPI TypeScript Client Codegen.
category: frontend
tags:
- openapi
- typescript
version: 1.0.0
---

## When to Use<br>Use this skill when you need to generate a TypeScript client from an OpenAPI specification.<br><br>## Execution Steps<br>1. Install the OpenAPI Generator CLI:<br>```bash<br>npm install @openapitools/openapi-generator-cli -g<br>```<br>2. Generate the TypeScript client:<br>```bash<br>openapi-generator-cli generate -i https://example.com/api-docs.json -g typescript-fetch -o ./client<br>```<br>3. Navigate to the generated client directory:<br>```bash<br>cd client<br>```<br>4. Install dependencies:<br>```bash<br>npm install<br>```<br>5. Build the client:<br>```bash<br>npm run build<br>```<br><br>## Guardrails<br>- Ensure the OpenAPI spec is valid and accessible.<br>- Customize the generator options as needed using the `-c` flag with a configuration file.<br>- Review the generated code for any necessary adjustments.<br><br>## Verify<br>1. Check if the client is generated successfully:<br>```bash<br>ls -l client<br>```<br>2. Test the client by running a sample request:<br>```bash<br>node dist/index.js<br>```
