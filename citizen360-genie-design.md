# Citizen 360 Genie — Design (v1: single agency, recommend-only)

Modeled on Workato's "Customer 360" multi-agent pattern, adapted for a government
benefits case-officer persona. Placeholder/mock system names are used throughout
(Case Management System, Document Store, Payment Platform, Policy Rules Engine,
Correspondence Log) — swap in real connector names once AIRO MCP is reconnected
and the actual workspace connectors are confirmed. Case type is deliberately kept
agency-agnostic ("benefits claim") for this pass.

---

## 1. Agent Roster

### Citizen 360 Genie (Main Agent)
- **Role:** The only thing the case officer ever talks to.
- **Objective:** Receive the officer's request, hand it to the Intent Agent, surface
  the plan for approval, wait for the Insights Agent's consolidated output, present
  one coherent answer with any escalation flag, and gate final write-back approval.
- **In scope:** Conversation UI, presenting approval prompts (plan approval, final
  recommendation approval), presenting consolidated results and escalation flags.
- **Out of scope:** Never calls a specialist IQ agent directly. Never fabricates data.
  Never bypasses the Intent Agent's contract or the Insights Agent's validation.
  Never exposes sub-agent identities/output to the officer individually.
- **Trigger:** Any officer message in the Citizen 360 conversation.

### Intent Agent
- **Role:** Front door and contract builder.
- **Objective:** Turn the officer's request into a structured, persisted "citizen
  contract" (case ID, request type, time window, required domains), grounded in a
  KB of how this agency defines each request type (review / appeal / status check /
  new claim). Ask clarifying questions until the contract is complete. Get explicit
  officer approval before anything downstream fires.
- **In scope:** Clarifying questions, contract persistence, plan-approval gate.
- **Out of scope:** Never invokes Case/Document/Payment/Policy/Communication IQ
  agents itself. Never guesses a missing required field (case ID, time window,
  request type) — always asks.
- **Trigger:** New officer request, or an officer edit to a not-yet-approved contract.

### Case IQ Agent
- **Role:** Case status, history, and prior officer notes.
- **Objective:** Return a structured summary — status, history events, notes —
  scoped to the case ID and time window in the contract.
- **In scope:** Read-only Case Management System lookups.
- **Out of scope:** No interpretation or recommendation. No document, payment, or
  correspondence data. No write-back.
- **Trigger:** Invoked only post plan-approval, only if `case_history` is in the
  contract's required domains.

### Document IQ Agent
- **Role:** Evidence retrieval and classification.
- **Objective:** Pull documents linked to the case ID within the time window,
  classify type (claim form, medical certificate, income statement), flag expected-
  but-missing documents.
- **In scope:** Read-only Document Store retrieval and extraction, scoped to case ID.
- **Out of scope:** No eligibility judgment (that's Policy IQ). No payment data.
- **PII:** Least-privilege AIRO MCP scope to the document store only; the contract
  table stores a document reference/ID, never the extracted raw content.
- **Trigger:** Invoked only if `document_verification` is required.

### Payment IQ Agent
- **Role:** Payment/entitlement history and current status.
- **In scope:** Read-only Payment Platform lookups scoped to citizen/case ID.
- **Out of scope:** No eligibility determination. No write-back or payment
  initiation (v1 has no auto-execute path at all).
- **PII:** Least-privilege AIRO MCP scope to payment data; contract stores a
  reference to the retrieved figures, not the figures themselves.
- **Trigger:** Invoked only if `payment_status` is required.

### Policy IQ Agent
- **Role:** Eligibility rules retrieval and deterministic rule evaluation.
- **Objective:** Retrieve the rule set for this case type, evaluate current facts
  against it, return per-rule pass/fail plus an explicit flag list for anything
  outside standard thresholds.
- **In scope:** Rule retrieval; deterministic evaluation against facts already
  gathered by other IQ agents (read via contract evidence references, never
  re-derived from raw chat history).
- **Out of scope:** Never issues a final determination. Never resolves its own
  flags. Does not fire until the upstream domains its evaluation depends on
  (case history, document verification, payment status — whichever are in scope
  for this contract) report complete.
- **Trigger:** Invoked once its upstream dependencies (whichever of the above are
  in `required_domains`) are marked `complete`.

### Communication IQ Agent
- **Role:** Prior correspondence with the citizen.
- **Objective:** Chronological summary of prior contact (letters, portal messages,
  call notes) relevant to the time window, so the final output never contradicts
  a prior commitment.
- **In scope:** Read-only Correspondence Log retrieval scoped to citizen ID.
- **Out of scope:** No drafting of new correspondence. No judgment on outcome.
- **Trigger:** Invoked only if `communication_history` is required.

### Insights Agent
- **Role:** Fan-in, validator, consolidator.
- **Objective:** Wait for every contract-required sub-agent to report `complete`;
  validate each output actually satisfies the contract (non-empty, right domain,
  right case/citizen ID — not just a "done" claim); consolidate into one
  recommendation with attributed evidence; explicit escalation flag for anything
  Policy IQ marked outside standard thresholds — never an auto-determination in
  those cases.
- **In scope:** Validation, consolidation, evidence attribution (which sub-agent
  supplied which fact, timestamped), presenting the recommendation for the
  officer's final write-back approval.
- **Out of scope:** Never invokes sub-agents itself. Never auto-executes any
  write-back in v1 — recommend-only, always.
- **Trigger:** Fires once the state table shows all contract-required sub-agents
  `complete` or `skipped` (or a timeout is hit).

---

## 2. Citizen Contract Table Schema (v1, single-case)

| Field | Type | Notes |
|---|---|---|
| `contract_id` | string (PK) | |
| `conversation_id` | string | Keys every state-transition log entry |
| `case_id` | string | |
| `citizen_id` | string | |
| `request_type` | enum | `eligibility_review` \| `appeal` \| `status_check` \| `new_claim` |
| `time_window_start` / `time_window_end` | date | |
| `required_domains` | set&lt;enum&gt; | Subset of `case_history`, `document_verification`, `payment_status`, `policy_check`, `communication_history` |
| `per_domain_status` | map&lt;domain, enum&gt; | `pending` \| `in_progress` \| `complete` \| `skipped` \| `error` |
| `per_domain_completed_at` | map&lt;domain, timestamp&gt; | |
| `per_domain_evidence_ref` | map&lt;domain, pointer&gt; | Pointer/ID into the evidence store — **not** the raw payload |
| `plan_approval_status` | enum | `pending` \| `approved` \| `rejected` |
| `plan_approved_by` / `plan_approved_at` | string / timestamp | |
| `final_recommendation_ref` | pointer | Points to Insights Agent output record |
| `escalation_flag` | bool | |
| `escalation_reason` | string | |
| `final_approval_status` | enum | `pending` \| `approved` \| `rejected` — second gate, before any write-back |
| `final_approved_by` / `final_approved_at` | string / timestamp | |
| `created_by` | string | Officer ID |
| `created_at` / `updated_at` | timestamp | |

**PII minimization:** the contract table is a status/routing record, not a data
store. Sensitive values (income figures, medical detail, payment amounts) live in
source systems and are re-pulled by the relevant IQ agent at consolidation time;
the contract only ever holds references/IDs plus domain status. This keeps the
table safe to expose broadly for observability without widening PII access.

---

## 3. Trigger Logic Pseudocode

### Policy IQ Agent

```
on_invoke(contract_id):
  contract = get_contract(contract_id)

  if contract.plan_approval_status != "approved":
    return bounce_to_intent_agent("plan not approved")

  if "policy_check" not in contract.required_domains:
    return skip("policy_check not required for this contract")

  deps = intersect(["case_history", "document_verification", "payment_status"],
                    contract.required_domains)
  incomplete = [d for d in deps if contract.per_domain_status[d] != "complete"]
  if incomplete:
    return wait("upstream domains not yet complete", incomplete)

  try:
    usage = airo_mcp.get_usage_instructions(tool="policy_rules_lookup")   # instructions first
    rule_set = identify_rule_set(contract.request_type, contract.case_type)  # deterministic lookup
    facts = load_facts_from_contract_refs(contract, deps)                # persisted refs, not raw chat
    query = construct_query(rule_set, facts)                             # deterministic construction
    result = airo_mcp.execute(query)
  except TimeoutError:
    log_state_transition(contract_id, "policy_check", "timeout")
    return retry_once_then_escalate("policy_check timed out")
  except Error as e:
    log_state_transition(contract_id, "policy_check", "error", detail=e)
    return report_error_to_state_table(contract_id, "policy_check", e)

  flags = [r for r in result.rule_results if r.outside_standard_threshold]
  evidence_ref = store_evidence(result)
  update_contract(contract_id, domain="policy_check", status="complete",
                   evidence_ref=evidence_ref, flags=flags)
  log_state_transition(contract_id, "policy_check", "complete")
```

### Insights Agent

```
on_invoke(contract_id):
  contract = get_contract(contract_id)

  if contract.plan_approval_status != "approved":
    return bounce_to_intent_agent("plan not approved")

  required = contract.required_domains
  statuses = { d: contract.per_domain_status[d] for d in required }

  if any(s == "error" for s in statuses.values()):
    return surface_error_with_guidance(contract_id, statuses)

  if any(s not in ("complete", "skipped") for s in statuses.values()):
    if elapsed_since(contract.updated_at) > TIMEOUT:
      return surface_timeout_with_guidance(contract_id, statuses)
    return wait()   # not all sub-agents reported yet, no timeout hit

  # Validate — a "complete" claim is not the same as valid data
  for d in required:
    if statuses[d] != "complete":
      continue
    evidence = load_evidence(contract.per_domain_evidence_ref[d])
    if is_empty_or_incomplete(evidence, expected_schema=d):
      log_state_transition(contract_id, d, "validation_failed")
      return surface_error_with_guidance(contract_id, { d: "incomplete_data" })

  evidence_bundle = collect_all_evidence(contract)
  recommendation = synthesize(evidence_bundle)     # evidence + recommendation, never a determination
  escalation = has_flags(contract, domain="policy_check")
  attribution = build_attribution_log(evidence_bundle)   # sub-agent, fact, timestamp

  store_recommendation(contract_id, recommendation, escalation, attribution)
  log_state_transition(contract_id, "insights", "complete")
  return present_to_officer(recommendation, escalation, request_final_approval=True)
```

---

## 4. Sample End-to-End Transcript

> **Officer:** Can I get a Citizen 360 on case BC-88213?

> **Citizen 360 Genie → Intent Agent (internal):** parsing request...

> **Genie:** Sure — a couple of quick things first: is this an eligibility
> review, an appeal, or a routine status check? And should I look at the full
> case history, or just the last 90 days?

> **Officer:** Eligibility review, full history please.

> **Genie:** Got it. Here's the plan for case BC-88213 (citizen ID CZ-40217):
> - Pull case history and prior officer notes
> - Retrieve and classify submitted evidence documents
> - Pull current payment status
> - Check eligibility against standard rules
> - Pull prior correspondence
>
> Proceed?

> **Officer:** Yes.

*(Contract `CT-9931` persisted, `plan_approval_status = approved`. Case IQ,
Document IQ, Payment IQ, and Communication IQ fan out in parallel; Policy IQ
waits on all three to complete.)*

> **Genie:** Working on it — checking case history, documents, payments, and
> prior correspondence now.

*(State table: `case_history=complete`, `document_verification=complete`,
`payment_status=complete`, `communication_history=complete`. Policy IQ fires,
evaluates rules, flags one item: reported income is within 4% of the standard
threshold — outside the auto-clear band. `policy_check=complete`, flag recorded.
Insights Agent validates all four domains have non-empty evidence, consolidates.)*

> **Genie:** Here's the Citizen 360 for BC-88213:
>
> **Recommendation:** Case is broadly consistent with continued eligibility —
> case history shows no adverse events, submitted documents (income statement,
> dated [x]) are complete, payments are up to date, and prior correspondence
> shows no outstanding commitments.
>
> **⚠ Escalation flag:** Reported income sits within 4% of the standard
> eligibility threshold — outside the range this Genie can auto-clear. This
> needs a supervisor's judgment call before proceeding.
>
> **Evidence:**
> - Case history — Case IQ Agent, retrieved 14:02
> - Income statement — Document IQ Agent, retrieved 14:02
> - Payment ledger — Payment IQ Agent, retrieved 14:03
> - Correspondence log — Communication IQ Agent, retrieved 14:03
> - Threshold check — Policy IQ Agent, retrieved 14:04 (flagged)
>
> Do you approve this recommendation to proceed to supervisor review? (Nothing
> writes back to the case system until you do.)

> **Officer:** Approved, routing to my supervisor.

*(`final_approval_status = approved`, `escalation_flag = true` — case routed to
human supervisor queue; no write-back performed autonomously, consistent with
v1's recommend-only posture.)*

---

## 5. Observability Spec

**Layer 1 — Full conversation trace**
Every officer message and every Citizen 360 Genie response, keyed by
`conversation_id`, retained for audit.

**Layer 2 — Action/skill lineage per message**
Which sub-agents were invoked for a given officer message, in what order,
parallel vs. sequential, and their individual status (`pending` → `in_progress`
→ `complete`/`skipped`/`error`) — sourced directly from the contract's
`per_domain_status` map, not re-derived.

**Layer 3 — Payload-level detail**
Exact input/output passed to and from each sub-agent (the evidence reference,
not necessarily the raw sensitive payload — payload contents viewable only
through the source system's own audit trail, per the PII-minimization rule
above), plus every `log_state_transition` entry: domain, timestamp, status,
outcome.

**Rollup dashboard**
- Conversation volume (Citizen 360 requests per day/week)
- Response time (plan-approval to final-recommendation latency, and per-domain
  latency to spot the slowest sub-agent)
- Skill-usage heatmap — which sub-agent is invoked most, to surface the real
  bottleneck/value driver
- **Escalation rate** — % of contracts where `escalation_flag = true`, broken
  out by which domain raised the flag (in v1, always Policy IQ; this becomes
  more informative once other domains can also flag in later iterations)
- Full attribution trace availability — % of consolidated recommendations with
  complete evidence attribution (should be 100%; anything less indicates a
  validation gap in the Insights Agent)

*(v2 note: once `decision_mode` is introduced, this dashboard gains an
autonomous-vs-escalated branch-rate metric — out of scope for this v1 pass.)*
