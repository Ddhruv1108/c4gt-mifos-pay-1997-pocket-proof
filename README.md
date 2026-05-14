# Mifos Pay #1997 Proof Packet

Purpose: prove Pocket-flow understanding before final DMP submission. This replacement project replaces P2 Avanti #136.

## Artifacts

- [`pocket-api-contract-map.md`](pocket-api-contract-map.md) — 3 Pocket API endpoints mapped to KMP layers
- [`kmp-module-flow.md`](kmp-module-flow.md) — Module architecture, data flow, state machine, navigation
- [`mock-linked-accounts.json`](mock-linked-accounts.json) — 5-account fixture (savings, loan, shares, savings, shares)
- [`account-aggregation-test-cases.md`](account-aggregation-test-cases.md) — 20+ Gherkin-style test cases
- [`dashboard-link-delink-wireframes.md`](dashboard-link-delink-wireframes.md) — Text wireframes for 3 screens
- [`failure-state-matrix.md`](failure-state-matrix.md) — 20+ error/edge case scenarios

## Reviewer Boundary

This is a proof package and module design, not accepted upstream work yet. No upstream PR is open at submission time. Claim boundary: local design/contract proof only.
