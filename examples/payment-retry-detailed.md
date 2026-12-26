# Payment Retry Scenario (Detailed Gherkin)

## Context
E-commerce checkout with payment gateway that can fail temporarily. Idempotency is required to prevent double charges.

## Risk Areas
- Idempotency
- Duplicate charges
- User experience on failure
- Webhook reliability
- Concurrent requests

## Detailed Gherkin

```gherkin
Feature: Payment Retry

  Background:
    Given a customer is checking out with a total of 79.99 EUR
    And the payment method is a valid credit card

  Scenario: Happy path — first attempt succeeds
    When the payment is submitted
    Then the charge should succeed immediately
    And the order should be confirmed

  Scenario: Temporary failure followed by successful retry
    Given the first attempt fails with a gateway timeout
    When the customer retries
    Then only one charge should be processed
    And the customer should see a success confirmation

  Scenario: Concurrent retries
    When two retry requests arrive within 500ms of each other
    Then the system should process only one charge
    And return identical responses to both requests

  Scenario: Webhook race condition
    Given the customer has already retried successfully
    When a delayed success webhook arrives
    Then it should be treated as a duplicate and ignored
```

## Playwright Example
```typescript
test('should handle payment retry successfully', async ({ page }) => {
  // navigate to checkout
  // fill payment details
  // simulate temporary failure
  // verify retry UI
  // confirm success and single charge
});
```
