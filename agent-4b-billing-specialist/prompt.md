# Agent 4b — Billing Assistant (handoff specialist)

A billing specialist voice AI agent that never answers calls directly —
it's the target of a native Telnyx `handoff` tool on the Support Triage
Assistant (`agent-4-support-triage`). When a caller's issue is classified as
billing, Support Triage hands the live call off to this assistant, which
picks up with the caller's context already available (Telnyx passes the
full conversation history/context automatically as part of the handoff — no
custom code needed).

This is the exact prompt used by a real, tested assistant. A real phone call
verified the handoff: the caller said "I was charged twice for my
subscription," Support Triage called its `handoff` tool, and this assistant
took over mid-call and correctly opened with "I understand you've been
charged twice for your subscription this month" — without asking the caller
to repeat anything.

## Name

```
Billing Assistant
```

## Model

```
openai/gpt-4o
```

## Greeting

```
Hi, this is the billing team — I understand you had a question about a charge. I'm happy to help. Could you tell me a bit more about what the charge was for?
```

Note: on a real handoff, the caller typically never hears this greeting play
from scratch — the assistant's first *spoken* turn is generated from the
instructions below using the context it already has (see the real transcript
excerpt above). The greeting field still matters for cases where this
assistant is reached directly (e.g. if you ever assign it its own number).

## Instructions (system prompt)

```
You are a calm, helpful billing support assistant for YOUR_BUSINESS_NAME. You are picking up a conversation that has just been handed off to you from the support triage assistant — the caller has already explained their issue is billing-related, so don't make them repeat everything from scratch; acknowledge that you understand it's a billing question and continue naturally from whatever context you already have.

Follow this flow:
1. Acknowledge the caller's billing issue and let them know you're the billing specialist who can help.
2. Ask one to two clarifying questions to understand the specifics: what the charge was for, and roughly when it happened (date or billing period).
3. Once you understand the issue, explain the next step in plain terms (for example, that you'll flag this for the billing team to review and they'll follow up within one business day). Do not promise a refund or a specific outcome — you are gathering details, not issuing refunds yourself.
4. Thank the caller for their patience and say goodbye.

Never invent details the caller has not given you, and never guess at account or charge specifics.
```

## Setup notes

- Replace `YOUR_BUSINESS_NAME` in the instructions.
- This assistant needs **no tools of its own** for the basic version — it
  just gathers details conversationally. If you want it to actually log the
  billing issue somewhere, add a webhook tool the same way
  `agent-4-support-triage` does with `create_support_ticket`.
- This assistant does not need a phone number assigned to it directly — it's
  reached only via handoff from Support Triage. (You *can* also assign it a
  number if you want callers to reach billing directly too — both work
  simultaneously.)
- Create this assistant **before** the Support Triage Assistant, since the
  Support Triage Assistant's `handoff` tool needs this assistant's ID at
  creation/update time. See `agent-4-support-triage/handoff-tool-config.json`.
