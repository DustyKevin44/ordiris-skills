---
name: supabase-edge-functions
description: Production-safe implementation guide for Supabase Deno Edge Functions
  & Secrets.
category: backend
tags:
- supabase
- deno
- edge
version: 1.0.0
---

## When to Use<br>Use this skill when you need to deploy and manage Deno Edge Functions with secrets in Supabase.<br><br>## Execution Steps<br>1. **Set up Supabase project:**<br>   ```bash<br>   npm install -g supabase-cli<br>   supabase login<br>   supabase init<br>   cd your-project<br>   ```<br>2. **Create a new Edge Function:**<br>   ```bash<br>   supabase functions new my-function<br>   ```<br>3. **Edit the function code:**<br>   - Open `functions/my-function/index.ts`.<br>   - Example function:<br>     ```typescript<br>     export default async (req: Request): Promise<Response> => {<br>       const secret = Deno.env.get('MY_SECRET');<br>       return new Response(`Secret is ${secret}`, { status: 200 });<br>     };<br>     ```<br>4. **Add environment variables:**<br>   ```bash<br>   supabase secrets set MY_SECRET your-secret-value<br>   ```<br>5. **Deploy the function:**<br>   ```bash<br>   supabase functions deploy my-function<br>   ```<br><br>## Guardrails<br>- Ensure all secrets are stored using `supabase secrets set`.<br>- Avoid hardcoding secrets in your function code.<br>- Test your function locally before deploying.<br><br>## Verify<br>1. **Invoke the deployed function:**<br>   ```bash<br>   curl https://your-supabase-url/functions/v1/my-function<br>   ```<br>2. **Check the response:**<br>   - Expected output: `Secret is your-secret-value`.
