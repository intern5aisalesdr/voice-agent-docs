# Cloudflare Voice Agent Workflow State Machine

This document reflects the current implementation in `conversation-state.ts`,
`workflow.ts`, `fast-path-policy.ts`, `slot-audit.ts`, and `outcome-signals.ts`.

## State Machine

```mermaid
stateDiagram-v2
  [*] --> opening

  state opening {
    [*] --> ask_company_confirmation: optional company confirmation
    [*] --> ask_person_in_charge_available: default

    ask_company_confirmation --> ask_person_in_charge_available: company_confirmed
    ask_company_confirmation --> ask_company_confirmation: company_confirmation_unclear
    ask_company_confirmation --> ask_company_relevance: company_name_mismatch

    ask_company_relevance --> ask_person_in_charge_available: company_relevant
    ask_company_relevance --> closed: company_irrelevant

    ask_person_in_charge_available --> ask_person_in_charge_available: what_is_this / email_request
    ask_person_in_charge_available --> collecting_availability: person_unavailable / what_is_this_person_unavailable
    ask_person_in_charge_available --> waiting_for_transfer: hold_or_transfer
    ask_person_in_charge_available --> verifying_decision_maker: possible_decision_maker
    ask_person_in_charge_available --> closed: not_interested
  }

  waiting_for_transfer --> waiting_for_transfer: hold_or_transfer
  waiting_for_transfer --> collecting_availability: person_unavailable
  waiting_for_transfer --> verifying_decision_maker: possible_decision_maker
  waiting_for_transfer --> opening: what_is_this
  waiting_for_transfer --> closed: not_interested

  verifying_decision_maker --> qualifying_renewal: decision_maker_yes
  verifying_decision_maker --> collecting_referral: decision_maker_no
  verifying_decision_maker --> collecting_availability: person_unavailable
  verifying_decision_maker --> waiting_for_transfer: hold_or_transfer
  verifying_decision_maker --> opening: what_is_this
  verifying_decision_maker --> closed: not_interested

  collecting_availability --> collecting_availability: availability_clarify
  collecting_availability --> collecting_referral: callbackWindow captured
  collecting_availability --> collecting_referral_contact: callbackWindow + decisionMakerName captured
  collecting_availability --> confirming_referral_contact: callbackWindow + decisionMakerName + contact captured
  collecting_availability --> closed: not_interested

  collecting_referral --> collecting_referral: referral_name_clarify / referral_repeat_prompt
  collecting_referral --> collecting_referral_contact: decisionMakerName captured
  collecting_referral --> confirming_referral_contact: decisionMakerName + contact captured
  collecting_referral --> closed: not_interested

  collecting_referral_contact --> collecting_referral_contact: referral_contact_clarify / referral_repeat_prompt / pendingContact
  collecting_referral_contact --> confirming_referral_contact: contactToConfirm captured
  collecting_referral_contact --> closed: not_interested

  confirming_referral_contact --> closed: contact_confirmation_yes
  confirming_referral_contact --> collecting_referral_contact: contact_confirmation_no
  confirming_referral_contact --> confirming_referral_contact: contact_confirmation_correction
  confirming_referral_contact --> confirming_referral_contact: contact_confirmation_clarify

  qualifying_renewal --> qualifying_interest: renewal_timeline
  qualifying_renewal --> closed: not_interested

  qualifying_interest --> collecting_decision_maker_contact: free_review_interest_yes
  qualifying_interest --> closed: free_review_interest_no / not_interested

  collecting_decision_maker_contact --> collecting_decision_maker_contact: decision_maker_contact_clarify
  collecting_decision_maker_contact --> confirming_decision_maker_contact: decision_maker_contact
  collecting_decision_maker_contact --> closed: not_interested

  confirming_decision_maker_contact --> closed: contact_confirmation_yes
  confirming_decision_maker_contact --> collecting_decision_maker_contact: contact_confirmation_no
  confirming_decision_maker_contact --> confirming_decision_maker_contact: contact_confirmation_correction
  confirming_decision_maker_contact --> confirming_decision_maker_contact: contact_confirmation_clarify

  closed --> closed: post-close recap / goodbye
```

## Business Paths

```mermaid
flowchart TD
  Start([Call answered]) --> Greeting["Greeting: Hi, I'm Shruthi. Is this {company}?"]
  Greeting --> Company{Company confirmed?}

  Company -->|yes| AskPIC["Ask for person in charge of HR / General Insurance"]
  Company -->|wrong company| Relevance["Explain review and ask if relevant"]
  Company -->|unclear| Greeting
  Company -->|irrelevant| Closed([Closed])

  Relevance -->|relevant| AskPIC
  Relevance -->|not relevant| Closed

  AskPIC -->|what is this?| Explain["Explain BCA compliance insurance review"]
  Explain --> AskPIC
  AskPIC -->|send email first| PushTransfer["Sure, but urgent. Ask to speak first"]
  PushTransfer --> AskPIC

  AskPIC -->|hold / transfer| Transfer[Waiting for transfer]
  Transfer -->|new speaker sounds like PIC| VerifyPIC["Verify decision maker"]
  Transfer -->|not available| Availability

  AskPIC -->|person unavailable| Availability["Ask when PIC will be around"]
  Availability --> Callback["Capture callback window"]
  Callback --> ReferralName["Ask/capture PIC name"]
  ReferralName --> ReferralContact["Ask/capture PIC email or direct number"]
  ReferralContact --> ConfirmReferralContact["Repeat contact for confirmation"]
  ConfirmReferralContact -->|yes| ContactCollected([Outcome: PIC contact collected])
  ConfirmReferralContact -->|no/correction| ReferralContact

  AskPIC -->|speaker may be PIC| VerifyPIC
  VerifyPIC -->|yes| Renewal["Ask renewal timing"]
  VerifyPIC -->|no| ReferralName
  Renewal --> Interest["Ask if free review / quote is useful"]
  Interest -->|yes| DecisionMakerContact["Ask decision maker follow-up email"]
  Interest -->|no| Closed
  DecisionMakerContact --> ConfirmDecisionMakerContact["Repeat contact for confirmation"]
  ConfirmDecisionMakerContact -->|yes| PICReached([Outcome: PIC reached + contact collected])
  ConfirmDecisionMakerContact -->|no/correction| DecisionMakerContact
```

## Runtime Routing

The same workflow can be reached by interim fast paths, final fast paths, or LLM
fallback. The deterministic routes are preferred.

```mermaid
flowchart TD
  Audio["Telnyx/Twilio inbound audio"] --> STT["STT provider: Deepgram Flux currently"]
  STT --> Actions["TurnController actions"]

  Actions --> Interim{Interim transcript?}
  Interim -->|yes| InterimEligible{Eligible deterministic intent?}
  InterimEligible -->|yes| InterimRoute["interim_fast_path: preview + speak early"]
  InterimEligible -->|no| WaitFinal["Wait for final turn"]

  Actions --> Final["Final user turn"]
  WaitFinal --> Final

  Final --> ActiveInterim{Active interim fast path?}
  ActiveInterim -->|compatible| KeepInterim["Keep interim state and reply"]
  ActiveInterim -->|incompatible| Restore["Restore prior state, abort interim audio"]
  Restore --> FastPath

  ActiveInterim -->|none| FastPath{FastPathPolicy match?}
  FastPath -->|yes| ApplyWorkflow["Apply workflow event"]
  FastPath -->|no| LLM["LLM fallback with current workflow context"]

  ApplyWorkflow --> TTS["TTS reply"]
  LLM --> TTS
  TTS --> Caller["Outbound audio to caller"]

  STT -->|socket close/error| Reconnect["Schedule STT reconnect after 200ms"]
  Reconnect --> Buffer["Buffer incoming audio"]
  Buffer --> STT
```

## Fast-Path Priority Order

`FastPathPolicy.selectCandidate()` currently checks intents in this order:

```mermaid
flowchart TD
  A[Normalized transcript] --> Stop[not_interested]
  Stop --> WhatUnavailable[what_is_this + person_unavailable]
  WhatUnavailable --> What[what_is_this]
  What --> Transfer[hold_or_transfer]
  Transfer --> ContactConfirm[contact confirmation yes/no/correction]
  ContactConfirm --> EmailReferral[email request with PIC name/contact]
  EmailReferral --> CompanyConfirm[company confirmation]
  CompanyConfirm --> CompanyRelevance[company relevance]
  CompanyRelevance --> Unavailable[person unavailable]
  Unavailable --> Referral[referral slot collection]
  Referral --> DecisionVerify[decision maker yes/no]
  DecisionVerify --> DMContact[decision maker contact]
  DMContact --> EmailRequest[email request]
  EmailRequest --> DMOpening[possible decision maker opening]
  DMOpening --> Qualification[renewal / interest qualification]
  Qualification --> LLMFallback[LLM fallback if no match]
```

## Internal Fast-Path Lifecycle

This is where much of the current runtime complexity lives. Interim fast paths
are not just predictions; they can mutate workflow state before final STT
arrives, so the final transcript must either confirm or roll back that state.

```mermaid
flowchart TD
  InterimTranscript["STT interim transcript"] --> Semantic{Semantic text?}
  Semantic -->|no| Discard["Record nonsemantic interim; do nothing"]
  Semantic -->|yes| GreetingOverlap{Greeting active and not actionable?}
  GreetingOverlap -->|yes| IgnoreGreeting["Ignore greeting overlap"]
  GreetingOverlap -->|no| CancelHangup["Cancel pending hangup"]

  CancelHangup --> InterruptPolicy["maybeInterruptAssistant"]
  InterruptPolicy --> StartInterim["maybeStartInterimFastPath"]

  StartInterim --> Gates{All interim gates pass?}
  Gates -->|no| WaitFinal["Wait for final STT"]
  Gates -->|yes| SelectCandidate["selectInterimCandidate"]

  SelectCandidate --> Candidate{Candidate exists and is interim eligible?}
  Candidate -->|no| WaitFinal
  Candidate -->|yes| Snapshot["Save previous ConversationState snapshot"]

  Snapshot --> Apply["Apply workflow candidate immediately"]
  Apply --> StoreActive["Store ActiveInterimFastPath: previousState, transcript, intent, reply, nextState"]
  StoreActive --> SpeakEarly["respondWithFastPath(commitToMessages=false)"]
  SpeakEarly --> Audit["Record route, slot candidates, outcome signals"]
  Audit --> TTS["Queue TTS for interim reply"]

  WaitFinal --> FinalTranscript["Final STT user_turn_final"]
  TTS --> FinalTranscript
```

## Interim Finalization And Rollback

```mermaid
flowchart TD
  Final["Final user_turn_final"] --> Active{Active interim fast path?}
  Active -->|no| NormalFinal["Run normal final-turn routing"]

  Active -->|yes| Preview["Preview final transcript from previousState"]
  Preview --> Compatible{Compatible with interim?}

  Compatible -->|yes: transcript prefix| Keep["Keep interim result"]
  Compatible -->|yes: negative answer prefix| Keep
  Compatible -->|yes: same workflow action| KeepPreview["Use final preview state"]

  Keep --> StateChoice{Final preview state exists?}
  StateChoice -->|yes| RestorePreview["Restore final preview state"]
  StateChoice -->|no| RestoreInterim["Keep interim nextState"]
  KeepPreview --> RestorePreview

  RestorePreview --> MessageCommit["Commit user + assistant messages"]
  RestoreInterim --> MessageCommit
  MessageCommit --> Done["Do not speak again"]

  Compatible -->|no| Rollback["Restore previousState"]
  Rollback --> Abort["Abort/clear interim audio or generation"]
  Abort --> FinalRoute["Route final transcript from restored state"]
  FinalRoute --> FastPath{Fast path match?}
  FastPath -->|yes| SpeakFinalFastPath["Apply workflow + speak final fast path"]
  FastPath -->|no| LLMFallback["LLM fallback with workflow context"]
```

## Fast-Path Execution Side Effects

Every deterministic workflow response now has several side effects around the
actual spoken reply.

```mermaid
flowchart TD
  Candidate["FastPathCandidate"] --> Apply["applyWorkflowCandidate mutates ConversationState"]
  Apply --> RouteEvent["turn_route_selected"]
  RouteEvent --> SlotAudit["slotAuditEvents"]
  RouteEvent --> Outcomes["outcomeSignalEvents"]

  SlotAudit --> SlotEvents["slot_candidate_created"]
  Outcomes --> OutcomeEvents["outcome_signal"]

  SlotEvents --> Speech["enqueueAssistantSpeech"]
  OutcomeEvents --> Speech
  Speech --> WaitTTS["await ttsQueue"]
  WaitTTS --> AssistantDone["assistant_turn_done"]

  AssistantDone --> Verifier["verifySlotCandidateSoon"]
  Verifier --> VerifierEvents["slot_verification_started / completed / suspect / failed"]

  AssistantDone --> Closed{Workflow stage closed?}
  Closed -->|yes| Hangup["Schedule auto hangup grace"]
  Closed -->|no| Continue["Continue call"]
```

## Interruption And Controller Complexity

```mermaid
flowchart TD
  CallerSpeech["caller_speech_started / caller_interim_transcript"] --> ActiveInterim{Active interim?}

  ActiveInterim -->|yes| CompatibleInterim{Compatible with active interim?}
  CompatibleInterim -->|yes| Ignore["Ignore duplicate/compatible barge-in"]
  CompatibleInterim -->|no| RestorePrev["Restore previousState"]
  RestorePrev --> AbortInterim["Abort active assistant"]

  ActiveInterim -->|no| Speaking{Assistant speaking?}
  Speaking -->|no| AbortPending["Abort pending generation/TTS controller if any"]
  Speaking -->|yes| Mode{Barge-in mode allows clear?}
  Mode -->|no| IgnorePolicy["Record interrupt ignored"]
  Mode -->|yes| ClearAudio["Abort controller + send media clear"]

  AbortInterim --> Continue["Continue with new user turn"]
  AbortPending --> Continue
  ClearAudio --> Continue
```

## Side Effects And Observability

```mermaid
flowchart TD
  WorkflowEvent["Workflow event selected"] --> State["ConversationState transition"]
  State --> Reply["Spoken reply"]

  WorkflowEvent --> SlotAudit["slot_candidate_created"]
  SlotAudit --> Verifier{"verification_recommended?"}
  Verifier -->|yes| AsyncVerifier["Async LLM slot verifier"]
  AsyncVerifier --> VerificationEvents["slot_verification_started / completed / suspect / failed"]

  WorkflowEvent --> OutcomeSignals["outcome_signal"]
  OutcomeSignals --> TransferAttempt["transfer_attempted"]
  OutcomeSignals --> PICCandidate["person_in_charge_candidate_reached"]
  OutcomeSignals --> PICReached["person_in_charge_reached"]
  OutcomeSignals --> ContactCollected["person_in_charge_contact_collected"]

  Reply --> Metrics["LatencyStore / metrics dashboard"]
  VerificationEvents --> Metrics
  OutcomeSignals --> Metrics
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
