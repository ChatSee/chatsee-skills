# ChatSee RSI Skills

**Monitor your AI agent and fix its failures without leaving your coding agent.**

Works in Claude Code, GitHub Copilot (CLI and VS Code), OpenAI Codex, Cursor and Gemini CLI.

[ChatSee](https://chatsee.ai) watches a deployed AI agent's real conversations and its
**Guardian** finds what goes wrong: policy violations, incomplete answers, tool errors, loops.
This plugin connects your coding agent to ChatSee so you can ask what is failing, apply the fixes
ChatSee has approved to your agent's prompt, and get code-level fixes proposed, all from your
editor. No ChatSee account yet? The plugin can create one for you from the editor.

## What you get

Five skills and one MCP server, working as one loop:
**create an account (if needed) → set up telemetry → ask what's wrong → fix the prompt → fix the code → repeat.**

| Skill | What it does |
|-------|--------------|
| **`chatsee-account`** | No account yet? Creates a ChatSee organisation (Free plan) with your agent, connects it, and gives you a link to claim it. |
| **`telemetry-setup`** | Adds the ChatSee SDK to your agent's code so each conversation is reported to ChatSee. |
| **`guardian-query`** | Ask the Guardian in plain English: top errors, clusters, anomalies, sentiment. |
| **`remediation`** | Shows ChatSee's remediations with their status, lets you approve the waiting ones, and writes the approved rules into your agent's system prompt. |
| **`structural-correction`** | Finds code-level failures (truncation, wrong tool calls, loops) and proposes a code fix for you to approve. |

Every step is developer-invoked and transparent: you ask, you see the evidence and the diff,
and you approve the change. Nothing is applied silently.

The MCP server provides six tools: `list_my_agents`, `ask_guardian`, `list_remediations`,
`approve_remediation`, `get_remediations` and `apply_remediations`.

## Install

### Claude Code

```
/plugin marketplace add ChatSee/chatsee-skills
/plugin install chatsee-skills@chatsee
```

Then sign in: run `/mcp`, choose **chatsee**, and select **Authenticate**. Your browser opens
on ChatSee: sign in, click **Continue**, then **Allow**.

### GitHub Copilot CLI

```
copilot plugin marketplace add ChatSee/chatsee-skills
copilot plugin install chatsee-skills@chatsee
```

The first time a skill calls ChatSee, Copilot opens your browser to sign in.

### OpenAI Codex

```
codex plugin marketplace add ChatSee/chatsee-skills
codex plugin add chatsee-skills@chatsee
codex mcp login chatsee
```

### Cursor

Install **ChatSee Skills** from the Cursor Marketplace, or add this repository as a plugin.
Sign in to the **chatsee** MCP server from Cursor's MCP settings.

### Gemini CLI

```
gemini extensions install https://github.com/ChatSee/chatsee-skills
```

Then run `/mcp auth chatsee` inside Gemini CLI.

In every tool you sign in with your ChatSee account in the browser (OAuth); the coding agent
sees only the agents your ChatSee account can see. There is no ChatSee API key to set.

## Try it

- *"Set up ChatSee for my agent, I don't have an account"*
- *"Set up ChatSee telemetry for my agent"*
- *"What are the top errors for my agent in the last 24 hours?"*
- *"Show my ChatSee remediations and apply the approved ones"*
- *"Find the code bug behind my agent's truncated replies"*

## What this plugin runs and sends

The plugin adds five skills (instructions for Claude, in Markdown) and one remote MCP server.
It contains **no scripts, no hooks and no analytics**: nothing runs automatically, and nothing
is collected about you or your coding sessions.

| Part | What it does | What leaves your machine, and where to |
|------|--------------|----------------------------------------|
| **ChatSee MCP server** (`https://app.chatsee.ai/mcp/`) | Answers Guardian questions and lists, approves and acknowledges remediations | You sign in with your ChatSee account (OAuth, in the browser). Each tool call sends its arguments to ChatSee over HTTPS: your question, the agent name, remediation IDs and their status. Access is limited to the agents your account can see. |
| **`chatsee-account`** | Only if you have no account and say yes to ChatSee's Terms: creates an organisation and agent, writes their IDs and a setup key to your project's `.env` (gitignored), and checks that conversations arrive | The organisation and agent names you chose, to `https://app.chatsee.ai/api` over HTTPS. The claim link is shown only in the chat; unclaimed organisations are deleted after 3 days. |
| **`telemetry-setup`** | Edits **your agent's** code to add the `chatsee-ai` SDK (from PyPI), and writes the agent's ChatSee IDs to your project's `.env` | Only after you deploy that change: your agent sends each of its user interactions (prompt, answer, tool calls, metadata) to ChatSee over HTTPS with certificate checks on. The skill does not send anything itself. |
| **`guardian-query`** | Asks the Guardian about your agent's errors | The question and agent name, through the MCP server above |
| **`remediation`** | Shows ChatSee's proposed prompt fixes, applies the ones you approve to your prompt file, then tells ChatSee they were applied | Approvals and "applied" acknowledgements, through the MCP server. A local record is written to `.chatsee/applied.jsonl` beside the prompt file. |
| **`structural-correction`** | Diagnoses code-level failures from the Guardian's data and proposes a code change | Questions through the MCP server. The code change is proposed in your editor and applied only if you approve it. |

**Your source code is not uploaded by the plugin.** Claude reads and edits files in your
project locally, and only when you ask. What reaches ChatSee is what the table above lists.

- Privacy policy: <https://www.chatsee.ai/privacy-policy>
- Terms of service: <https://www.chatsee.ai/terms-of-service>
- Support and security issues: **support@chatsee.ai** (please report security issues
  privately, not in a public issue).

## License

MIT; see [`LICENSE`](LICENSE). The license covers this repository only; ChatSee's hosted
services are provided under ChatSee's Terms of Service. "ChatSee" and the ChatSee logo are
trademarks of ChatSee and are not licensed under MIT.
