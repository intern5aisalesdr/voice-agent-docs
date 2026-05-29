# Cloudflare Voice Agent Workflow State Machine

This document reflects the current implementation in `conversation-state.ts`,
`workflow.ts`, `fast-path-policy.ts`, `slot-audit.ts`, and `outcome-signals.ts`.

## State Machine

![diagram](./workflow-state-machine-rendered-png-1.png)

## Business Paths

![diagram](./workflow-state-machine-rendered-png-2.png)

## Runtime Routing

The same workflow can be reached by interim fast paths, final fast paths, or LLM
fallback. The deterministic routes are preferred.

![diagram](./workflow-state-machine-rendered-png-3.png)

## Fast-Path Priority Order

`FastPathPolicy.selectCandidate()` currently checks intents in this order:

![diagram](./workflow-state-machine-rendered-png-4.png)

## Internal Fast-Path Lifecycle

This is where much of the current runtime complexity lives. Interim fast paths
are not just predictions; they can mutate workflow state before final STT
arrives, so the final transcript must either confirm or roll back that state.

![diagram](./workflow-state-machine-rendered-png-5.png)

## Interim Finalization And Rollback

![diagram](./workflow-state-machine-rendered-png-6.png)

## Fast-Path Execution Side Effects

Every deterministic workflow response now has several side effects around the
actual spoken reply.

![diagram](./workflow-state-machine-rendered-png-7.png)

## Interruption And Controller Complexity

![diagram](./workflow-state-machine-rendered-png-8.png)

## Side Effects And Observability

![diagram](./workflow-state-machine-rendered-png-9.png)

## Current Complexity Notes

- The state machine has 12 conversation stages, but `opening` contains several
  effective substates through `lastPrompt`.
- Fast path routing is order-dependent. A broad early match can prevent a later
  state-specific match.
- Interim fast paths mutate state before final STT. Compatibility logic must
  decide whether to keep or roll back that provisional state.
- Referral collection is slot-driven: callback window, PIC name, pending
  contact, contact-to-confirm, and confirmed contact can be captured in
  different combinations.
- Contact confirmation is shared by referral contacts and decision-maker
  contacts, but the close behavior differs by current stage.
- Async verifier and outcome signals are observability side effects. They do not
  currently repair workflow state or change live replies.
- STT reconnect is now part of runtime behavior: if the STT WebSocket closes,
  the Worker buffers audio and reconnects.
