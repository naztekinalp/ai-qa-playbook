# Payment Retry Scenario

## Context
E-commerce checkout with payment gateway that can fail temporarily.

## Risk Areas
- Idempotency
- Duplicate charges
- User experience on failure
- Webhook reliability

## Sample Tests
1. Successful payment on first attempt
2. Temporary failure then retry success
3. Permanent failure after max retries
4. Concurrent retry attempts
5. Webhook arrives after user retries manually

## Playwright Example
```typescript
test('should handle payment retry successfully', async ({ page }) => {
  // navigate to checkout
  // fill payment details
  // simulate temporary failure
  // verify retry UI
  // confirm success
});
```
