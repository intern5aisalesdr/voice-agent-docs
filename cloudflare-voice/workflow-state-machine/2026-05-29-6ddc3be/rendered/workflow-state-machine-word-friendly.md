# Cloudflare Voice Agent Workflow State Machine

This document reflects the current implementation in `conversation-state.ts`,
`workflow.ts`, `fast-path-policy.ts`, `slot-audit.ts`, and
`outcome-signals.ts`.

## State Machine

![State Machine](./workflow-state-machine-rendered-png-1.png){width=6.5in}

```{=openxml}
<w:p><w:r><w:br w:type="page"/></w:r></w:p>
```

## Business Paths

![Business Paths](./workflow-state-machine-rendered-png-2.png){width=6.5in}

```{=openxml}
<w:p><w:r><w:br w:type="page"/></w:r></w:p>
```

## Runtime Routing

The same workflow can be reached by interim fast paths, final fast paths, or
LLM fallback. The deterministic routes are preferred.

![Runtime Routing](./workflow-state-machine-rendered-png-3.png){height=8.0in}

```{=openxml}
<w:p><w:r><w:br w:type="page"/></w:r></w:p>
```

## Fast-Path Priority Order

`FastPathPolicy.selectCandidate()` currently checks intents in this order:

![Fast-Path Priority Order](./workflow-state-machine-rendered-png-4.png){height=8.0in}

```{=openxml}
<w:p><w:r><w:br w:type="page"/></w:r></w:p>
```

## Internal Fast-Path Lifecycle

This is where much of the current runtime complexity lives. Interim fast paths
are not just predictions; they can mutate workflow state before final STT
arrives, so the final transcript must either confirm or roll back that state.

![Internal Fast-Path Lifecycle](./workflow-state-machine-rendered-png-5.png){height=8.0in}

```{=openxml}
<w:p><w:r><w:br w:type="page"/></w:r></w:p>
```

## Interim Finalization And Rollback

![Interim Finalization And Rollback](./workflow-state-machine-rendered-png-6.png){height=8.0in}

```{=openxml}
<w:p><w:r><w:br w:type="page"/></w:r></w:p>
```

## Fast-Path Execution Side Effects

Every deterministic workflow response now has several side effects around the
actual spoken reply.

![Fast-Path Execution Side Effects](./workflow-state-machine-rendered-png-7.png){height=8.0in}

```{=openxml}
<w:p><w:r><w:br w:type="page"/></w:r></w:p>
```

## Interruption And Controller Complexity

![Interruption And Controller Complexity](./workflow-state-machine-rendered-png-8.png){width=6.5in}

```{=openxml}
<w:p><w:r><w:br w:type="page"/></w:r></w:p>
```

## Side Effects And Observability

![Side Effects And Observability](./workflow-state-machine-rendered-png-9.png){width=6.5in}

```{=openxml}
<w:p><w:r><w:br w:type="page"/></w:r></w:p>
```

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
