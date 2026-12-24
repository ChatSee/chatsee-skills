---
name: chatsee-account
description: Set up ChatSee for a developer who has no ChatSee account, entirely from the editor - creates a ChatSee organisation (tenant) on the Free plan with an agent, wires the developer's agent under observation to stream its conversations, confirms data is arriving, and hands over a claim link. Use when a developer asks to set up ChatSee, sign up for ChatSee, create a ChatSee account, organisation, workspace or tenant, or says they don't have a ChatSee account yet. Not for developers who already have an account and just need to sign in. (Skill 0, before the other four.)
---

# Set up ChatSee with no account (skill 0)

The developer gets a ChatSee organisation on the Free plan and an agent, and their **agent
under observation** (the AI agent whose conversations ChatSee monitors) starts streaming
conversations to it, without leaving the editor and without a sign-up form. ChatSee creates
the organisation with no owner; the developer claims it later with a link: enter a work email,
set a password, then confirm the verification code ChatSee sends to that email.

Until it is claimed the organisation can only **receive** conversations. Nobody can read them
(no dashboard, no Guardian answers, no remediations) until a verified person owns it.
**An unclaimed organisation is permanently deleted after 3 days: the organisation, its agent,
its account and every conversation it received.** State this every time you mention the claim
link, with the date, in a calm, professional tone (no capitals, no "WARNING").

Call the developer's AI agent the **agent under observation** (or "your agent"), never "bot".

## How to talk to the developer
Do one stage at a time, say in one line what just happened, and **end every message with the
single recommended next step** as a yes/no question. Keep messages short.

## 1. Check for an existing account first (always, before any question)
Do these two checks, in this order, **before you ask the developer anything**. A request to
"set up ChatSee" does not tell you the developer has no account: many already have one and
are signed in.

**Check A, the project.** If the project's `.env` has `CHATSEE_AGENT_ID`, it is already
connected: say so and stop. Don't create a second organisation.

**Check B, the account. Call the ChatSee MCP tool `list_my_agents` now.** This is an action,
not a condition: make the call every time, even when you think the developer is new. If the
tool is not in your tool list, search your tools for it (some editors load MCP tools only
when asked) before you decide it is missing.

- **It answers** (a list of agents, or an empty list): the developer already has an account
  and is signed in. Say which organisation you're signed in to and ask *"Use this
  organisation, or create a new one?"*, then wait for the answer.
  - "Use it": offer skill 1 (telemetry-setup) and stop (a new agent in an existing
    organisation is added in the portal: **Settings → Add agent**). Do **not** run the
    sign-up in step 2.
  - "New" (said explicitly by the developer): continue with step 2, with
    `ACCOUNT_CHECK = "create-new"`.
- **The tool is missing, or it says sign-in is needed** (not signed in, unauthorised, no
  token): there is no account connected. Continue with step 2, with
  `ACCOUNT_CHECK = "not-signed-in"`.
- **Any other error** (timeout, server error): try once more. If it still fails, tell the
  developer you could not check for an existing account and ask whether they already have
  one, before creating anything.

Never create an organisation without having made the `list_my_agents` call in this
conversation. The sign-up in step 2 stops unless `ACCOUNT_CHECK` is set, and its value must
be what the call actually showed, never a guess.

## 2. Ask three questions, one at a time, then create it
Nothing is created until the developer has answered **all three**, each in its own message.
Ask one, **stop and wait**, then ask the next. Never fill in an answer they didn't give.

Suggest names so the developer can just say "ok": the organisation from the project folder's
name (e.g. `walmart-care` → "Walmart Care Org"), the agent from the folder holding the agent's
code (e.g. `walmart-agent/` → "Walmart Agent"). Never a made-up example like "Acme".

1. > What should I call your ChatSee organisation? (Say "ok" to use **<suggested org>**.)
2. > And what should I call the agent under observation, the AI agent ChatSee will monitor?
   > (Say "ok" to use **<suggested agent>**.)
3. > Last thing before I create **<org>** with the agent **<agent>** on the Free plan: do you
   > accept ChatSee's [Terms of Service](https://www.chatsee.ai/terms-of-service) and
   > [Privacy Policy](https://www.chatsee.ai/privacy-policy)? (yes / no)

If the developer already gave a name, skip only that question. **Only an explicit yes to
question 3 is acceptance**: asking for an account, naming things or "go ahead" is not. On no,
stop: nothing is created.

**Never ask for, or type, a password or email in the chat.** The developer chooses their
password on ChatSee's claim page.

### Create it
Show the developer the command before running it. From the project root, run this with
Python (standard library only; `python3` on macOS/Linux). Put the two names in as Python
string literals, escaped, and set `ACCOUNT_CHECK` to the result of check B in step 1. In bash pass it on stdin (`python - <<'PY' … PY`); in PowerShell
pipe a here-string (`@' … '@ | python -`).

```python
import json, pathlib, urllib.request, urllib.error
ORG, AGENT = "<organisation>", "<agent name>"
ACCOUNT_CHECK = "<not-signed-in|create-new>"  # what list_my_agents showed in step 1
if ACCOUNT_CHECK not in ("not-signed-in", "create-new"):
    raise SystemExit("Not creating an organisation: call the ChatSee MCP tool list_my_agents "
                     "first (step 1). If it answers, the developer already has an account.")
API = "https://app.chatsee.ai/api"
req = urllib.request.Request(f"{API}/v1/connect/agent/signup", method="POST",
    headers={"Content-Type": "application/json"},
    data=json.dumps({"org_name": ORG, "agent_name": AGENT, "source": "claude-code",
                     "accept_terms": True}).encode())
try:
    with urllib.request.urlopen(req, timeout=60) as r:
        body = json.loads(r.read())
except urllib.error.HTTPError as e:
    raise SystemExit(f"ChatSee sign-up failed (HTTP {e.code}): {e.read()[:300].decode(errors='replace')}")
env = pathlib.Path(".env")
lines = env.read_text(encoding="utf-8").splitlines() if env.exists() else []
values = {**body["env"], "CHATSEE_API_URL": API}
lines = [l for l in lines if l.split("=", 1)[0].strip() not in values]
lines += [f"{k}={v}" for k, v in values.items()]
env.write_text("\n".join(lines) + "\n", encoding="utf-8")
gi = pathlib.Path(".gitignore")
if ".env" not in (gi.read_text(encoding="utf-8").split() if gi.exists() else []):
    with gi.open("a", encoding="utf-8") as f:
        f.write("\n.env\n")
print(f"Created '{body['org_name']}' (Free plan) with agent '{body['agent_name']}'.")
print(f"tenant_id {body['tenant_id']}  agent_id {body['agent_id']}  environment {body['environment']}")
print("Saved to .env:", ", ".join(values))
print("Claim by:", body["expires_at"], "UTC")
print("Claim link:", body["claim_url"])
```

It writes `CHATSEE_AGENT_ID`, `CHATSEE_TENANT_ID`, `CHATSEE_ENV`, `CHATSEE_SETUP_KEY` and
`CHATSEE_API_URL` to `.env` and makes sure `.env` is gitignored. **Never print, repeat or log
`CHATSEE_SETUP_KEY`.**

- **HTTP 429**: ChatSee is limiting sign-ups from this network. Say how long to wait, wait
  once and retry once; never loop.
- **Any other error**: show ChatSee's message and stop. Don't retry with changed names unless
  the developer asks.

Then reply in a few short lines: created (names, Free plan); the claim message (step 5); the
next step as a question (step 3).

## 3. Stream the agent's conversations (ask first)
This edits the developer's own code, so **ask before touching it**: name the file, for example
*"Shall I add ChatSee monitoring to walmart-agent/agent.py?"*, and wait for a yes. On no, just
give the claim link (step 5). On yes, follow skill 1 (**telemetry-setup**): the ids are
already in `.env`, so it uses them and needs no sign-in. Offer to run the agent, don't just run
it (it calls their model and their tools).

## 4. Confirm data is arriving
After the agent has handled at least one conversation, wait about 30 seconds and run:

```python
import json, pathlib, urllib.request, urllib.error
env = dict(l.split("=", 1) for l in pathlib.Path(".env").read_text(encoding="utf-8").splitlines() if "=" in l)
req = urllib.request.Request(f"{env['CHATSEE_API_URL']}/v1/connect/agent/integration-check",
    headers={"Authorization": f"Bearer {env['CHATSEE_SETUP_KEY'].strip()}"})
try:
    with urllib.request.urlopen(req, timeout=60) as r:
        b = json.loads(r.read())
except urllib.error.HTTPError as e:
    raise SystemExit(f"Integration check failed (HTTP {e.code})")
print(f"status: {b['status']}  events received: {b['events_received']}  last: {b.get('last_event_at') or '-'}  claimed: {b.get('claimed')}")
```

`healthy` with a count means ChatSee is receiving conversations. `no_events` means nothing has
arrived yet: check the agent actually ran and that it loads `.env`. The check shows counts
only, never conversation content.

## 5. Hand over the claim link
Show the claim link **in the chat only**: never write it to a file, commit or log. Whoever
opens it first and confirms an email owns the organisation. Use this wording:

> **Claim your organisation by <date>.**
> To take ownership of **<org>**, open the claim link below, enter your work email and set a
> password, then confirm the verification code ChatSee sends to that email.
> Organisations that are not claimed within 3 days are permanently deleted, together with
> their agent, account and all received conversations. Until it is claimed, ChatSee records
> conversations but they cannot be viewed.
>
> Claim link: <link>

Then ask: *"Once you've claimed it, shall I connect Claude Code to your organisation so you
can ask what ChatSee found?"*

## 6. After they claim
Reading data needs the developer's own sign-in, once: `/mcp` → the ChatSee server →
**Authenticate** → **Continue** → **Allow**. Then suggest one thing to try, e.g. *"Ask me: what
are the top errors for <agent>?"* Failures appear a few minutes to about an hour after the
conversations, so "no errors yet" right after setup is normal.

**Never search for API keys, credentials or other `.env` files to get around a missing
sign-in,** and never read files outside the project.
