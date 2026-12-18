---
name: llm-eval-golden-dataset
description: Production-safe implementation guide for Automated LLM Output Eval &
  Golden Dataset.
category: ai
tags:
- evals
- pytest
version: 1.0.0
---

## When to UseAutomate evaluation of LLM outputs against a golden dataset to ensure consistency and quality. Ideal for continuous integration pipelines and model monitoring.## Execution Steps1. **Install Dependencies**   ```bash   pip install pytest evals   ```2. **Create Test Cases**   - Create a directory `tests/`   - Add test files like `test_llm_output.py`   - Example test case:     ```python     import pytest     from evals import evaluate     def test_llm_response():         response = get_llm_response('What is the capital of France?')         assert evaluate(response, 'Paris') == True     ```3. **Run Tests**   ```bash   pytest tests/   ```4. **Integrate with CI/CD**   - Add a step to your CI/CD pipeline to run `pytest`   - Example GitHub Actions step:     ```yaml     - name: Run LLM Tests       run: pytest tests/     ```## Guardrails- Ensure `get_llm_response` is a safe and controlled function.- Avoid hardcoding sensitive data in test cases.- Regularly update the golden dataset to reflect changes in model performance.## Verify1. **Check Test Coverage**   ```bash   pytest --cov=tests/   ```2. **Review Test Results**   - Ensure all tests pass   - Review any failures and update test cases as needed
