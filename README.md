# Customer Service Agent

[![CI](https://github.com/magicyao2028-pixel/customer-service-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/magicyao2028-pixel/customer-service-agent/actions/workflows/ci.yml)
[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-blue.svg)](LICENSE)

> 中文介绍：这是一个面向中小企业客服转型的离线 Agent 工作流原型。它对客户工单进行敏感信息脱敏、问题分类、政策检索、优先级与时限判断，并生成带政策引用的回复草稿和人工交接包。安全事件和明确升级信号必须转交人工；没有匹配政策时主动停止，而不是编造答案。公开版使用合成工单和政策，不连接真实客服平台、不调用付费 API，也不声称已经替代人工客服。

**Live prototype:** https://magicyao2028-pixel.github.io/customer-service-agent/

## Project context

This portfolio edition documents an AI application and Agent-product practice explored in the business context of **Changsha Shiju Trading Co., Ltd.** It shows how customer-service operations can become a controlled, reviewable workflow rather than a generic chatbot. All public tickets and policies are synthetic.

## Business problem

Small support teams receive order, delivery, refund and safety questions across chat, email and marketplace channels. Triage quality varies, policy evidence is often missing, sensitive data may be copied into notes, and urgent cases can be delayed. This prototype demonstrates one bounded workflow that:

- validates and sanitizes a ticket before classification;
- removes email, payment-card and password text from downstream output;
- matches the request to an approved local policy;
- resolves policy versions by effective date, review deadline and explicit supersession;
- abstains when the best categories conflict or no single current policy can be selected;
- tracks explicit conversation states and requests a missing order ID for at most two turns;
- attaches required evidence, resolution steps, owner and SLA;
- escalates critical or explicitly triggered cases to a human;
- abstains when no policy supports a response;
- creates a response draft that still requires human approval.
- captures attributable, provenance-labeled reviewer feedback without retaining raw sensitive text;
- replays only explicitly accepted feedback as deterministic cases while preserving policy, privacy and handoff gates.
- optionally produces a dependency-free local vector classification hint for side-by-side review; the keyword baseline remains authoritative.
- reports the hint's score margin and recommends human review for low-confidence, narrow-margin or unknown messages.
- exports a bounded replay-review report with next actions for passed, failed and excluded feedback without retaining raw customer messages.
- evaluates five supported redaction types with a seven-case synthetic fixture whose report never stores source messages or sensitive values;
- exposes one clean trial command and a fourteen-claim machine-readable evidence index for reviewer verification;
- re-triages every processed clarification reply before requesting an order ID or enforcing the turn limit, so supported urgent signals are not delayed.

## What this repository demonstrates

| Capability | Evidence |
| --- | --- |
| AI product requirements | [PRD](docs/PRD.md), users, requirements, boundaries and release gate |
| Agent workflow | Explicit state transitions, bounded clarification, policy retrieval and handoff |
| Grounded customer service | Effective dates, review deadlines, supersession chains, exact citations and response ownership |
| Safety and privacy | Sensitive-data redaction, critical escalation and no-policy abstention |
| Engineering evidence | Typed Python package, deterministic 5/5 behavior fixture in both classification modes, 2/2 feedback replay and 7/7 privacy fixture |
| Product experience | Zero-cost [browser prototype](site/) showing triage and handoff states |
| Feedback loop | Provenance, disposition, sanitized case fingerprint, replay checks and excluded pending feedback |
| Trial readiness | [15–20 minute offline trial](docs/TRIAL_GUIDE.md), fourteen evidence claims and governed external screening |
| Conversation guardrails | [Four synthetic reply regressions](data/conversation_guardrail_cases.json), per-session retriage/no-send receipt and required Trial gates |

## Core workflow

```mermaid
flowchart LR
    T[Incoming ticket] --> V[Validate and redact]
    V --> C[Classify issue]
    C --> P{One current policy resolved?}
    P -->|No: missing, stale or conflict| H[Abstain and hand to support lead]
    P -->|Yes| R[Retrieve policy, version and SLA]
    R --> E{Critical or escalation signal?}
    E -->|Yes| D[Duty owner handoff]
    E -->|No| Q[Routine support queue]
    D --> A[Human-approved reply]
    Q --> A
```

The implementation is deterministic and keyword-based. It is an Agent workflow because it coordinates validation, privacy, policy retrieval and handoff tools; it is not presented as an LLM or a production conversational AI system.

## Quick start

Requirements: Python 3.10 or later. No third-party runtime dependency is required.

Current Python release: v1.2.0. Every accepted clarification reply is sanitized and evaluated again before the order-ID/turn-limit gate. A supported safety incident or explicit escalation signal therefore takes priority, including on the last allowed turn. Normal clarification still stops after at most two turns, and every customer reply requires human approval. `conversation_guardrail_receipt` exposes actual evaluation/retriage counts and zero-send/privacy controls. This is an offline routing decision, not an actual incident notification or ticketing action. The static browser sample is unchanged and does not implement the new Python retriage receipt.

```bash
python -m pip install -e .
service-agent data/sample_ticket.json --analysis-date 2026-08-12 --output output/triage_result.json
service-conversation data/sample_conversation.json --analysis-date 2026-08-12 --output output/conversation_result.json
service-agent-eval
service-agent-eval --classification-mode local_vector
service-feedback-replay data/support_policies.json data/reviewer_feedback.json \
  --json-output examples/feedback_replay_report.json \
  --markdown-output examples/feedback_replay_report.md
service-redaction-eval
service-agent-trial
python -m unittest discover -s tests -v
```

To run without installation:

```bash
PYTHONPATH=src python -m customer_service_agent.cli data/sample_ticket.json
```

To view the static prototype locally:

```bash
python -m http.server 8000 --directory site
```

Then visit `http://localhost:8000`.

## Sample output

The synthetic damaged-product ticket resolves to `POL-RET-001`, while the prior `POL-RET-000` version is exposed as superseded. The output includes version evidence, required photo evidence, a 240-minute service target, a response draft and an owner. See [`examples/sample_triage_result.json`](examples/sample_triage_result.json) and the [policy-resolution design](docs/POLICY_RESOLUTION.md).

The bounded conversation example starts without an order ID, enters `needs_clarification`, receives the structured ID on turn one and then moves to `triaged`. See [`examples/sample_conversation_result.json`](examples/sample_conversation_result.json).

The public fixture covers damaged products, delivery delays, safety incidents, refunds and unsupported requests. Its 5/5 result is regression evidence for those engineered cases, not a production accuracy estimate. See the [evaluation report](examples/evaluation_report.md).

The [reviewer-feedback fixture](data/reviewer_feedback.json) contains two explicitly accepted synthetic cases and one pending automation suggestion. The accepted cases replay urgent routing and policy-conflict blocking; the pending suggestion is recorded but cannot change policy or behavior. The [replay report](examples/feedback_replay_report.md) shows 2/2 checks passing, an email redaction, human-approval checks and a deterministic sanitized-ticket fingerprint. It is workflow evidence, not real customer feedback.

The [redaction-quality fixture](data/redaction_quality_cases.json) covers email, Luhn-valid payment card, password, phone and access-token patterns plus a safe order identifier. Its report stores only case IDs and detection labels. This demonstrates exact regression behavior, not real-world precision, recall or full DLP coverage.

The optional `local_vector` mode is a deterministic, dependency-free character/token n-gram hint intended for review and comparison. It is not a pretrained model, does not call a remote provider, and cannot override privacy redaction, policy freshness, abstention or human handoff. The evaluation report compares it with the keyword baseline on the same five synthetic cases.

## Honest boundaries

- English keyword matching is not semantic understanding; the optional local vector mode is also only a bounded hint, not a semantic model.
- Five synthetic policy records across four categories do not represent a complete service knowledge base.
- Response drafts are not sent automatically and require human approval.
- Redaction covers selected common patterns, not every form of personal information.
- Conversation state is in memory only; there is no database, authentication, queue, integration or production deployment.
- No claim is made about reduced handling time, customer satisfaction or classification accuracy.

## Documentation

- [Product requirements](docs/PRD.md)
- [Business workflow](docs/BUSINESS_FLOW.md)
- [System architecture](docs/ARCHITECTURE.md)
- [Evaluation plan](docs/EVALUATION.md)
- [Security and governance](docs/SECURITY.md)
- [Maintenance plan](docs/MAINTENANCE_PLAN.md)
- [Trial guide](docs/TRIAL_GUIDE.md)
- [Current handoff](HANDOFF.md)
- [Changelog](CHANGELOG.md)

## Roadmap

- v0.1: grounded triage, redaction, policy citations, escalation, abstention and static demo;
- v0.2: explicit multi-turn conversation state and a two-turn clarification limit;
- v0.3: policy-conflict, freshness and supersession handling;
- v0.4: governed reviewer-feedback capture and deterministic replay;
- v0.5: redaction-quality evaluation and trial-readiness evidence;
- v0.6: optional dependency-free local vector classification hint and side-by-side comparison behind the deterministic safety boundary;
- v0.7: score-margin review recommendations for low-confidence or unknown hints;
- v0.8–v1.1: bounded review export/history, owner follow-up and sanitized queue aging;
- v1.2 (current): reply-by-reply retriage before clarification limits, with zero-send receipts and required Trial regressions;
- future, separately approved: controlled private pilot with authenticated support users.

## License

This project uses the [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE). It permits commercial use subject to the exclusions in Section 2, including Anthropic and its affiliates. Redistributors must preserve the required notices and exclusions. Third-party materials retain their own licenses.
