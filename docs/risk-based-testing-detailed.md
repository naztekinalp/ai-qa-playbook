# Risk-Based Testing with AI

## Approach
1. Identify critical user journeys
2. Score risk (business impact × likelihood of failure)
3. Use AI to generate prioritized test cases
4. Focus automation on high-risk areas

## Risk Scoring Template
| Area | Business Impact | Failure Likelihood | Score | Priority |
|------|-----------------|--------------------|-------|----------|
| Payment | High | Medium | 8 | P0 |
| Login | High | Low | 6 | P1 |
| Profile edit | Low | Low | 2 | P3 |

## AI Prompt for Risk Analysis
"Analyze the following feature for quality risks. List top 5 risks with impact and suggested tests."
