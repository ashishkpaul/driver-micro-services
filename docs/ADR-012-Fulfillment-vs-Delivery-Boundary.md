# ADR-012: Fulfillment vs Delivery Boundary (Explicit Non-Automation)

## Status

Accepted (original decision, 2026-01-23, text unchanged below).

Amendment A1, *Saa9vi integration profile*: **Proposed** (2026-12-25). It is an exception for Saa9vi-created deliveries only and is set out in the section "Amendment A1" at the end of this document. Until A1 is accepted, every rule below applies without exception.

## Date

2026-01-23 (original decision). Amendment A1 proposed 2026-12-25.

## Context

The platform is a **multi-vendor, location-constrained marketplace (v1)** built on **Vendure v3.5.1**.

Following prior decisions:

- **ADR-003**: Cart & Checkout Invariants  
- **ADR-005**: Delivery Logistics System Separation  
- **ADR-006**: Domain Events & Integration Contracts  
- **ADR-007**: Dispatch & Routing Algorithm  
- **ADR-008**: Vendure ↔ Driver Webhook Mapping  
- **ADR-009**: Delivery Lifecycle Events & Proof of Fulfillment  
- **ADR-010.01**: Delivery Failure & Reassignment  

the system integrates with an **external Driver / Delivery Service** that:

- Assigns drivers
- Manages routing
- Emits delivery lifecycle events

Vendure, by design, already includes a **Fulfillment state machine** intended for **warehouse and shipping workflows**.

Vendure also provides extension points such as:

- `FulfillmentProcess`
- `transitionFulfillmentToState`
- Admin-only fulfillment mutations

These capabilities **could** be used to automate fulfillment state transitions based on driver events.

This ADR explicitly forbids that automation in **v1**.

---

## Decision

### Core Principle

> **Delivery completion is not fulfillment automation.**

Vendure’s **Fulfillment FSM** and the external **Delivery lifecycle** are **intentionally separate domains**.

In **v1**, driver-originated events **MUST NOT** cause Fulfillment state transitions.

---

## Explicit Boundary Definition

### Fulfillment (Vendure Core)

Fulfillment represents:

- Warehouse picking
- Packing
- Shipping handoff
- Seller-side operational workflows

Characteristics:

- Admin-only mutations
- Human-verified actions
- Auditable seller operations
- Optional per seller / per channel

---

### Delivery (External System)

Delivery represents:

- Last-mile logistics
- Driver assignment
- Pickup and drop-off
- Proof of fulfillment

Characteristics:

- Operated externally
- Event-driven
- Append-only lifecycle
- May fail or retry independently

---

## Explicit Prohibitions (v1 – Hard Rules)

The following actions are **explicitly forbidden** in v1 (for Saa9vi-created deliveries, only if and when Amendment A1 is accepted; until then no exception applies):

### ❌ No Fulfillment FSM Automation

Inbound delivery events (`DELIVERY_*_V1`) MUST NOT:

- Call `transitionFulfillmentToState`
- Modify `Fulfillment.state`
- Use `FulfillmentProcess`
- Override admin-only fulfillment transitions
- Bypass seller/admin verification

---

### ❌ No Driver-App-to-Fulfillment Access

Driver-side applications MUST NOT:

- Call Admin API mutations
- Authenticate as admin or seller users
- Transition fulfillment states
- Complete orders implicitly

---

### ❌ No Implicit Order Completion

Delivery completion MUST NOT:

- Auto-complete Seller Orders
- Auto-complete Aggregate Orders
- Trigger refunds
- Trigger payment capture/settlement
- Trigger customer notifications

Order completion remains a **business decision**, not a logistics side-effect.

---

## Allowed Vendure Behavior (v1)

Vendure MAY:

- Accept inbound delivery lifecycle events via webhooks
- Persist delivery metadata in `SellerOrder.customFields`
- Record proof URLs and timestamps
- Expose delivery evidence in Admin UI (read-only)
- Allow human operators to decide next actions

Vendure MUST remain **passive** with respect to delivery outcomes.

---

## Rationale

This boundary exists to prevent:

- Accidental coupling of checkout to logistics availability
- Irreversible state corruption from retrying webhooks
- Sellers losing operational control
- Vendure becoming a logistics engine
- Breaking upgrade paths of Vendure core

This separation mirrors real-world systems:

- Amazon: fulfillment ≠ last-mile delivery
- Zomato: kitchen ops ≠ rider ops
- Shopify: order state ≠ carrier delivery state

---

## Rejected Alternatives

### ❌ Automate Fulfillment on `DELIVERY_DELIVERED`

Rejected because:

- Driver systems are unreliable by nature
- Delivery retries are common
- Fulfillment is a seller responsibility
- Violates ADR-003 checkout invariants

---

### ❌ Use FulfillmentProcess for Driver Events

Rejected because:

- FulfillmentProcess is designed for internal workflows
- Introduces implicit side effects
- Breaks auditability

---

## Consequences

### Positive

- Clear ownership boundaries
- No accidental automation
- Safe webhook retries
- Human-in-the-loop operations
- Upgrade-safe Vendure core

### Trade-offs

- Manual intervention required for exceptional cases
- No “auto-complete” convenience in v1
- Requires admin discipline

These trade-offs are **intentional**.

---

## Compatibility

This ADR is fully compatible with:

- ADR-001 → ADR-011
- Vendure v3.5.1
- Multi-vendor Seller Orders
- Pinelab Webhook Plugin
- External Driver Microservices

No breaking changes.

---

## Summary

> **In v1, delivery events record facts.  
> Fulfillment remains a human-controlled workflow.  
> Automation is explicitly forbidden.**

This ADR permanently closes the automation loophole and freezes the v1 delivery architecture.

---

## Follow-Ups (Optional, v2+)

- ADR-013: Fulfillment Automation Guards (if ever needed)
- ADR-014: Seller-Controlled Fulfillment Automation (opt-in)
- ADR-015: SLA & Delivery Guarantees

None are required for v1.


---

## Amendment A1 — Saa9vi integration profile (Proposed)

### A1.1 Scope and status

- Applies **only** to deliveries explicitly created by Saa9vi under its local-hub integration contract (Saa9vi local riders and local fleet partners).
- Does **not** make this service the integration layer for national, inter-city or international couriers; those are separate Saa9vi Shipping provider integrations.
- Every other consumer keeps the rules above exactly as accepted on 2026-01-23, unless it adopts its own separately reviewed profile.
- Status is **Proposed** until the repository owner accepts it. Acceptance does not authorise implementation, deployment, provider fees, payouts or a pilot.

### A1.2 What changes, and what does not

| Original rule | Under the Saa9vi profile |
|---|---|
| Inbound delivery events must not call `transitionFulfillmentToState`, change `Fulfillment.state` or use `FulfillmentProcess` | **Unchanged for this service.** It never calls Vendure and never holds Vendure credentials. The only change is on the marketplace side: Saa9vi's own authorised worker may, after validating a signed event, perform its own transition. That worker is part of Saa9vi, not of this service |
| Driver applications must not call Admin API, authenticate as admin or seller, or transition fulfilment | **Unchanged** |
| Delivery completion must not auto-complete Seller or Aggregate Orders, trigger refunds, payment capture or settlement | **This service still triggers none of these.** Any Order state that follows Saa9vi's own Fulfillment transition (for example Vendure's own roll-up) is Saa9vi's, not this service's. Refunds, capture and settlement remain separate Saa9vi decisions |
| Delivery completion must not trigger customer notifications | **This service sends no commercial or customer notification on delivery completion for Saa9vi.** Saa9vi derives its seller and buyer notifications from its own successful Fulfillment transition |
| Vendure must remain passive with respect to delivery outcomes | **Replaced for Saa9vi only** by: Saa9vi validates delivery facts and decides what, if anything, changes in its own commercial state. Nothing is pushed into Vendure by this service |

### A1.3 Responsibility split

- **This service** creates and operates the delivery, assigns the rider, records operational status and evidence, verifies the handover code, and reports signed facts.
- **Saa9vi** owns the commercial Order and Fulfillment, validates every report, and performs any transition through Saa9vi-controlled code.
- Saa9vi must not treat an unauthenticated, unsigned, duplicate, stale, mismatched or unsupported report as authority to transition a Fulfillment.

### A1.4 Handover workflow

1. This service reports pickup in a signed, versioned event.
2. Saa9vi validates it and moves its Fulfillment `Pending → Shipped`.
3. **Saa9vi** (never this service) generates a cryptographically random, single-use handover code at that moment and sends it to the buyer (email and the authenticated order page).
4. Saa9vi sends this service a **verifier**, never the plaintext code, through `setHandoverVerifier`. The rider application never receives the code or the verifier.
5. The recipient gives the code to the rider at handover; the rider enters it.
6. This service checks it against the verifier and records the result. It enforces: single use; **5 wrong entries, then a 15-minute lock** (values configurable per integration, never fewer attempts than Saa9vi's contract requires); expiry **measured from the latest verifier generation**; and any configured proximity rule. The attempt counter and lock belong to the delivery, not to a verifier generation.
7. Before a verifier has arrived, a code entry is answered "verifier pending". That answer is **not** a wrong attempt and does not count toward the limit.
8. On success it emits a signed, uniquely identified `DELIVERY_DELIVERED_V1` carrying `handoverVerified = true`, the verification time, the verifier generation and the proximity result. It never carries the code or the verifier.
9. Saa9vi validates the event and, if the Fulfillment is still `Shipped`, applies the transition.

The recipient giving the code to the rider is the handover confirmation. For Saa9vi deliveries the optional recipient receipt confirmation, if this service offers one, must be disabled.

### A1.5 Manual resolution on this side

An operator resolving a delivery dispute in this service (ADR-011) must **never** produce a `DELIVERY_DELIVERED_V1` with `handoverVerified = true`. A manual resolution is recorded as a separate fact (for example `DELIVERY_RESOLVED_MANUALLY`, name to be fixed in the contract) that Saa9vi does not treat as verified handover.

### A1.6 Events and validation

Expected versioned events: accepted, picked up, attempt failed, delivered, returned and cancelled. Final names and schemas belong to the API and event contract. Today's code emits other names (`DELIVERY_ASSIGNED`, `DELIVERY_PICKUP_CONFIRMED`, `DELIVERY_DROPOFF_CONFIRMED`, `DELIVERY_FAILED`, `DELIVERY_CANCELLED`), so one canonical set must be chosen and used by the code, ADR-009, ADR-016 and Saa9vi. A mapping layer may rename events but must not change what a fact means.

- Events are signed over timestamp and raw body, checked against a clock-skew window, protected against replay, and carry a unique event id and the `dispatchRequestId`.
- A delivered report without valid handover evidence is quarantined by Saa9vi and surfaced for review.
- A failed attempt is a non-terminal fact until a final-attempt flag; this service must support that state (today `FAILED` is terminal).

### A1.7 Dispatch API (four operations)

1. **Create dispatch**, idempotent on `dispatchRequestId`.
2. **Cancel dispatch**, with an explicit accepted or refused answer.
3. **`setHandoverVerifier`**: sets or replaces the verifier. Each issue or resend carries a monotonically increasing `verifierGeneration`; only a higher generation is stored, atomically, and it invalidates the previous one. A stale retry never overwrites a newer verifier. A resend does not reset the attempt counter or lock.
4. **Read delivery status**: authenticated request and response for reconciliation. It returns delivery identity (`deliveryId`, `dispatchRequestId`), status and, where applicable, verification evidence. It is not an event and does not bypass Saa9vi's inbox validation.

All operations use scoped service credentials, signed timestamped requests, TLS, replay protection and idempotency. None accepts a plaintext code. Paths, schemas, credential lifecycle and error codes are for the contract.

**Cancellation on this side:**
- Cancel is accepted only before pickup (`PENDING` or `ASSIGNED`); afterwards the answer is an explicit refusal and the delivery continues.
- A pickup and a cancel for the same delivery are processed through one serialized path (one lock per delivery). The first valid fact wins; the other is recorded and answered consistently.
- This service cancelling a delivery on its own (for example no rider found) is a delivery fact. It is not a Saa9vi Fulfillment cancellation.

### A1.8 Attempts and returns

A failed attempt does not by itself mark anything delivered or cancelled. A `RETURNED` fact records return evidence and alerts; it does not decide stock restoration, refund or a Fulfillment transition, which belong to Saa9vi's own return workflow.

### A1.9 Administrative override

A Saa9vi Super Admin override is performed in Saa9vi's own audited path and is recorded there as `ADMIN_OVERRIDE`, not `VERIFIED_HANDOVER`. This service has no part in it and gains no authority from it.

### A1.10 Security and operations

- Never log secrets, verifiers or codes. Never log a submitted shared secret.
- Persist inbound and outbound messages before asynchronous processing; handle retries idempotently.
- Check delivery and `dispatchRequestId` references on every operation.
- Retention of buyer coordinates, address, phone and evidence: Saa9vi proposes a 30-day purge after a terminal status and 15-minute rider-app masking at handover; Legal confirms the period. This service must implement it, including archives and logs.

### A1.11 Applicability and conformance checklist

**What applies to which implementation.** The amendment is meant for any implementation of this platform that serves Saa9vi: the existing service and a possible rebuild (for example the Phase 0 architecture package). The checklist below describes only the existing service.

| Item | Applies to |
|---|---|
| Amendment A1 (rules, scope, handover workflow) | Every implementation serving Saa9vi |
| The four-operation dispatch API contract | Every implementation serving Saa9vi |
| OTP, verifier and signed-event requirements | Every implementation serving Saa9vi |
| The conformance checklist below | The existing service at commit `7a368c5` only |
| Implementation work | The existing service or the rebuild, as the owner decides after approval |

A rebuild adopts the accepted contract but does not inherit the code-level findings below as if they described it.

**Conformance checklist (existing service, commit `7a368c5`).** Accepting this amendment does not make the code conform. These must change before an integration is enabled:

| # | Today | Required |
|---|---|---|
| 1 | The create endpoint needs a user login token; the only shared-secret route creates and dispatches at once | Dedicated service-to-service dispatch route (A1.7) |
| 2 | Inbound webhook signature checked only when an environment flag is set | Mandatory signature and timestamp, no environment opt-out |
| 3 | Outbound webhooks carry a shared secret only, no body signature or timestamp header | Signed events (A1.6) |
| 4 | Handover code generated with `Math.random`, stored in plaintext, 3 attempts | No code generated or stored for Saa9vi deliveries; verifier only; limits per A1.4 |
| 5 | The geofence is skipped when the entered code equals `BYPASS_GEO` | Remove the bypass |
| 6 | An invalid shared secret is logged | Never log it |
| 7 | `FAILED` is terminal; no return state | Non-terminal attempt failure, terminal `RETURNED` |
| 8 | Event names differ across code and ADRs | One canonical set (A1.6) |
| 9 | No purge of buyer coordinates, address or phone found | Retention per A1.10 |
| 10 | README describes driver events moving the Vendure order | Corrected to this boundary |

### A1.12 Acceptance and cross-references

- Accepting A1 does not authorise implementation. The API and event contract, the conformance changes above, Saa9vi's own scratch-server proof of its transition guards, and Legal's retention confirmation remain separate gates.
- ADR-010.01, ADR-011, ADR-011.1 and `V1-CONSTRAINTS.md` restate the original prohibition and now point here.
- Saa9vi's matching decisions are recorded in its repository (DEC-101, ADR-017 section 8, and the contract amendment draft).
