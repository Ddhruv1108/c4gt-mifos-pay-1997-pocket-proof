# Mifos Pay Pocket — KMP Module & Data Flow Design

## Module Architecture

```
┌─────────────────────────────────────────┐
│              Pocket Dashboard UI         │  ← compose multiplatform (Android + iOS)
│  (aggregated balance, account list)      │
└──────────────────┬──────────────────────┘
                   │ observes
┌──────────────────▼──────────────────────┐
│           Pocket ViewModel               │  ← shared viewmodel
│  (state: Loading, Success, Error)        │
│  (actions: link, delink, refresh)        │
└──────────────────┬──────────────────────┘
                   │ calls
┌──────────────────▼──────────────────────┐
│           Pocket Repository              │  ← abstraction
│  interface PocketRepository {            │
│    fetchPocket(): PocketSummary          │
│    linkAccounts(req): Result             │
│    delinkAccounts(req): Result           │
│  }                                       │
└──────────────────┬──────────────────────┘
                   │ implements
┌──────────────────▼──────────────────────┐
│       PocketRepositoryImpl               │  ← Ktor HTTP client + KMP
│  (actual HTTP calls via Ktor)            │
│  (mock/fixture mode for testing)         │
└──────────────────┬──────────────────────┘
                   │ parses
┌──────────────────▼──────────────────────┐
│         Pocket API Service (Ktor)         │  ← endpoint layer
│  GET /self/pockets                       │
│  POST /self/pockets?command=linkAccounts │
│  POST /self/pockets?command=delinkAccounts│
└─────────────────────────────────────────┘
```

## Data Flow

```
User opens Pocket Dashboard
        │
        ▼
ViewModel.loadPocket() called
        │
        ▼
Repository.fetchPocket()
        │
        ▼
API Service → Ktor HTTP → GET /self/pockets
        │
        ▼ (response)
KtorClient → JSON → PocketSummary (kotlinx.serialization)
        │
        ▼
Repository returns Result<PocketSummary>
        │
        ▼
ViewModel updates StateFlow:
  - Success: display aggregated balance + account list
  - Error: show error state with retry action
```

## State Machine

```
         ┌──────────┐
         │  Idle     │
         └────┬─────┘
              │ loadPocket()
              ▼
         ┌──────────┐     ┌───────────┐
         │ Loading   │────▶│  Error    │
         └────┬─────┘     └───────────┘
              │ success         │ retry
              ▼                 ▼
         ┌──────────┐     ┌──────────┐
         │ Success   │     │ Loading  │
         └────┬─────┘     └──────────┘
              │ refresh / link / delink
              ▼
         ┌──────────┐
         │ Loading   │ (optimistic update then reconcile)
         └──────────┘
```

## Seam/Mock Architecture

For development and testing without a live Fineract instance:

```
Repository Interface (PocketRepository)
        │
        ├── PocketRepositoryImpl  (live — Ktor → real API)
        │
        └── MockPocketRepository  (fixture — returns mock PocketSummary)
                │
                └── pocket-mock.json defines test scenarios:
                    • 3 accounts (savings + loan + PISP)
                    • Empty pocket (no accounts)
                    • Error response (network failure)
                    • Large balance variations
```

## Screen Navigation

```
PocketDashboardScreen
├── AggregatedBalanceCard (total, currency)
├── AccountList
│   ├── AccountRow → onClick → AccountDetailScreen
│   └── SwipeToDelink → DelinkConfirmDialog
├── FloatingActionButton → LinkAccountScreen
└── ErrorState (retry button)

LinkAccountScreen
├── AccountTypeSelector (SAVINGS, LOANS, SHARES, PISP)
├── AccountSearchField
├── LinkedAccountPreview
└── ConfirmButton

DelinkConfirmDialog
├── Account info summary
├── Warning (if loan with balance)
└── Confirm / Cancel buttons
```

## Dependencies

| Library | Purpose |
|---|---|
| Ktor Client | HTTP networking |
| kotlinx.serialization | JSON parsing |
| Compose Multiplatform | Shared UI |
| Koin | Dependency injection |
| MockK / Turbine | ViewModel testing |
