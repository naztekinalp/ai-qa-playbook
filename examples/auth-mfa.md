# Example: Auth MFA — Detailed Gherkin

Using the risk analysis and test generation prompts produces comprehensive scenarios.

## Detailed Feature

```gherkin
Feature: Multi-Factor Authentication

  Background:
    Given the user has MFA enabled via authenticator app
    And the user has successfully entered email and password

  Scenario: Successful MFA
    When the user enters a valid TOTP code
    Then access to the application is granted

  Scenario: Invalid code with attempt tracking
    When the user enters an invalid code
    Then the error "Invalid code" is shown
    And remaining attempts are displayed

  Scenario: Lockout after repeated failures
    Given 4 previous failed MFA attempts
    When another invalid code is submitted
    Then the account is locked for 15 minutes

  Scenario: Code expiry
    Given the code is older than 30 seconds
    When the user submits it
    Then it is rejected and a new code can be requested
```

## Key Outputs
- Happy path login with valid code
- Invalid code handling
- Regional SMS delay risk (if SMS is used)
- Suggested Playwright selectors and assertions
- Rate limiting considerations

Ready to drop into a ticket or suite.
