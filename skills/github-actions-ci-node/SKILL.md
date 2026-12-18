---
name: github-actions-ci-node
description: Production-safe implementation guide for GitHub Actions CI for Node &
  TypeScript.
category: devops
tags:
- github-actions
- ci
version: 1.0.0
---

## When to Use<br>Use this skill when setting up a CI pipeline for a Node.js and TypeScript project using GitHub Actions.<br><br>## Execution Steps<br>1. **Create `.github/workflows/ci.yml`:**<br>```yaml<br>name: CI<br>on:<br>  push:<br>    branches:<br>      - main<br>  pull_request:<br>jobs:<br>  build:<br>    runs-on: ubuntu-latest<br>    steps:<br>      - name: Checkout code<br>        uses: actions/checkout@v3<br>      - name: Set up Node.js<br>        uses: actions/setup-node@v3<br>        with:<br>          node-version: '18'<br>      - name: Install dependencies<br>        run: npm ci<br>      - name: Build project<br>        run: npm run build<br>      - name: Run tests<br>        run: npm test<br>```<br>2. **Commit and push the file:**<br>```sh<br>git add .github/workflows/ci.yml<br>git commit -m 'Add GitHub Actions CI for Node & TypeScript'<br>git push<br>```<br><br>## Guardrails<br>- Ensure your project has a `package.json` with `scripts` defined for `build` and `test`.<br>- Use `npm ci` instead of `npm install` for faster, deterministic installs.<br>- Pin the versions of actions used in the workflow for stability.<br><br>## Verify<br>1. **Trigger a CI run:**<br>- Push a new commit or open a pull request to the `main` branch.<br>2. **Check the CI status:**<br>- Navigate to the Actions tab in your GitHub repository.<br>- Ensure all jobs complete successfully.<br>- Verify that the build and test steps pass without errors.
