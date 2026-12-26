# Detailed Test Generation Prompt

You are an expert QA Engineer specializing in AI-assisted test design.

## Task
Generate a comprehensive test suite for the following user story.

## User Story
{{USER_STORY}}

## Requirements
- Functional tests (happy path + edge cases)
- Negative tests
- Boundary value analysis
- Risk-based prioritization
- Include automation candidates (Playwright / Cypress)
- Suggest Gherkin scenarios

## Output Format
1. Test Cases table (ID, Title, Priority, Steps, Expected)
2. Risk assessment
3. Automation recommendations
4. Sample Gherkin

Be practical and realistic.