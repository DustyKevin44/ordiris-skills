---
name: github-actions-ci-python
description: Production-safe implementation guide for GitHub Actions CI for Python
  & Pytest.
category: devops
tags:
- github-actions
- python
version: 1.0.0
---

## When to Use<br>Use this skill when setting up continuous integration (CI) for a Python project using GitHub Actions and Pytest.<br><br>## Execution Steps<br>1. **Create `.github/workflows/ci.yml`:**<br>```yaml<br>name: Python CI<br>on:<br>  push:<br>    branches:<br>      - main<br>  pull_request:<br>jobs:<br>  build:<br>    runs-on: ubuntu-latest<br>    steps:<br>      - name: Checkout code<br>        uses: actions/checkout@v3<br>      - name: Set up Python<br>        uses: actions/setup-python@v4<br>        with:<br>          python-version: '3.x'<br>      - name: Install dependencies<br>        run: pip install -r requirements.txt<br>      - name: Run tests<br>        run: pytest<br>```<br>2. **Commit and push the file:**<br>```bash<br>git add .github/workflows/ci.yml<br>git commit -m 'Add GitHub Actions CI for Python'<br>git push<br>```<br><br>## Guardrails<br>- Ensure your `requirements.txt` is up-to-date.<br>- Avoid hardcoding secrets; use GitHub Secrets for sensitive information.<br>- Test the workflow locally using `act` if needed.<br><br>## Verify<br>1. **Trigger a push or pull request to the `main` branch.**<br>2. **Check the Actions tab in your GitHub repository:**<br>- The workflow should start automatically.<br>- Verify that all steps complete successfully.<br>- Check the test results and logs for any failures.
