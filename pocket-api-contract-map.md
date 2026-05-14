# Mifos Pay Pocket API Contract Map

## Overview

The Pocket feature enables users to organise their financial accounts (savings, loans, shares, external/PISP) into a unified view. This document maps each Pocket API endpoint to the KMP implementation layer.

## Base URL

```
https://{host}/fineract-provider/api/v1
```

## Endpoints

### GET /self/pockets — Retrieve Linked Accounts

**Purpose:** Fetch all linked accounts for the authenticated user.

**Response (`200 OK`):**

```json
{
  "pocketAccounts": [
    {
      "id": 1,
      "accountId": 1001,
      "accountType": "SAVINGS",
      "accountNumber": "SA-001001",
      "accountName": "Primary Savings",
      "currency": "USD",
      "currencyCode": "USD",
      "accountBalance": 2500.00,
      "openingDate": "2024-01-15",
      "isPISP": false,
      "externalId": null
    }
  ],
  "aggregatedBalance": 2500.00,
  "totalAccounts": 1
}
```

**Error States:**
- `401 Unauthorized` — Invalid or expired token
- `403 Forbidden` — Insufficient permissions
- `500 Internal Server Error` — Backend failure

### POST /self/pockets?command=linkAccounts — Link Accounts

**Purpose:** Link one or more accounts to the user's Pocket.

**Request Body:**

```json
{
  "linkAccounts": [
    {
      "accountId": 2002,
      "accountType": "LOANS"
    },
    {
      "accountId": 3003,
      "accountType": "SHARES"
    }
  ]
}
```

**Response (`200 OK`):**

```json
{
  "resourceId": 42,
  "changes": {
    "linkedAccounts": [2002, 3003]
  }
}
```

**Error States:**
- `400 Bad Request` — Invalid account ID or type
- `403 Forbidden` — Account does not belong to user
- `409 Conflict` — Account already linked

### POST /self/pockets?command=delinkAccounts — Delink Accounts

**Purpose:** Remove one or more accounts from the user's Pocket.

**Request Body:**

```json
{
  "delinkAccounts": [
    {
      "accountId": 2002,
      "accountType": "LOANS"
    }
  ]
}
```

**Response (`200 OK`):**

```json
{
  "resourceId": 42,
  "changes": {
    "delinkedAccounts": [2002]
  }
}
```

**Error States:**
- `400 Bad Request` — Account not in pocket
- `403 Forbidden` — Cannot delink due to outstanding obligations

## Data Model

```
PocketAccount
├── id: Long
├── accountId: Long
├── accountType: AccountType (SAVINGS, LOANS, SHARES, PISP)
├── accountNumber: String
├── accountName: String
├── currency: String
├── currencyCode: String
├── accountBalance: BigDecimal
├── openingDate: LocalDate
├── isPISP: Boolean
└── externalId: String?

PocketSummary
├── pocketAccounts: List<PocketAccount>
├── aggregatedBalance: BigDecimal
└── totalAccounts: Int
```

## KMP Module Mapping

| API Endpoint | Repository | ViewModel | Screen |
|---|---|---|---|
| GET /self/pockets | PocketRepository.fetchPocket() | PocketViewModel | PocketDashboardScreen |
| POST /self/pockets?command=linkAccounts | PocketRepository.linkAccounts() | PocketViewModel | LinkAccountScreen |
| POST /self/pockets?command=delinkAccounts | PocketRepository.delinkAccounts() | PocketViewModel | DelinkConfirmDialog |

## Auth & Security

- All Pocket endpoints require OAuth2/Bearer token in `Authorization` header
- Token obtained via Mifos Pay login flow
- Account visibility is scoped to the authenticated user's accounts
- PISP accounts are read-only through the Pocket; link/delink is managed externally

## References

- [Pocket API Swagger](https://sandbox.mifos.community/fineract-provider/swagger-ui/index.html#/Pocket)
- [Link Accounts API Docs](https://demo.mifos.io/api-docs/apiLive.htm#linkaccountstopocket)
- Implementation Epic: [MW-378](https://mifosforge.jira.com/browse/MW-378)
