# ADR-012: Fulfillment vs Delivery Boundary

## Status

**Accepted:** General Fulfillment/Delivery separation and non-automation boundary.

**Proposed amendment:** Saa9vi integration profile (awaiting Driver Platform owner acceptance).

## Date

2026-01-23 (original decision); Saa9vi profile proposed 2026-12-25.

## Context

The platform integrates with external marketplace and delivery systems. A delivery service may assign drivers, manage routes, record pickup and handover, and emit delivery lifecycle events.

Vendure has its own Fulfillment state machine and extension points, including `FulfillmentProcess` and `transitionFulfillmentToState`. These represent the marketplace's commercial fulfilment workflow; they are not the external driver's operational delivery state.

The original v1 decision intentionally separated these domains and prohibited driver applications or driver services from directly controlling Vendure Fulfillment state. That boundary remains valid and is retained by this ADR.

A Saa9vi integration now requires a narrowly scoped clarification: for a delivery created by Saa9vi, Saa9vi must be able to validate authenticated delivery evidence and update its own Vendure Fulfillment through its own authorised worker. The Driver Platform remains an operational system and does not gain Vendure access or authority.

## Decision

### Core principle

> The delivery provider reports physical delivery facts. The marketplace owns and decides its commercial Fulfillment state.

The Driver Platform MUST NOT access Vendure credentials, APIs, database records, or Fulfillment state. It MUST NOT perform Vendure Fulfillment transitions.

The marketplace MAY independently consume authenticated delivery facts and update its own Fulfillment state, provided it validates the event, delivery identity, evidence, current state, and idempotency before applying a transition.

The Saa9vi profile below is a scoped amendment to the original v1 non-automation rule. It does not grant the Driver Platform any additional authority.

## 1. Domain boundary

### 1.1 Marketplace Fulfillment

The marketplace's Fulfillment represents its commercial and seller-facing fulfilment workflow. The marketplace owns:

- Fulfillment state and transitions;
- seller and buyer notifications derived from its own state transitions;
- order completion, refunds, payment capture or settlement decisions;
- commercial reporting and dispute resolution.

The marketplace remains responsible for validating external delivery facts before changing its Fulfillment.

### 1.2 Driver Platform Delivery

The Driver Platform owns the operational delivery lifecycle, including:

- dispatch and driver assignment;
- route and delivery execution;
- pickup and delivery-attempt records;
- recipient handover verification where configured;
- delivery evidence and operational timestamps;
- delivery retries, cancellation responses and return facts.

The Driver Platform is authoritative for the operational facts it records. It is not authoritative for the marketplace's commercial Fulfillment state.

## 2. General rules (all integrations)

Unless a separately documented integration profile explicitly provides otherwise, the following rules apply:

1. Driver-originated events MUST NOT directly mutate a marketplace's Fulfillment state.
2. Driver applications and driver-service processes MUST NOT call a marketplace's Admin API or authenticate as marketplace administrators or sellers.
3. The Driver Platform MUST NOT hold marketplace administrator credentials or database access.
4. Delivery completion MUST NOT, by itself, trigger refunds, payment capture, settlement, or aggregate-order completion.
5. Delivery events MUST be treated as external input: authenticated, validated, idempotently processed, and reconciled where necessary.
6. A marketplace decides whether and how validated delivery facts affect its own commercial workflow.

A marketplace may implement its own worker or integration service to apply a transition under its own authorization and business rules. That worker is part of the marketplace boundary, not the Driver Platform.

## 3. Saa9vi integration profile (proposed amendment)

### 3.1 Scope

This profile applies only to deliveries explicitly created by Saa9vi under its approved local-hub integration contract. It covers Saa9vi local riders and local fleet partners.

It does not make the Driver Platform the integration layer for national, inter-city, or international courier services. Those remain separate Saa9vi Shipping provider integrations.

Other Driver Platform consumers retain the general rules in section 2 unless they adopt their own separately reviewed profile.

### 3.2 Responsibility split

For Saa9vi-created deliveries:

- The Driver Platform creates and operates the delivery, assigns the rider, records operational status and evidence, and reports signed delivery facts.
- Saa9vi owns the commercial Order and Fulfillment, validates the Driver Platform's reports, and performs any resulting Fulfillment transition through Saa9vi-controlled Vendure code.
- The Driver Platform MUST NOT call Vendure, possess Vendure credentials, read or write Vendure data, or decide Saa9vi Fulfillment state.
- Saa9vi MUST NOT treat an unauthenticated, unsigned, duplicate, stale, mismatched, or unsupported delivery report as authority to transition a Fulfillment.

### 3.3 Delivery handover and OTP

The intended recipient handover flow is:

1. The Driver Platform reports pickup through a signed, versioned delivery event.
2. Saa9vi validates the event and transitions the matching Fulfillment from `Pending` to `Shipped` through its own worker.
3. At the `Shipped` transition, Saa9vi generates a cryptographically random, single-use handover code and sends it to the buyer (for example, by email and the authenticated order page).
4. Saa9vi sends the Driver Platform a verifier for that delivery. It MUST send the verifier, never the plaintext code. The rider application MUST NOT receive the code or verifier.
5. The recipient gives the code to the rider at physical handover. The rider enters it into the Driver Platform.
6. The Driver Platform verifies the code against the stored verifier, enforces attempt limits, lockout, expiry and any configured proximity rule, and records the verification result.
7. On successful verification, the Driver Platform emits a signed, uniquely identified delivery event containing the verification result and evidence, but never the plaintext code or verifier.
8. Saa9vi validates the event and, if all checks pass and the matching Fulfillment is still `Shipped`, its own worker transitions the Fulfillment to `Delivered`.
9. Saa9vi derives seller and buyer notifications from the successful Vendure Fulfillment transition. The Driver Platform does not send those commercial notifications.

The recipient's provision of the code to the rider is the handover confirmation. Saa9vi MUST NOT require a second recipient confirmation after successful rider-side verification.

### 3.4 Evidence and event validation

The Saa9vi integration contract is expected to use versioned delivery events, including:

- `DELIVERY_ACCEPTED_V1`;
- `DELIVERY_PICKED_UP_V1`;
- `DELIVERY_ATTEMPT_FAILED_V1`;
- `DELIVERY_DELIVERED_V1`;
- `DELIVERY_RETURNED_V1`;
- `DELIVERY_CANCELLED_V1`.

The final event schemas and exact field requirements remain subject to the separate API/event contract review.

For a Saa9vi local-hub delivery, `DELIVERY_DELIVERED_V1` is eligible to trigger Saa9vi's worker transition only when it includes valid handover verification evidence. A delivered status without the required evidence MUST be quarantined and surfaced for operational review.

Events MUST be authenticated with a signature over the request timestamp and raw body, checked against an allowed clock-skew window, and protected against replay. Event identifiers MUST be unique and processed idempotently. Delivery identity and `dispatchRequestId` MUST match the Saa9vi dispatch record and Fulfillment.

Duplicate events MUST NOT cause duplicate transitions or notifications. Late, out-of-order, mismatched, unsupported, or invalid-evidence events MUST be quarantined rather than applied.

### 3.5 Dispatch API responsibilities

The proposed Saa9vi service-to-service contract contains four operations:

1. **Create dispatch** — create an operational delivery using an idempotent `dispatchRequestId`.
2. **Cancel dispatch** — request cancellation and return an explicit accepted/refused result.
3. **`setHandoverVerifier`** — set or replace the verifier after Saa9vi transitions the Fulfillment to `Shipped`. Each issue or resend carries a monotonically increasing `verifierGeneration`; the Driver Platform accepts only a higher generation. A stale retry MUST NOT overwrite a newer verifier. Resending MUST NOT reset the delivery's failed-attempt counter or lock.
4. **Read delivery status** — authenticated request/response operation for reconciliation. It returns delivery identity and status, plus verification evidence where applicable. It is not a delivery event and MUST NOT bypass Saa9vi's normal inbox validation path.

All operations use scoped service credentials, signed requests with timestamps, TLS, replay protection and idempotency where applicable. The Driver Platform MUST NOT accept the plaintext handover code through these operations.

The exact paths, request/response schemas, credential lifecycle, timestamp tolerance, key rotation and error codes remain to be finalised in the API contract. This ADR approves the responsibility boundary and operation set, not an implementation.

### 3.6 Cancellation, attempts and returns

- A Saa9vi dispatch that is still `QUEUED` and has not been sent to the provider may be cancelled immediately by Saa9vi.
- Once the provider has accepted the dispatch, Saa9vi records `CANCEL_REQUESTED` and waits for the provider's acknowledgement. If pickup has begun and the provider refuses cancellation, delivery continues.
- A failed delivery attempt is an operational fact; it does not by itself mark the Fulfillment delivered or cancelled.
- A `RETURNED` event records return evidence and alerts Saa9vi operations and the seller. It does not independently decide stock restoration, refund, or a Fulfillment transition. Those actions require Saa9vi's separately defined return workflow.

### 3.7 Administrative overrides

If Saa9vi resolves a delivery dispute through an audited Super Admin override, the evidence level MUST be recorded as `ADMIN_OVERRIDE`, not `VERIFIED_HANDOVER`.

An administrative override is not proof of physical recipient handover and MUST NOT satisfy review eligibility rules that require `VERIFIED_HANDOVER`. The override is performed through Saa9vi's own authorised and audited path; it does not grant the Driver Platform transition authority.

## 4. Security and operational requirements

For the Saa9vi profile:

- Service-to-service requests and outbound events MUST be authenticated, signed, timestamped and protected against replay.
- Secrets and verifiers MUST never be written to application logs.
- The plaintext handover code MUST never be sent to the Driver Platform or rider application.
- Verifier generations MUST be monotonic; stale generations MUST be rejected.
- Attempt limits, lockout, expiry and single-use semantics MUST be enforced by the Driver Platform.
- Delivery and Fulfillment references MUST be scoped and checked on every event.
- Inbound events MUST be persisted before asynchronous processing, with idempotency and retry handling.
- Reconciliation MUST use the authenticated status-read operation and feed the result through the same validation/inbox path as a webhook. A bare `DELIVERED` status without verification evidence MUST NOT transition a Fulfillment.
- Personal data and delivery evidence retention periods require separate Legal confirmation and implementation.

## 5. Explicit prohibitions retained

The Saa9vi profile does not weaken these prohibitions:

The Driver Platform and its applications MUST NOT:

- call Vendure Admin API mutations;
- authenticate as a Saa9vi administrator, seller, or buyer;
- read or write Saa9vi database records;
- call `transitionFulfillmentToState` or otherwise mutate `Fulfillment.state`;
- decide whether an order is commercially complete;
- trigger Saa9vi refunds, payment capture, settlement, or commercial notifications.

Only Saa9vi may apply its own Fulfillment transitions, using its own validated integration events and authorised worker.

## 6. Consequences

### Positive

- One clear owner for commercial Fulfillment state.
- The Driver Platform remains reusable and marketplace-neutral.
- Saa9vi can automate its local delivery workflow without granting a delivery provider commerce-system authority.
- OTP handover evidence is distinguishable from administrative dispute resolution.
- Duplicate, delayed, invalid, or replayed events cannot directly mutate Fulfillment state.

### Trade-offs and remaining work

- The Driver Platform must implement the Saa9vi profile and its service-to-service contract before integration.
- Saa9vi must implement and verify its own event inbox, worker, Fulfillment guards, notifications and reconciliation.
- The API/event schemas, retention policy, operational thresholds and scratch-server proof remain separate gates.
- No dispatch implementation is authorised solely by accepting this ADR.

## 7. Acceptance and compatibility

The original general Fulfillment/Delivery separation remains accepted.

The Saa9vi integration profile in section 3 is **proposed** and requires explicit acceptance by the Driver Platform repository owner. Once accepted, it applies only to Saa9vi-created deliveries. It does not automatically change the contract for other consumers.

Acceptance of this profile does not approve implementation, deployment, provider fees, payouts, or a production pilot. Those require their own reviews and approvals.

## Summary

> The Driver Platform owns physical delivery operations and reports authenticated facts. The marketplace owns commercial Fulfillment state. For the explicitly scoped Saa9vi profile, Saa9vi validates delivery evidence and performs its own Fulfillment transitions; the Driver Platform never accesses or controls Vendure.
