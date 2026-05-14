# Mifos Pay #1997 Proof Packet

Purpose: prove Pocket-flow understanding before final DMP submission. This replacement project replaces P2 Avanti #136.

## Artifacts

- [`pocket-api-contract-map.md`](pocket-api-contract-map.md) — 3 Pocket API endpoints mapped to KMP layers
- [`kmp-module-flow.md`](kmp-module-flow.md) — Module architecture, data flow, state machine, navigation
- [`mock-linked-accounts.json`](mock-linked-accounts.json) — 5-account fixture (savings, loan, shares, savings, shares)
- [`account-aggregation-test-cases.md`](account-aggregation-test-cases.md) — 20+ Gherkin-style test cases
- [`dashboard-link-delink-wireframes.md`](dashboard-link-delink-wireframes.md) — Text wireframes for 3 screens
- [`failure-state-matrix.md`](failure-state-matrix.md) — 20+ error/edge case scenarios

## Screenshots

- [`screenshots/kmp-architecture-flow.png`](screenshots/kmp-architecture-flow.png) — The full KMP layer stack: Compose UI talks to the ViewModel, which calls the Repository interface (mock or live), routed through Ktor to the Pocket API endpoints, and back with an aggregated balance.
- [`screenshots/pocket-dashboard-wireframe.png`](screenshots/pocket-dashboard-wireframe.png) — The main Pocket screen. Aggregated balance at the top, then a scrollable list of linked accounts (savings, loan, shares, PISP) each with type icon and balance.
- [`screenshots/mock-proof-data.png`](screenshots/mock-proof-data.png) — One page that bundles three proof artifacts: the mock JSON fixture with 5 accounts, 14 sample Gherkin test scenarios, and the failure-state matrix covering network, auth, API, data, and offline edge cases.
- [`screenshots/link-account-wireframe.png`](screenshots/link-account-wireframe.png) — The link account form. Account type selector, ID input field, a live preview card that shows what you're about to link, and the confirm button.
- [`screenshots/delink-confirmation-wireframe.png`](screenshots/delink-confirmation-wireframe.png) — What happens when you try to remove an account. Dialog shows the account summary and a warning if the loan still has an outstanding balance.
- [`screenshots/empty-state-wireframe.png`](screenshots/empty-state-wireframe.png) — What the Pocket looks like with zero linked accounts. Illustration, helper text, and a CTA to link the first one.
- [`screenshots/api-failure-state-wireframe.png`](screenshots/api-failure-state-wireframe.png) — When the server returns a 500. Error details, a retry button, and an option to fall back to cached data.

## Reviewer Boundary

This is a proof package and module design, not accepted upstream work yet. No upstream PR is open at submission time. Claim boundary: local design/contract proof only.
