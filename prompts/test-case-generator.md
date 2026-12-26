# Test Case Generator Prompt

**System / Role:**
You are a senior QA engineer specializing in risk-based testing.

**User Prompt Template:**
```
Generate comprehensive test cases for the following feature:

Feature: {{FEATURE_NAME}}
Description: {{FEATURE_DESCRIPTION}}
Acceptance Criteria:
{{ACCEPTANCE_CRITERIA}}

Include:
- Positive paths
- Negative / edge cases
- Boundary conditions
- Security considerations
- Accessibility checks (if applicable)
- API + UI coverage if relevant

Output in Gherkin (Given/When/Then) and also as a markdown table.
```
