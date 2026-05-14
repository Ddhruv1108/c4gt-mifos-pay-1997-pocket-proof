# Mifos Pay Pocket — Dashboard, Link & Delink Wireframes

> Text wireframes only. Actual UI components will use Material 3 / Compose Multiplatform.

## Screen 1: Pocket Dashboard

```
┌─────────────────────────────────────────┐
│ ← Back        Pocket          [+ Add]   │
├─────────────────────────────────────────┤
│ ┌─────────────────────────────────────┐ │
│ │ Total Balance                       │ │
│ │                                     │ │
│ │        USD -$1,800.00               │ │
│ │     (5 accounts)                    │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │ 🏦 Primary Savings                  │ │
│ │ SA-001001                  +$5,400  │ │
│ └─────────────────────────────────────┘ │
│ ┌─────────────────────────────────────┐ │
│ │ 📋 Education Loan                   │ │
│ │ LN-002002                 -$12,000  │ │
│ │ ← swipe to delink                   │ │
│ └─────────────────────────────────────┘ │
│ ┌─────────────────────────────────────┐ │
│ │ 📊 Community Shares                 │ │
│ │ SH-003003                    +$800  │ │
│ └─────────────────────────────────────┘ │
│ ┌─────────────────────────────────────┐ │
│ │ 🏦 Emergency Fund                   │ │
│ │ SA-004004                  +$2,500  │ │
│ └─────────────────────────────────────┘ │
│ ┌─────────────────────────────────────┐ │
│ │ 📊 Agri Investment Shares           │ │
│ │ SH-005005                  +$1,500  │ │
│ └─────────────────────────────────────┘ │
└─────────────────────────────────────────┘
```

### States

| State | Visual |
|---|---|
| Loading | Shimmer placeholders for 3 account rows + balance skeleton |
| Empty | "No accounts in your Pocket yet" illustration + "Link your first account" button |
| Error | "Could not load accounts" + Retry button |
| Success | Balance card + scrollable account list |

## Screen 2: Link Account

```
┌─────────────────────────────────────────┐
│ ← Back        Link Account              │
├─────────────────────────────────────────┤
│ Account Type                             │
│ ┌─────────────────────────────────────┐ │
│ │ ○ Savings    ○ Loans    ○ Shares   │ │
│ │ ○ PISP (External)                   │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ Account Number / ID                      │
│ ┌─────────────────────────────────────┐ │
│ │                                     │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ Preview (shown after ID entered)         │
│ ┌─────────────────────────────────────┐ │
│ │ Account: Primary Savings            │ │
│ │ Balance: +$5,400.00                │ │
│ │ Status: Active                      │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │          [Link Account]              │ │
│ └─────────────────────────────────────┘ │
└─────────────────────────────────────────┘
```

### States

| State | Visual |
|---|---|
| Initial | Type selector + empty ID field, button disabled |
| Preview loaded | Account summary card shown, button enabled |
| Submitting | Button shows spinner, inputs disabled |
| Success | Snackbar "Account linked", navigate back to dashboard |
| Error | Inline error below button: "Account not found" or "Already linked" |

## Screen 3: Delink Confirmation Dialog

```
┌─────────────────────────────────────────┐
│  ┌─────────────────────────────────┐    │
│  │   Remove account from Pocket?   │    │
│  │                                 │    │
│  │   📋 Education Loan             │    │
│  │   LN-002002           -$12,000 │    │
│  │                                 │    │
│  │   ⚠️ This loan has an           │    │
│  │   outstanding balance.          │    │
│  │   Confirm removal?              │    │
│  │                                 │    │
│  │      [Cancel]  [Remove]         │    │
│  └─────────────────────────────────┘    │
└─────────────────────────────────────────┘
```

### States

| State | Visual |
|---|---|
| Normal delink | Account info + Confirm/Cancel |
| Loan with balance | Warning text + secondary confirm |
| Submitting | Buttons disabled, spinner |
| Success | Snackbar, account removed from list |
| Error | Snackbar "Could not delink. Try again." |

## Color/Icon Legend

| Account Type | Icon | Balance Colour |
|---|---|---|
| SAVINGS | 🏦 (bank) | Green (positive) |
| LOANS | 📋 (clipboard) | Red (negative) |
| SHARES | 📊 (chart) | Green (positive) |
| PISP | 🔗 (link) | Grey (informational) |
