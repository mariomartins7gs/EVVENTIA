# EVVENTIA — Product & Business Review (SAL2)

**Status:** release candidate under review — 3 December 2026  
**Purpose:** explain the integrated value, the usable demonstration path and the boundaries preserved before final delivery.

## Product proposition

EVVENTIA supports the lifecycle of a trade event through a shared operational picture. The commercial path prepares the event and exposes read-only indicators; the field path supports exhibitor interaction, visit capture and live operational monitoring.

| Area | Demonstrable capability | Demonstration rule |
|---|---|---|
| Commercial preparation | Canvas interface with validated, read-only KPI views | Use only recorded and validated reads |
| Field operations | Web interface for exhibitor experience, visits and live monitoring | Follow only the documented walkthrough |
| Governance | Shared PostgreSQL data model and API-based integration boundary | Explain the boundary; do not expose endpoints or credentials |

## Business message

The value is not merely a dashboard or a single app. EVVENTIA connects commercial preparation and event operations while retaining one coherent data narrative: planned activity, real interaction and decision-support information.

## Evidence and boundaries

The review preserves these limits explicitly:

- application-level authorisation checks are useful evidence, but do not replace database row-level security;
- a login failure is documented as an authentication failure; the behaviour of absent or invalid tokens remains a verification item;
- access-denied claims must be supported by the actual HTTP response observed in the browser network trace;
- simulations and unvalidated writes must not run against official data;
- commercial extensions are not represented as complete unless an operative service is available.

## Four-minute route

1. Context and business value.
2. Validated commercial read-only view.
3. Exhibitor, visit and live-operation path.
4. Governance, security boundary and final-delivery route.

## Final-delivery direction

The public narrative is intentionally evidence-led: it distinguishes delivered capability, controlled demonstration and verification still pending. This keeps the scope credible and makes the next validation steps explicit.
