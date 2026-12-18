---
name: vercel-preview-env-sync
description: Production-safe implementation guide for Vercel Preview Deployments &
  Env Hygiene.
category: devops
tags:
- vercel
- ci
version: 1.0.0
---

## When to Use<br>Use this skill when setting up Vercel Preview Deployments to ensure environment variables are synchronized and managed securely.<br><br>## Execution Steps<br>1. **Set up Vercel Project**:<br>   - Ensure your project is connected to Vercel.<br>2. **Define Environment Variables**:<br>   - In Vercel dashboard, go to `Settings > Environment Variables`.<br>   - Add necessary environment variables for production.<br>3. **Configure Preview Deployment Settings**:<br>   - Go to `Project Settings > Git`.<br>   - Enable `Preview Deployments`.<br>4. **Sync Environment Variables**:<br>   - Use Vercel CLI to sync environment variables:<br>     ```sh<br>     vercel env pull .env.local<br>     ```<br>   - Commit `.env.local` to your repository.<br>5. **Automate Sync with CI/CD**:<br>   - Add a CI/CD step to sync environment variables on each pull request:<br>     ```yaml<br>     - name: Sync Env Variables<br>       run: vercel env pull .env.local<br>     ```<br><br>## Guardrails<br>- **Do not commit sensitive data**: Ensure `.env.local` does not contain sensitive information.<br>- **Use Vercel Secrets**: Store sensitive data as secrets in Vercel.<br>- **Review changes**: Always review changes to environment variables before merging.<br><br>## Verify<br>1. **Check Preview Deployment**: Ensure the preview deployment has the correct environment variables.<br>2. **Test Application**: Verify the application functions correctly with the new environment variables.<br>3. **Review Logs**: Check Vercel logs for any errors related to environment variables.
