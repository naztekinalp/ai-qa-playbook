# Playwright Snippet from AI Output

```ts
test('should not double charge on concurrent retries', async ({ page }) => {
  await page.goto('/checkout');
  // Trigger two parallel retries
  // Assert only one charge
});
```

Generated from the Payment Retry risk analysis prompt and refined in Claude Code.
