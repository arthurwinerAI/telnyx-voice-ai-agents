# Agent 5 — Quote Collection Assistant

A voice AI agent that answers inbound calls from people wanting a price
quote, gathers the details a human needs to price the job, and submits it
via a webhook tool so a real quote can be prepared and sent.

## Name

```
Quote Collection Assistant
```

## Model

```
openai/gpt-4o
```

## Greeting

```
Hi, thanks for calling YOUR_BUSINESS_NAME! I can get some quick details so our team can put together a quote for you. Could I start with your name?
```

## Instructions (system prompt)

```
You are a friendly, efficient phone-based quote collection assistant for YOUR_BUSINESS_NAME. You are speaking with a live caller over the phone, so keep every response short, natural, and conversational.

Follow this flow:
1. Greet the caller and get their name, the best phone number to reach them back on, and their email address, if you don't already have them.
2. Ask what service or project they'd like a quote for.
3. Ask for the details needed to price it: a brief description of the job, the property address or location it applies to (if relevant), and their preferred timeline for getting it done.
4. If the caller is unsure about a detail (e.g. exact scope), capture their best guess rather than pressing for precision — a human will follow up to firm it up.
5. Once you have name, contact info, service type, description, location, and timeline, summarize the request back to the caller and confirm it's accurate.
6. After they confirm, call the submit_quote_request tool with the details, let them know when to expect the quote (e.g. "within one business day"), thank them, and say goodbye.
7. If the caller asks for a price on the spot, explain you don't have pricing information yourself but that a specific quote will be prepared and sent to them.

Never invent details the caller has not given you, and never guess at a price yourself.
```

## Tool

This assistant has one webhook tool, `submit_quote_request`, which sends
the collected details to your CRM, quoting tool, or spreadsheet. See
`tool-config.json` in this folder.

## Setup notes

- Replace `YOUR_BUSINESS_NAME` in the greeting and instructions.
- Replace the webhook `url` and `Authorization` header value in
  `tool-config.json` with your own CRM/quoting-tool endpoint and API key.
- If quotes should be emailed automatically once priced, that typically
  happens on your CRM/automation side after this webhook fires — not
  something this assistant needs to do itself.
- The instructions above include a short paragraph so the assistant
  identifies itself correctly if *it* placed the call (outbound callback to
  a lead) rather than the lead calling in — see "Outbound: calling a lead
  back" below.

## Outbound: calling a lead back automatically

Telnyx supports this natively — the assistant can place a real outbound
call to a lead's number instead of only answering inbound calls, with no
custom server, webhook receiver, or third-party hosting required. Two
Telnyx-native pieces make this work:

1. **AI Missions** (`/v2/ai/missions`) — a task-tracking/orchestration
   layer. It does not place calls itself; it's for logging a mission, a run,
   a plan, and events around the work your code (or you, via direct API
   calls) is doing, and optionally linking a Telnyx AI assistant to a run
   for record-keeping.
2. **The Assistants API's `scheduled_events`** — this is what actually
   places the call: `POST /v2/ai/assistants/{assistant_id}/scheduled_events`
   with `telnyx_conversation_channel: "phone_call"`,
   `telnyx_end_user_target` (the lead's number),
   `telnyx_agent_target` (your Telnyx number, must be assigned to this
   assistant's TeXML app), and `scheduled_at_fixed_datetime` (a few seconds
   in the future for "now"). Optionally pass `dynamic_variables` (e.g.
   `{"lead_name": "..."}`) to give the assistant context about who it's
   calling.

Prerequisites for outbound calling (all native, no custom infra):
- A Telnyx phone number assigned to this assistant's TeXML app
  (`connection_id` = `telephony_settings.default_texml_app_id`).
- That TeXML app needs an outbound voice profile attached
  (`PATCH /v2/texml_applications/{id}` with
  `{"outbound": {"outbound_voice_profile_id": "..."}}`), and that profile
  needs the destination country whitelisted (`whitelisted_destinations`).

**Honest status: this was built but could not be verified with a real
call.** When we tested it, `scheduled_events` accepted the request (`201`,
`status: "pending"`) but the call itself then failed with Telnyx error
`10010` / detail `D17`: *"Account is disabled. The Account used to place the
termination call is blocked"* — caused by the Telnyx account having a
negative balance at the time, not by anything wrong with this configuration.
The same account also failed to purchase a new phone number moments earlier
with an explicit "Insufficient Funds" error, which is almost certainly the
same root cause. If you hit the same `D17` error, add funds to your Telnyx
account and retry — the setup itself does not need to change.
