---
name: gemini-structured-outputs
description: Production-safe implementation guide for Google GenAI SDK Structured
  JSON Outputs.
category: ai
tags:
- gemini
- json-schema
version: 1.0.0
---

## When to Use<br>Use this skill when you need to generate structured JSON outputs using the Google GenAI SDK.<br><br>## Execution Steps<br>1. Install the Google GenAI SDK:<br>```bash<br>pip install google-genai<br>```<br>2. Define your JSON schema:<br>```python<br>schema = {<br>    'type': 'object',<br>    'properties': {<br>        'name': {'type': 'string'},<br>        'age': {'type': 'integer'},<br>        'email': {'type': 'string', 'format': 'email'}<br>    },<br>    'required': ['name', 'age']<br>}<br>```<br>3. Generate structured output:<br>```python<br>from google.genai import GenerationConfig, Model<br><br>model = Model('gemini-pro')<br>config = GenerationConfig(max_output_tokens=200)<br>response = model.generate_text(prompt='Generate a user profile.', generation_config=config, schema=schema)<br>print(response.text)<br>```<br><br>## Guardrails<br>- Ensure the JSON schema is valid and matches the expected output structure.<br>- Limit `max_output_tokens` to prevent excessive token usage.<br>- Validate the generated JSON against the schema.<br><br>## Verify<br>1. Validate the generated JSON:<br>```python<br>import jsonschema<br><br>try:<br>    jsonschema.validate(instance=response.json(), schema=schema)<br>    print('JSON is valid.')<br>except jsonschema.exceptions.ValidationError as e:<br>    print(f'JSON validation error: {e}')<br>```
