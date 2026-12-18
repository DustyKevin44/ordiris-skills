---
name: git-precommit-lint-staged
description: Production-safe implementation guide for Husky & lint-staged Pre-Commit
  Quality Gate.
category: devops
tags:
- git
- lint
version: 1.0.0
---

## When to Use<br>Husky & lint-staged ensure code quality before commits by running linters on staged files.<br><br>## Execution Steps<br>1. Install Husky and lint-staged:<br>```sh<br>npm install husky lint-staged --save-dev<br>```<br>2. Initialize Husky:<br>```sh<br>npx husky install<br>```<br>3. Add a pre-commit hook:<br>```sh<br>npx husky add .husky/pre-commit 'npx lint-staged'<br>```<br>4. Configure lint-staged in `package.json`:<br>```json<br>{<br>  'lint-staged': {<br>    '*.{js,ts}': ['eslint --fix', 'prettier --write'],<br>    '*.{css,scss}': ['stylelint --fix']<br>  }<br>}<br>```<br>5. Commit changes:<br>```sh<br>git add .husky/pre-commit package.json<br>git commit -m 'Add Husky & lint-staged pre-commit hooks'<br>```<br><br>## Guardrails<br>- Ensure `lint-staged` is configured to only run on staged files.<br>- Avoid running heavy tasks that could slow down the commit process.<br>- Regularly update Husky and lint-staged to their latest versions.<br><br>## Verify<br>1. Stage some changes and commit:<br>```sh<br>git add <file-to-lint>.js<br>git commit -m 'Test commit with lint-staged'<br>```<br>2. Verify that linters run and fix issues automatically.<br>3. Check the commit log to ensure the commit was successful.
