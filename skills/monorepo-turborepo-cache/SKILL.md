---
name: monorepo-turborepo-cache
description: Production-safe implementation guide for Turborepo Remote Cache & Task
  Pipeline.
category: devops
tags:
- turborepo
- monorepo
version: 1.0.0
---

## When to Use<br>Use this skill when setting up a Turborepo remote cache and task pipeline in a monorepo environment to optimize build times and CI/CD processes.<br><br>## Execution Steps<br>1. **Install Turborepo**: Ensure Turborepo is installed in your monorepo.<br>   ```sh<br>   npm install -D turbo<br>   ```<br>2. **Configure Remote Cache**: Set up the remote cache in your `turbo.json`.<br>   ```json<br>   {<br>     $schema: 'https://turborepo.org/schema.json',<br>     pipeline: {},<br>     cache: {<br>       token: process.env.TURBO_TOKEN,<br>       mode: 'read-write'<br>     }<br>   }<br>   ```<br>3. **Set Environment Variable**: Add the `TURBO_TOKEN` to your CI/CD environment variables.<br>4. **Run Tasks with Cache**: Use the `turbo run` command to execute tasks with caching.<br>   ```sh<br>   npx turbo run build --filter=packages/*<br>   ```<br><br>## Guardrails<br>- Ensure `TURBO_TOKEN` is securely stored and not committed to version control.<br>- Regularly monitor cache usage and performance.<br>- Test changes in a staging environment before deploying to production.<br><br>## Verify<br>1. **Check Cache Hits**: Verify cache hits by running a build and checking the output.<br>   ```sh<br>   npx turbo run build --filter=packages/*<br>   ```<br>   Look for messages indicating cache hits.<br>2. **Inspect Cache Size**: Use the Turborepo dashboard to inspect the size and health of the remote cache.
