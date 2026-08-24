# Lab 1: Requirements Engineering & UML Use-Case Modelling

**Problem Statement #23 — Hyperlocal Courier Dispatch & Tracking Engine**
On-demand parcel delivery platform: nearest-rider matching, multi-stop routing, live GPS tracking, and OTP-verified delivery.

## Actors
- **Sender Client** — creates courier requests, tracks rider location, optionally pays
- **Delivery Rider** — accepts/rejects dispatch, follows optimized route, verifies OTP at drop-off
- **Payment Gateway** — external system actor, processes prepaid payments

## Repository Contents

| File | Deliverable | Status |
|---|---|---|
| [RequirementsTable.csv](RequirementsTable.csv) | Requirements Table — 5 FRs (FR-001–005), 2 NFRs (NFR-001–002) with ID, Type, Description, Priority, Acceptance Criteria, Rationale | ✅ Done |
| [courier_dispatch_usecase.drawio](courier_dispatch_usecase.drawio) | UML Use-Case Diagram source — 3 actors, 7 use cases, «include» (UC-01→UC-02) and «extend» (UC-07→UC-01) | ✅ Done |
| [UseCaseFlow_UC01_RequestCourierPickup.md](UseCaseFlow_UC01_RequestCourierPickup.md) | Use-Case Flow Spec for UC-01 Request Courier Pickup — Preconditions, Postconditions, Main Success Scenario, Alternate Flow | ✅ Done |

## Use Cases

| UC ID | Use Case | Actor(s) | Maps to FR |
|---|---|---|---|
| UC-01 | Request Courier Pickup | Sender Client | FR-001 |
| UC-02 | Match Nearest Rider (included by UC-01) | — (system-internal) | FR-001 |
| UC-03 | Verify Delivery via OTP | Delivery Rider | FR-002 |
| UC-04 | Plan Multi-Stop Route | Delivery Rider | FR-003 |
| UC-05 | Track Rider Live Location | Sender Client | FR-004 |
| UC-06 | Accept/Reject Dispatch | Delivery Rider | FR-005 |
| UC-07 | Make Payment (extends UC-01) | Payment Gateway | supports FR-001 |


