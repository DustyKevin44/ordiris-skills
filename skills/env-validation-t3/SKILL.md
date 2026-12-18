---
name: env-validation-t3
description: Production-safe implementation guide for Build-Time Env Validation with
  Zod.
category: security
tags:
- zod
- env
version: 1.0.0
---

## When to Use<br>Use this skill when you need to validate environment variables at build time to ensure they meet specific criteria before deployment.<br><br>## Execution Steps<br>1. **Install Zod**: `npm install zod`<br>2. **Create Env Schema**:<br>   ```typescript<br>   import { z } from 'zod';<br><br>   const envSchema = z.object({<br>     NODE_ENV: z.enum(['development', 'production']),<br>     DATABASE_URL: z.string().url(),<br>     API_KEY: z.string().min(1),<br>   });<br>   ```<br>3. **Parse Env Variables**:<br>   ```typescript<br>   const parsedEnv = envSchema.safeParse(process.env);<br><br>   if (!parsedEnv.success) {<br>     console.error('Invalid environment variables:', parsedEnv.error.format());<br>     process.exit(1);<br>   }<br>   ```<br>4. **Export Parsed Env**:<br>   ```typescript<br>   export const env = parsedEnv.data;<br>   ```<br><br>## Guardrails<br>- Ensure `process.exit(1)` is used to fail the build if env validation fails.<br>- Avoid hardcoding sensitive values in the schema.<br>- Use `.safeParse()` to handle parsing errors gracefully.<br><br>## Verify<br>1. **Run Build Script**: `npm run build`<br>2. **Check Logs**: Ensure no validation errors are logged.<br>3. **Test Env Usage**: Import and use the validated env in your application code.
