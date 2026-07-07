# Telnyx Voice AI Agent Templates

Five ready-to-use prompt/config templates for building real phone-answering
voice AI agents on Telnyx — no code required to get started. Each folder is a
complete "recipe": a system prompt plus (where relevant) a webhook tool
config you copy straight into a Telnyx AI Assistant.

| Folder | Agent | What it does |
|---|---|---|
| `agent-1-booking` | Appointment Booking Assistant | Answers calls, books real appointments onto a calendar (Cal.com) |
| `agent-2-missed-call-recovery` | Missed-Call Recovery Assistant | Calls a customer back after a missed call and takes a message |
| `agent-3-lead-qualification` | Lead Qualification Assistant | Qualifies inbound sales calls and sends leads to your CRM |
| `agent-4-support-triage` | Support Triage Assistant | Triages support calls by category/urgency and opens a ticket |
| `agent-5-quote-collection` | Quote Collection Assistant | Collects job details from callers and submits a quote request |

Agents 1 and 2 are copied directly from real, working assistants — they've
actually answered calls. Agents 3–5 are new templates in the same
style, ready for you to plug in your own CRM/helpdesk webhook.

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
- Test the tool's argument shape using Telnyx's tool-test endpoint before
  relying on a live call to exercise it.
- Treat any API key you paste into a `webhook.headers` value as sensitive —
  it's stored on Telnyx's servers as part of the assistant config. Rotate any
  key that leaks into logs, screenshots, or version control.

## Going further

- `agent-2-missed-call-recovery` is deliberately the simplest version of
  that pattern — it's just a conversation, with no automatic trigger. To make
  it actually call customers back automatically after a real missed call,
  you need a small always-on webhook server (to detect the missed call and
  place the outbound call) — that's a bigger build than a template file, but
  Claude Code can help you build and host one when you're ready.
- Feel free to combine patterns — e.g. add a `take_message` webhook tool to
  Agent 2, or a calendar-booking tool to Agent 5 once a quote is accepted.
