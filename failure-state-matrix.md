# Mifos Pay Pocket — Failure & Edge Case Matrix

## Network & Connectivity

| Scenario | UI State | User Action | Recovery |
|---|---|---|---|
| No network on load | Error card: "Connect to the internet" | Tap Retry | Exponential backoff retry |
| Network lost during link | Timeout error after 30s | Tap Retry | Idempotent — safe to retry |
| Slow network (>5s) | Loading shimmer persists | None (automatic) | 15s timeout → error state |
| Server unreachable (DNS) | Error card: "Server not reachable" | Tap Retry | Check base URL config |
| Session expired (401) | Redirect to login | Re-authenticate | Return to dashboard after login |

## API Errors

| HTTP Code | Scenario | Display Message | Action |
|---|---|---|---|
| 400 | Invalid account ID or type | "Account not found. Check the account number." | Edit input, retry |
| 401 | Expired or missing token | "Session expired. Please log in again." | Navigate to login |
| 403 | Account belongs to another user | "You cannot link this account." | Contact support |
| 404 | Pocket endpoint not found | "Service unavailable. Try again later." | Retry, contact support |
| 409 | Account already linked | "This account is already in your Pocket." | Refresh dashboard |
| 422 | Validation failure | "Please check your input." | Edit input |
| 429 | Rate limit exceeded | "Too many requests. Please wait." | Retry after delay |
| 500 | Internal server error | "Something went wrong. Please try again." | Retry |
| 503 | Service under maintenance | "Pocket service is under maintenance." | Retry later |

## Data Integrity

| Scenario | Detection | Handling |
|---|---|---|
| Malformed JSON response | kotlinx.serialization parse error | Return generic error, log details |
| Missing required field | Null field in response model | Show partial data with warning |
| Negative aggregated balance | Mathematical correct but unusual | Display in red with info tooltip |
| Duplicate account in list | Duplicate accountId values | Deduplicate by accountId + type |
| Balance exceeds display format | >999,999.99 | Format with abbreviated: "$1.2M" |
| Currency mismatch | Accounts in different currencies | Show per-currency aggregates |

## User Interaction Edge Cases

| Scenario | Expected Behaviour |
|---|---|
| Double-tap Link button | First tap triggers API, second tap disabled until response |
| Rapid pull-to-refresh | Debounce: ignore refreshes within 2 seconds of last |
| Swipe delink on PISP account | Swipe disabled (PISP accounts managed externally) |
| Delink during active link operation | Delink queued until link completes or fails |
| Navigate back during loading | Cancel in-flight API call via coroutine scope |
| Open app offline | Show cached data (if available) with "Offline" banner |
| Switch account type in Link screen | Clears preview and account ID field |

## Accessibility

| Scenario | Expected Behaviour |
|---|---|
| Screen reader active | All account rows use content descriptions |
| Font size increased | Layout scales correctly (no truncation) |
| Color blind mode | Account type indicated by icon + text, not colour alone |
| Keyboard navigation | Tab order: account list → add button → refresh |
| Reduced motion | Disable shimmer animation, use fade instead |
