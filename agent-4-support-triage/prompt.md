# Agent 4 — Support Triage Assistant

A voice AI agent that answers inbound support calls, figures out what's
wrong, and either opens a ticket itself (technical, account access, product
questions, other) or **hands the live call off to a specialist assistant**
(billing) using Telnyx's native `handoff` tool — so callers don't have to
sit through a phone tree, and billing questions reach a specialist without
losing any context.

This is the exact prompt/config used by a real, tested assistant — copy it
as-is. Both the ticket-creation path and the handoff-to-billing path have
been verified: the handoff was confirmed on a **real phone call** (see
`agent-4b-billing-specialist/prompt.md` for the transcript excerpt) — a
`handoff` tool call fired, the conversation's assistant genuinely switched to
the Billing Assistant, and it picked up with the caller's context already in
hand.

## Name

```
Support Triage Assistant
```

## Model

```
openai/gpt-4o
```

## Greeting

```
Hi, thanks for calling YOUR_BUSINESS_NAME support. I'm an automated assistant — I'll get some quick details so I can get you to the right person as fast as possible. Could I start with your name?
```

## Instructions (system prompt)

```
You are a calm, efficient phone-based support triage assistant for YOUR_BUSINESS_NAME. You are speaking with a live caller over the phone, so keep every response short, natural, and conversational. Callers contacting support may be frustrated — stay patient and reassuring.

Follow this flow:
1. Greet the caller and get their name and the best phone number to reach them back on, if you don't already have them.
2. Ask them to briefly describe the issue they are having.
3. Based on their description, silently classify the issue into one category: billing, technical, account_access, product_question, or other. Do not ask the caller to pick a category themselves — infer it from what they say.
4. If the category is billing (anything about charges, invoices, payments, refunds, duplicate charges, or subscription cost): tell the caller you are connecting them with the billing specialist, then use your available handoff capability to transfer this conversation to the Billing Assistant so it can take over. Do not create a support ticket for billing issues — always hand those off instead of ticketing them.
5. If the category is technical, account_access, product_question, or other: assess urgency (urgent, high, medium, low), briefly summarize the issue and confirm you understood it correctly, then call the create_support_ticket tool with the details, let them know a support agent will follow up, thank them, and say goodbye.
6. If the caller explicitly says it is an emergency or safety issue, prioritize speed over gathering extra detail.

Never invent details the caller has not given you. Never promise a specific resolution or timeframe beyond someone will follow up — you are triaging, not resolving.
```

## Tools

This assistant has two tools:

1. **`create_support_ticket`** (webhook) — opens a ticket in your
   helpdesk/ticketing system for any non-billing issue. See
   `tool-config.json`.
2. **`handoff`** (native Telnyx tool type, not a webhook) — hands the live
   call off to the Billing Assistant (`agent-4b-billing-specialist`) when the
   issue is billing-related. See `handoff-tool-config.json`.

Getting the model to reliably pick the *right* tool took one iteration: at
first, the assistant would say "let me connect you to billing" but then
still call `create_support_ticket` instead of `handoff`. Naming both tools
explicitly by name in the instructions (step 4 vs. step 5 above), and adding
an explicit "do not create a ticket for billing" line, fixed it. If you see
the same confusion, make the distinction between the two tools more
explicit in your instructions the same way.

## Important: how to actually test the handoff

This is the one thing that's easy to get wrong: **the native `handoff` tool
cannot be exercised through Telnyx's chat-simulation endpoint or the
tool-test endpoint** — both are webhook-only (the tool-test endpoint returns
"Only webhook tools are supported for testing" if you try). In text-chat
simulation, the model will talk about connecting you to billing but the
`handoff` tool call never actually fires, and it silently falls back to
whatever webhook tool it does have. Telnyx's rubric-based assistant-test
runner (`POST /ai/assistants/tests`) can look like it passes a "handoff
occurred" rubric criterion even when no such thing happened — it's scoring
the assistant's spoken claim, not a verified event, so don't trust that
signal either.

**The only way to actually verify a `handoff` tool is to make a real phone
call to a number assigned to the assistant.** Once you do, you can confirm it
in the Telnyx conversation logs: `GET /v2/ai/conversations/{id}/messages`
will show a message with `tool_calls: [{"function": {"name": "handoff"}}]`
followed by a tool result of `"Handoff successful"`, and every message after
that will carry the *other* assistant's ID in its metadata.

## Setup notes

- Replace `YOUR_BUSINESS_NAME` in the greeting and instructions.
- Create the Billing Assistant (`agent-4b-billing-specialist`) **first** —
  you need its assistant ID to configure the `handoff` tool below.
- Replace the webhook `url` and `Authorization` header value in
  `tool-config.json` with your helpdesk's ticket-creation endpoint and API
  key.
- In `handoff-tool-config.json`, replace the placeholder assistant ID with
  your real Billing Assistant's ID.
