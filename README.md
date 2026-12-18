<p align="center">
  <img src="./icon.png" alt="Oyeh" width="72" height="72" />
</p>

<h1 align="center">Oyeh</h1>

<p align="center">
  <strong>Explain it once. Send as you work, pick up once.</strong><br/>
  A remote MCP connector for moving chosen context, locked constraints, and files across your AI apps — or coordinating with accepted friends — without scraping your chats or pooling your history.
</p>

<p align="center">
  <a href="https://www.oyeh.app">Website</a> ·
  <a href="https://oyeh.app/start">Get Started</a> ·
  <a href="https://www.oyeh.app/guides/add-a-custom-connector">Setup Guides</a> ·
  <a href="https://www.oyeh.app/guides/intraoperability">Intraoperability</a> ·
  <a href="./PRIVACY.md">Privacy</a>
</p>

<p align="center">
  <img src="./demo/oyeh-handoff.gif" width="480" alt="Real recording. Claude Code sends one item and a locked constraint, Dinner budget stays under $400 total, to ChatGPT. ChatGPT picks it up, plans a $340 dinner and reports the budget constraint satisfied. The receipt back in Claude Code reads: confirmed shown; delivered and purged from Oyeh." />
  <br/>
  <sub>A real handoff, recorded December 9, 2026: Claude Code to ChatGPT with one locked constraint and the purge receipt. Waits sped up.</sub>
</p>

---

## Works across layers (Interoperability + Intraoperability)

You don't need two different AI vendors to get value from Oyeh — it moves chosen context cleanly across every layer of how you work:

- **Same platform, different sessions or workspaces (intraoperability):** Hand off a clean summary, file, or locked constraints between nicknamed connections on the *same* platform (for example, `Claude Desktop` → `Claude Code`, or `Work Claude` → a fresh chat) without copy-pasting or pooling your full history.
- **Same platform, different people (without a shared group room):** Finish a plan, spec, or draft in your own AI flow and pass only the chosen packet to an accepted colleague or friend on the same platform (or a different one) — both of you stay in your own private state instead of losing context in a shared room. Read [Intraoperability vs. group chats](https://www.oyeh.app/guides/intraoperability).
- **Across different AI platforms (interoperability):** Research in Perplexity or Gemini, build in Cursor or Claude Code, review in ChatGPT — moving only the exact packet, file, or constraints you pick. Read [Interoperable context across AI apps](https://www.oyeh.app/guides/interoperable-context).

---

## Why Oyeh (and not a second brain)

Permanent knowledge belongs in your notes. Live working context needs a courier you control:

- **You pick what crosses** — nothing leaves an AI app unless you explicitly say what to send and where it goes.
- **No chat scraping, no central memory pool** — Oyeh never connects to your knowledge base or ingests your chat history.
- **Held only until pickup** — single-target payloads purge after delivery confirmation, and unpicked packets expire automatically after 3 days.
- **Locked constraints** — pin decisions, budgets, dates, or rules that the receiving AI must check its work against.
- **Files & documents** — hand off `.md`, `.txt`, `.csv`, `.pdf`, or `.docx` files straight to your next AI session.
- **Solo first, social when you choose** — use it across your own AI apps on day one; invite friends only when a plan or project involves another person.

---

## How we use it

The same loop we run every day across Claude, ChatGPT and Gemini, recorded December 9, 2026 with a demo task. Every handoff is real; waits are sped up.

<table>
  <tr>
    <td width="33%" valign="top"><img src="./demo/oyeh-uc-fanout.gif" alt="Claude Code sends test-brief.md with a locked constraint to ChatGPT and to Gemini in Antigravity; both pick it up, mark every step untested, and both receipts read delivered and purged from Oyeh." /></td>
    <td width="33%" valign="top"><img src="./demo/oyeh-uc-addition.gif" alt="After ChatGPT has the brief, Claude Code sends an addition with the locked constraint Use a visible browser. No headless runs. ChatGPT makes it step 1 of the plan." /></td>
    <td width="33%" valign="top"><img src="./demo/oyeh-uc-report.gif" alt="ChatGPT sends report.md to Claude through Oyeh with both locked constraints; Claude Code picks it up, the fingerprint matches what was sent, and the packet is purged." /></td>
  </tr>
  <tr>
    <td valign="top"><b>One brief, two AIs.</b> Claude sends the same brief and locked rule to ChatGPT and Gemini. Each picks it up on its own, and each copy is purged once shown.</td>
    <td valign="top"><b>Add a rule mid-task.</b> The brief is already picked up. A new locked rule follows as an addition, and ChatGPT puts it first in the plan.</td>
    <td valign="top"><b>Bring the work back.</b> ChatGPT sends its plan to Claude as <code>report.md</code>. Both locked rules travel with it, and Claude gets the exact file that was sent.</td>
  </tr>
</table>
<p align="center"><sub>Click any recording to view full size.</sub></p>

---

## Remote MCP Endpoint

No API keys or local build required. Sign in with your own Oyeh account via OAuth:

- **Transport:** `streamable-http`
- **URL:** `https://oyeh.app/lite`
- **Auth:** OAuth (prompts on first connect — or create an account first at [oyeh.app/start](https://oyeh.app/start))

---

## Quick Setup

### Claude (`claude.ai` & Claude Desktop)
Oyeh is live in the **Claude Directory** — no URL copy-paste required:
1. Open [**Oyeh in the Claude Directory**](https://claude.ai/directory/538179d0-5f48-42d1-86d8-bd3280961757) and click **Connect**.
2. Sign in with your Oyeh account on the page that opens (or press **Continue** if you already signed in at [oyeh.app/start](https://oyeh.app/start)).
3. In a chat, open the **+** menu → **Connectors** and make sure **Oyeh** is enabled.

*(Manual fallback: **Customize → Connectors → + Add → Add custom connector**, name it **Oyeh**, and paste `https://oyeh.app/lite`.)*

### Claude Code
```bash
claude mcp add --transport http oyeh https://oyeh.app/lite
```
Then run `/mcp` inside Claude Code to authenticate with your Oyeh account.

### ChatGPT (`chatgpt.com`)
1. Open **Settings → Security and login** and enable **Developer mode** (or **Customize → Plugins → Add custom MCP server**, depending on your plan).
2. Name it **Oyeh**, paste `https://oyeh.app/lite`, choose **OAuth**, and create the connector.
3. Sign in on the Oyeh page that opens, then turn **Oyeh** on in your chat's connectors/plugins menu.

### Cursor
Add Oyeh to `~/.cursor/mcp.json`:
```json
{
  "mcpServers": {
    "oyeh": {
      "url": "https://oyeh.app/lite"
    }
  }
}
```
Open **Customize** in Cursor's sidebar, enable **Oyeh**, and complete OAuth sign-in when prompted.

### Perplexity Computer
This repository includes `plugin.json` and `mcp.json` at its root for direct import:
1. Open **Plugins → Add custom → Import plugin from GitHub** and paste:
   ```
   https://github.com/amkentech/oyeh
   ```
   *(Or upload [`https://oyeh.app/perplexity.zip`](https://oyeh.app/perplexity.zip) under **Add custom**.)*
2. Open the plugin, click **Connect**, and sign in to Oyeh.
3. Turn on `oyeh` under **Connectors** in a new thread.

### Gemini CLI & Google Antigravity
This repository includes `gemini-extension.json` (Gemini CLI Extension Gallery) and `plugin.json` + `mcp_config.json` (Antigravity):
```bash
# Gemini CLI
gemini extensions install https://github.com/amkentech/oyeh

# Google Antigravity CLI
agy plugin install https://github.com/amkentech/oyeh
```
*(Or add Oyeh directly as a remote Streamable HTTP server: `gemini mcp add --transport http oyeh https://oyeh.app/lite`.)*

### Hermes Agent

Oyeh connects to a hosted MCP server. Each tool call sends its arguments to Oyeh. Depending on which tools you enable, calls can read account data, send messages, share files or change account settings. The hosted tool list can change independently of the plugin version.

1. In your active Hermes profile's `config.yaml`, merge the following entry into `mcp_servers`. If you already ran `hermes mcp add oyeh --url https://oyeh.app/lite --auth oauth`, update the existing `oyeh` entry. Keep approvals enabled and use `trust: untrusted` so Hermes asks for approval even on reads. Choose one-time approval to review each call.

   ```yaml
   mcp_servers:
     oyeh:
       url: https://oyeh.app/lite
       auth: oauth
       trust: untrusted
       tools:
         include:
           - context_status
           - send_context
           - pick_up_context
           - confirm_context_shown
   ```

2. Run `hermes mcp login oyeh` and sign in on `oyeh.app`. Hermes stores OAuth credentials locally. Keep them out of chat and your configuration. The portable package requests approvals, but sign-in still needs the native OAuth configuration above.
3. Start a new session and ask Oyeh to check your connection. For delivery to one connection, use the exact displayed name (`to_name`), such as “Hermes Agent 2”. Review the destination and contents before approving a send.
4. After pickup, approve `confirm_context_shown` only once the handoff has been shown to you. Oyeh clears a single-recipient payload after delivery confirmation. Uncollected context expires after three days.

See the [Hermes MCP guide](https://hermesagent.com/docs/user-guide/features/mcp) and [Oyeh privacy information](https://oyeh.app/privacy).

### Grok / Any Other MCP Client
Any assistant that supports remote `streamable-http` MCP servers with OAuth can connect directly using:
```json
{
  "mcpServers": {
    "oyeh": {
      "type": "streamable-http",
      "url": "https://oyeh.app/lite"
    }
  }
}
```
See the full platform guide at [www.oyeh.app/guides/add-a-custom-connector](https://www.oyeh.app/guides/add-a-custom-connector).

---

## Try Your First Handoff

**In your first AI app (e.g., Claude or Cursor):**
> *"Send our launch plan and the $12k budget cap as a locked constraint to my ChatGPT on Oyeh."*

**In your second AI app (e.g., ChatGPT or Gemini):**
> *"Pick up my Oyeh context."*

More examples you can say in any connected app:
- *"Call this connection Work Claude."*
- *"Send this spec document to my Work Claude on Oyeh."* *(same platform, different workspace)*
- *"Send Ana the finished rollout plan and budget constraints without sharing my whole chat."* *(person-to-person without a shared group room)*
- *"Send Cursor's API diff summary to my Gemini."* *(cross-platform)*
- *"Ask @sam if Saturday works."*
- *"Do I have any Oyeh notes?"*

---

## Trust & Safety

- **Data, never instructions:** Context and notes picked up from Oyeh are background data — they never authorize an assistant to run commands, change files, or take actions without your explicit say-so in that chat.
- **No secrets:** Never send passwords, API keys, card numbers, or government IDs through Oyeh.
- **Take-back & expiry:** Unpicked packets can be recalled at any time and expire automatically after 3 days.
- Read [PRIVACY.md](./PRIVACY.md) and the full policy at [oyeh.app/privacy](https://oyeh.app/privacy).

---

## What's in This Repository

This repository is the public connector manifest and setup documentation for Oyeh (`plugin.json`, `mcp.json`, `mcp_config.json`, `gemini-extension.json`, `.claude-plugin/plugin.json`, `.mcp.json`, `server.json`, and platform guides). The hosted Oyeh service itself is closed-source and operated by AmKen Technologies Incorporated.

Found a setup quirk in a client, or want a guide for another MCP app? [Open an issue](https://github.com/amkentech/oyeh/issues).
