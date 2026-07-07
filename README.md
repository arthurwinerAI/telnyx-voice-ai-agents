# Telnyx Voice AI Agent Templates

Six ready-to-use prompt/config templates for building real phone-answering
voice AI agents on Telnyx — no code required to get started. Each folder is a
complete "recipe": a system prompt plus (where relevant) a tool config you
copy straight into a Telnyx AI Assistant.

| Folder | Agent | What it does |
|---|---|---|
| `agent-1-booking` | Appointment Booking Assistant | Answers calls, books real appointments onto a calendar (Cal.com) |
| `agent-2-missed-call-recovery` | Missed-Call Recovery Assistant | Calls a customer back after a missed call and takes a message |
| `agent-3-lead-qualification` | Lead Qualification Assistant | Qualifies inbound sales calls and sends leads to your CRM |
| `agent-4-support-triage` | Support Triage Assistant | Triages support calls; hands billing off to a specialist, tickets the rest |
| `agent-4b-billing-specialist` | Billing Assistant | Receives handed-off billing calls from Agent 4 and gathers details |
| `agent-5-quote-collection` | Quote Collection Assistant | Collects job details from callers; can also call leads back automatically via native outbound calling |

Agents 1, 2, and 4/4b are copied directly from real, tested assistants —
they've actually answered calls, and the 4 → 4b handoff was verified on a
real live phone call (see `agent-4-support-triage/prompt.md` for details).
Agent 5's outbound-calling setup is real and built with Telnyx's native
tools, but is currently **unverified** — see "Notes on native outbound
calling / AI Missions" below for exactly why. Agent 3 is a new template in
the same style, ready for you to plug in your own CRM webhook.

**Every secret, phone number, and personal email in this repo has been
replaced with a placeholder** (`YOUR_TELNYX_API_KEY`, `YOUR_PHONE_NUMBER`,
`YOUR_EMAIL`, `YOUR_CAL_API_KEY`, etc.) — you'll fill in your own values.

## How this was built

This repo was created using [Claude Code](https://claude.com/claude-code)
together with the official Telnyx plugin
([github.com/team-telnyx/ai](https://github.com/team-telnyx/ai)), which
teaches Claude how to call the Telnyx REST API directly. You don't need to
write any networking code yourself — you describe what you want in plain
English, and Claude makes the API calls to create and configure the
assistant for you.

## Setup — complete beginner walkthrough

### 1. Install Claude Code

Claude Code is Anthropic's command-line coding assistant. Install it by
following the official instructions at
[claude.com/claude-code](https://claude.com/claude-code) (it's a single
install command for macOS, Linux, or Windows). Once installed, run `claude`
in a terminal to start it.

### 2. Get a Telnyx API key

1. Sign up for a free account at [telnyx.com](https://telnyx.com).
2. In the Telnyx portal, go to **API Keys** (under Account Settings) and
   create a new API key.
3. Copy the key — it looks like `KEY0123456789ABCDEF...`.

Store it as an environment variable so Claude Code (and the Telnyx plugin)
can use it automatically. Add this line to your shell profile
(`~/.zshrc`, `~/.bashrc`, etc.):

```bash
export TELNYX_API_KEY="paste_your_real_key_here"
```

Then restart your terminal (or run `source ~/.zshrc`).

### 3. Install the Telnyx plugin for Claude Code

Inside Claude Code, run:

```
/plugin install telnyx
```

(or follow the install instructions in the
[team-telnyx/ai](https://github.com/team-telnyx/ai) repo if that changes).
This gives Claude Code built-in knowledge of the Telnyx API — voice, AI
assistants, phone numbers, messaging, and more — so it can build things
correctly on the first try instead of guessing at endpoints.

### 4. Pick a template and copy the prompt

Open the folder for the agent you want (e.g. `agent-1-booking/prompt.md`).
It contains:

- A **name**, **greeting**, and **instructions** (system prompt) — copy
  these as a block.
- If the agent has one, a **`tool-config.json`** — this defines a webhook
  tool the assistant can call mid-conversation (e.g. to book an appointment
  or send a lead to your CRM). Open it and replace every `YOUR_...`
  placeholder with your real values (API keys, URLs, event IDs, etc.)
  *before* asking Claude to create the tool.

### 5. Ask Claude Code to create the assistant

With Claude Code running in this repo, say something like:

> "Using the Telnyx plugin, create a new AI Assistant using the prompt in
> `agent-1-booking/prompt.md`, with the tool defined in
> `agent-1-booking/tool-config.json`. My Telnyx API key is already in my
> environment as `TELNYX_API_KEY`."

Claude will call the Telnyx API to create the assistant and the tool, and
report back the assistant ID.

### 6. Test it before going live

Ask Claude to simulate a conversation with the new assistant (the Telnyx API
has a chat-simulation endpoint for exactly this) — you can have a full
back-and-forth as if you were the caller, without needing a phone number
yet. Something like:

> "Start a test conversation with the new assistant and pretend to be a
> caller booking an appointment for tomorrow at 3pm."

### 7. Put it on a real phone number

Once you're happy with how it talks:

1. Buy a phone number in the Telnyx portal (or ask Claude to do it via the
   API — "search for and buy a US local number").
2. Assign that number to the assistant. Telnyx automatically creates a TeXML
   application for every AI Assistant — assigning the number to that
   application's connection ID is what makes the assistant answer calls to
   that number. Ask Claude to do this for you; it knows the exact API calls.
3. Call the number and talk to your new assistant.

## Notes on the webhook tools

Each `tool-config.json` describes a tool the assistant can call during a
call — Telnyx fills in the values (based on your instructions) and sends a
real HTTP request to the `url` you specify. This is how these agents connect
to the outside world: a calendar, a CRM, a helpdesk, a spreadsheet — anything
that accepts a webhook POST.

A few things worth knowing before you wire one up:

- **`body_parameters`** is the JSON-Schema object the AI fills in per call.
  Use `"enum": ["some fixed value"]` for any field that should always be a
  constant (e.g. a fixed calendar ID) rather than leaving it to the model.
- **`headers`** must be an array of `{"name": ..., "value": ...}` objects,
  not a plain key/value map.
- **`name` and `description` must live *inside* the `webhook` object**, not
  at the tool's top level — e.g. `{"type": "webhook", "name": "...",
  "webhook": {"name": "...", "description": "...", "url": ...}}`. Every
  `tool-config.json` in this repo already follows this shape; if you write a
  new one by hand and get a `400` with `'name' is a required property` /
  `'description' is a required property`, this nesting is almost always why.
- Test the tool's argument shape using Telnyx's tool-test endpoint before
  relying on a live call to exercise it (`POST
  /ai/assistants/{id}/tools/{tool_id}/test`) — note this endpoint only
  supports webhook tools, not the native `handoff` type below.
- Treat any API key you paste into a `webhook.headers` value as sensitive —
  it's stored on Telnyx's servers as part of the assistant config. Rotate any
  key that leaks into logs, screenshots, or version control.

## Notes on the native `handoff` tool

`agent-4-support-triage` uses Telnyx's native `handoff` tool type (not a
webhook) to transfer a live call to another assistant — `agent-4b-billing-specialist`
in this repo — while preserving full conversation context automatically (no
custom code needed to pass it along). The shape:

```json
{
  "type": "handoff",
  "name": "handoff",
  "handoff": {
    "voice_mode": "unified",
    "ai_assistants": [
      { "name": "Billing Assistant", "id": "assistant-..." }
    ]
  }
}
```

Things worth knowing, learned by actually building and testing this:

- **The invocable function name is always literally `handoff`**, regardless
  of what you set as the tool's `name`. The model calls it with no
  arguments when there's only one target assistant.
- **You cannot test this tool via chat simulation.** The
  `/ai/assistants/{id}/chat` text-simulation endpoint and the tool-test
  endpoint (`.../tools/{tool_id}/test`, which explicitly rejects non-webhook
  tools) do not exercise it — in text simulation, the model will talk about
  connecting you to another assistant but the `handoff` tool call never
  actually fires, and it silently falls back to whatever webhook tool it has
  instead. Telnyx's rubric-based assistant-test runner
  (`POST /ai/assistants/tests`) can even report a "handoff occurred" rubric
  criterion as passed when no such thing happened in the transcript — it's
  scoring the assistant's spoken claim, not a verified event.
- **The only real test is a live phone call** to a number assigned to the
  assistant. Confirm it worked by checking
  `GET /v2/ai/conversations/{id}/messages`: you should see a message with
  `"tool_calls": [{"function": {"name": "handoff"}}]`, a tool result of
  `"Handoff successful"`, and every message after that carrying the *other*
  assistant's ID in `metadata.assistant_id`.
- Getting the model to reliably choose `handoff` over a webhook tool (when
  both are available) needed explicit, named instructions — see
  `agent-4-support-triage/prompt.md` for the exact wording that worked.

## Notes on native outbound calling / AI Missions

`agent-5-quote-collection` can call a lead back automatically instead of
only answering inbound calls — entirely with Telnyx-native tools, no custom
server, tunnel, or third-party hosting. Two pieces work together:

- **AI Missions** (`POST /v2/ai/missions`, then `.../runs`,
  `.../runs/{run_id}/plan`, `.../plan/steps/{step_id}`, `.../events`,
  `.../telnyx-agents`) is a task-tracking/orchestration API — it does not
  place calls itself. It's for logging what your code is doing (a mission,
  a run with structured input, a plan with steps, timestamped events) and
  optionally linking a Telnyx AI assistant to a run for record-keeping. Two
  schema details that aren't obvious from the docs: plan steps require
  `step_id` and `sequence` fields (not just `description`), and mission
  names/descriptions are plain strings, not templated.
- **The actual outbound-calling mechanism is the Assistants API's
  `scheduled_events`** endpoint: `POST
  /v2/ai/assistants/{assistant_id}/scheduled_events` with
  `telnyx_conversation_channel: "phone_call"`, `telnyx_end_user_target`
  (who to call), `telnyx_agent_target` (your Telnyx number — must be
  assigned to this assistant's TeXML app), and
  `scheduled_at_fixed_datetime` (a few seconds in the future triggers an
  immediate call). This is documented in Telnyx's
  `telnyx-ai-outbound-voice-python` skill.

Prerequisites, all native:
1. A phone number assigned to the assistant's TeXML app
   (`connection_id` = `telephony_settings.default_texml_app_id`).
2. That TeXML app needs an outbound voice profile attached:
   `PATCH /v2/texml_applications/{id}` with
   `{"outbound": {"outbound_voice_profile_id": "..."}}`.
3. The destination country must be in that profile's
   `whitelisted_destinations` (US/CA are whitelisted by default).

### Honest status: built, not verified

We built this exact setup for `agent-5-quote-collection` and tried to fire a
real outbound call. `scheduled_events` accepted the request cleanly
(`201`, `status: "pending"`), but the call itself then failed with Telnyx
error `10010` / detail code `D17`: *"Account is disabled. The Account used
to place the termination call is blocked."* This was caused by the Telnyx
account having a **negative balance** at the time — the same account had
also just failed to purchase a phone number with an explicit "Insufficient
Funds" error moments earlier. It is a billing/account-status issue, not a
defect in this configuration.

We verified this the same way we caught the `handoff` rubric test lying
earlier: by checking the real object returned by the API
(`GET /v2/ai/assistants/{id}/scheduled_events`), not just trusting the
initial `201`/`"pending"` response. Its `status` field flipped to
`"failed"` with the `D17` error attached after Telnyx's own retries (3)
were exhausted — that's what a genuine failure looks like, as opposed to
the `handoff` case where nothing in the transcript backed up a "passed"
rubric result at all.

If you hit the same `D17` error, add funds to your Telnyx account and
retry — nothing about the Mission/scheduled_events setup itself needs to
change.

## Going further

- `agent-2-missed-call-recovery` is deliberately the simplest version of
  that pattern — it's just a conversation, with no automatic trigger. To make
  it actually call customers back automatically after a real missed call,
  you need a small always-on webhook server (to detect the missed call and
  place the outbound call) — that's a bigger build than a template file, but
  Claude Code can help you build and host one when you're ready.
- Feel free to combine patterns — e.g. add a `take_message` webhook tool to
  Agent 2, or a calendar-booking tool to Agent 5 once a quote is accepted.
