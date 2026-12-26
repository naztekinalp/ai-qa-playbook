# AI Test Generation Patterns

## Pattern 1: Story → Gherkin
Feed a user story + acceptance criteria. Ask for prioritized Gherkin + edge cases.

## Pattern 2: Diff → Impacted Tests
Provide a git diff. Ask which existing Playwright tests are affected and what new scenarios are needed.

## Pattern 3: Failure → Root Cause Hint
Paste a failing test + stack. Ask for likely causes and next debugging steps.

## Tips
- Always ask for priority (P0/P1/P2)
- Request automation tags
- Ask for what *not* to test
- Prefer structured output (tables + Gherkin)
