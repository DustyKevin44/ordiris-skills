---
name: vitest-unit-mocking
description: Production-safe implementation guide for Vitest Unit Testing & Module
  Mocking.
category: testing
tags:
- vitest
- typescript
version: 1.0.0
---

## When to Use<br>Vitest for unit testing and module mocking in TypeScript projects.<br><br>## Execution Steps<br>1. **Install Vitest**:<br>   ```sh<br>   npm install vitest --save-dev<br>   ```<br>2. **Create Test File**:<br>   - Example: `src/components/MyComponent.test.ts`<br>3. **Write Unit Test**:<br>   ```ts<br>   import { describe, it, expect } from 'vitest';<br>   import { MyComponent } from './MyComponent';<br>   <br>   describe('MyComponent', () => {<br>     it('should render correctly', () => {<br>       const component = new MyComponent();<br>       expect(component.render()).toBe('Expected Output');<br>     });<br>   });<br>   ```<br>4. **Mock Module**:<br>   ```ts<br>   import { vi } from 'vitest';<br>   <br>   vi.mock('./Dependency', () => ({<br>     default: vi.fn().mockReturnValue('Mocked Value')<br>   }));<br>   ```<br>5. **Run Tests**:<br>   ```sh<br>   npx vitest run<br>   ```<br><br>## Guardrails<br>- Ensure all tests are isolated and do not share state.<br>- Avoid global mocks; use local mocks where possible.<br>- Keep test files in the same directory as the source files.<br><br>## Verify<br>1. **Check Test Coverage**:<br>   ```sh<br>   npx vitest coverage<br>   ```<br>2. **Review Test Results**:<br>   - Ensure all tests pass.<br>   - Review coverage report for any uncovered lines.
