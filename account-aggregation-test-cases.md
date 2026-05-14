# Mifos Pay Pocket — Account Aggregation & Link/Delink Test Plan

## 1. Pocket Dashboard Screen

### TC-DASH-01: Display linked accounts (success)

| Field | Value |
|---|---|
| **Given** | MockPocketRepository returns 3 accounts |
| **When** | PocketDashboardScreen loads |
| **Then** | All 3 accounts displayed with type icon, name, balance, currency |
| **And** | Aggregated balance card shows correct sum |

### TC-DASH-02: Display aggregated balance with mixed types

| Field | Value |
|---|---|
| **Given** | Accounts: savings (+5400), loan (-12000), shares (+800) |
| **When** | AggregatedBalanceCard renders |
| **Then** | Balance displayed as USD -5,800.00 (negative shown in red) |

### TC-DASH-03: Empty pocket state

| Field | Value |
|---|---|
| **Given** | MockPocketRepository returns empty account list |
| **When** | PocketDashboardScreen loads |
| **Then** | "No linked accounts" empty state shown with "Link your first account" action |

### TC-DASH-04: Network error

| Field | Value |
|---|---|
| **Given** | MockPocketRepository throws IOException |
| **When** | PocketDashboardScreen loads |
| **Then** | Error state shown with "Retry" button |
| **And** | Tap retry → reload triggered |

### TC-DASH-05: Loading indicator

| Field | Value |
|---|---|
| **Given** | MockPocketRepository has 2-second delay |
| **When** | PocketDashboardScreen loads |
| **Then** | Loading shimmer/progress indicator shown during fetch |

### TC-DASH-06: Pull-to-refresh

| Field | Value |
|---|---|
| **Given** | Pocket dashboard displayed with 3 accounts |
| **When** | User pulls to refresh |
| **Then** | Repository.fetchPocket() called again |
| **And** | Display updates if data changed |

## 2. Link Account Flow

### TC-LINK-01: Link a savings account

| Field | Value |
|---|---|
| **Given** | User is on LinkAccountScreen |
| **When** | Selects account type SAVINGS, enters account ID 6006, confirms |
| **Then** | POST /self/pockets?command=linkAccounts called with correct body |
| **And** | Success snackbar shown |
| **And** | Pocket dashboard refreshes showing new account |

### TC-LINK-02: Link with invalid account ID

| Field | Value |
|---|---|
| **Given** | User is on LinkAccountScreen |
| **When** | Enters non-existent account ID, confirms |
| **Then** | API returns 400 Bad Request |
| **And** | Error message: "Account not found or invalid" |
| **And** | Current screen stays, no navigation |

### TC-LINK-03: Link an already-linked account

| Field | Value |
|---|---|
| **Given** | User is on LinkAccountScreen |
| **When** | Enters account ID 1001 (already linked), confirms |
| **Then** | API returns 409 Conflict |
| **And** | Error message: "Account is already linked to your pocket" |

### TC-LINK-04: Link a PISP account

| Field | Value |
|---|---|
| **Given** | User is on LinkAccountScreen |
| **When** | Selects PISP type, enters external account reference |
| **Then** | POST includes isPISP flag |
| **And** | PISP account appears read-only in dashboard |

## 3. Delink Account Flow

### TC-DELINK-01: Delink a savings account

| Field | Value |
|---|---|
| **Given** | Pocket dashboard shows Primary Savings |
| **When** | User swipes to delink, confirms in dialog |
| **Then** | POST /self/pockets?command=delinkAccounts called |
| **And** | Account removed from list |
| **And** | Aggregated balance recalculated |

### TC-DELINK-02: Cancel delink from dialog

| Field | Value |
|---|---|
| **Given** | Delink confirmation dialog visible |
| **When** | User taps Cancel |
| **Then** | Dialog dismissed, no API call made |
| **And** | Account list unchanged |

### TC-DELINK-03: Delink a loan with outstanding balance

| Field | Value |
|---|---|
| **Given** | Loan account (-12000) in pocket |
| **When** | User attempts to delink |
| **Then** | Warning shown: "This loan has an outstanding balance" |
| **And** | Additional confirmation required before API call |

## 4. Account Detail Navigation

### TC-NAV-01: Navigate to account detail

| Field | Value |
|---|---|
| **Given** | Pocket dashboard with account list |
| **When** | User taps an account row |
| **Then** | Navigate to AccountDetailScreen(accountId) |
| **And** | Screen shows full account details and transaction history |

### TC-NAV-02: Account detail with PISP account

| Field | Value |
|---|---|
| **Given** | PISP account in pocket list |
| **When** | User taps the PISP account |
| **Then** | Navigate to external account detail view |
| **And** | Balance shown as informational (read-only) |

## 5. Error & Edge Cases

### TC-ERR-01: API returns 500 during load

| Field | Value |
|---|---|
| **When** | GET /self/pockets returns 500 |
| **Then** | Error state with "Server error, please try again" |
| **And** | Retry button triggers reload |

### TC-ERR-02: Link request timeout

| Field | Value |
|---|---|
| **When** | POST /self/pockets?command=linkAccounts times out (>30s) |
| **Then** | Error message: "Request timed out. Please check your connection." |
| **And** | No account is linked (safe idempotency) |

### TC-ERR-03: Session expired during use

| Field | Value |
|---|---|
| **Given** | User viewing pocket dashboard |
| **When** | API returns 401 Unauthorized |
| **Then** | Navigate to login screen |
| **And** | Session refresh flow triggered |

### TC-AGG-01: Large number of accounts (stress)

| Field | Value |
|---|---|
| **Given** | MockPocketRepository returns 50+ accounts |
| **When** | Dashboard renders |
| **Then** | List scrolls smoothly (lazy column) |
| **And** | Aggregated balance calculated without overflow |

### TC-AGG-02: Currency variation

| Field | Value |
|---|---|
| **Given** | Accounts in USD, EUR, INR |
| **When** | Dashboard displays |
| **Then** | Each account shows its own currency |
| **And** | Aggregated balance shows multi-currency indicator |
