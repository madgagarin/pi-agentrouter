# @madgagarin/pi-agentrouter

[![npm version](https://img.shields.io/npm/v/@madgagarin/pi-agentrouter.svg?color=blue)](https://www.npmjs.com/package/@madgagarin/pi-agentrouter)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Pi Plugin](https://img.shields.io/badge/Pi-Extension-purple.svg)](https://pi.dev)

Pi Coding Agent extension for [AgentRouter](https://agentrouter.org) (including built-in switching to the official mirror `ps.air-outer.com` via `/agentrouter mirror`). Adds support for GPT-6.2 Sol, DeepSeek V4.1 Flash, Gemini 4 Carbon, and Gemini 4 Neon with in-flight WAF recovery, prompt caching optimization, and live quota monitoring.

---

## Why this extension exists

If you configure AgentRouter as a generic OpenAI or Anthropic endpoint in Pi, you will run into several recurring issues:

1. **Gateway content filters lock up sessions:** AgentRouter's upstream gateway blocks requests containing binary output (such as reading a `.so` or compiled file), unsupported languages (gateway allows `CN / EN / FR / DE / RU`), or certain keywords with `400 content-blocked` or `500 sensitive words detected`. Because Pi sends previous conversation turns with each request, that error stays in context and every subsequent retry fails. **This extension catches the error, redacts the problematic output from in-memory history, and retries cleanly.**
2. **Prompt caching errors & extra costs:** Standard Anthropic caching headers (`cache_control`) trigger `400 Bad Request` on non-Anthropic endpoints, and changing prompt prefixes invalidates DeepSeek caches. **This extension enforces prefix stability so DeepSeek V4.1 Flash, GPT-6.2 Sol, and Gemini 4 maintain ~85–95% cache hit rates without throwing 400s.**
3. **Reasoning mode mismatches & cluster errors:** DeepSeek, Claude, Gemini, and OpenAI Responses API use fundamentally different schemas for thinking traces. Sending raw thinking payloads or re-sending Azure-encrypted reasoning items (`rs_...`) across AgentRouter's multi-node pool causes `400 Decryption Failure`, `400 Cross-Resource Access`, or `422` validation errors, while AgentRouter's OpenAI streaming proxy drops Gemini responses. **This extension normalizes thinking schemas, routes `gpt-6.2-sol` through `/v1/responses`, routes `gemini-4-*` through native Gemini `/v1beta` (`google-generative-ai`), and strips node-bound ciphertext so multi-turn chats run smoothly across any gateway node.**
4. **Sudden 402/403 quota & group errors:** When a model's pool quota is exhausted or your token lacks access to a model, the API returns `402` or `403`. **The extension prompts to switch to an available fallback model (such as `gpt-6.2-sol` or `deepseek-v4.1-flash`) or stop.**
5. **Subagent & TPM rate limits (429):** Running concurrent subagents or sending heavy multi-turn context can trip AgentRouter's per-minute token limits. **The extension handles backoff and shows a 60s countdown prompt to retry, switch to a fallback model, or stop.**
6. **Mid-stream connection drops:** When upstream clusters drop connection on heavy contexts (`Unknown error (no error details in response)` / `The operation timed out`), Pi loses the turn. **The extension cleans up the failed turn, offers an interactive 30s auto-retry prompt, and auto-switches to a fallback model after 3 consecutive drops.**
7. **Client UA blocking (401 Unauthorized Client):** AgentRouter blocks unrecognized client headers with `401 unauthorized client detected`. **The extension rewrites User-Agent to whitelisted `pi (...)` / `pi-coding-agent` signatures and auto-retries if an anti-bot check triggers.**

---

## Free credits & referral bonus

AgentRouter is completely free to use and does not accept paid top-ups. Compute is distributed via signup bonuses and daily logins:

- **Up to $250 in welcome credits:** New accounts receive a starting balance from the platform, plus an extra **+$50.00** bonus when registering through [this referral link](https://agentrouter.org/register?aff=34dc) (or enter code `34dc`). You can also register directly at [agentrouter.org](https://agentrouter.org).
- **GitHub / Linux.do account requirement:** To prevent bot abuse, AgentRouter strictly requires an eligible **GitHub account older than 1 year (365+ days)** or Linux.do OAuth for registration.
- **$25 daily login bonus:** You get an extra $25 credit every day upon logging in. If you stay logged in from yesterday, log out and back in once to collect it.
- **Account groups (`default`, `core`, `probation`):** Standard keys start in `default` (`gpt-6.2-sol`, `deepseek-v4.1-flash`). Active coding accounts promoted to `core` also unlock `gemini-4-carbon` and `gemini-4-neon`. Non-coding usage or unsupported clients may be placed in `probation` (2x rate multiplier).
- **Backup mirror:** If `agentrouter.org` is unreachable, run `/agentrouter mirror` to switch between `https://agentrouter.org` and the official mirror `https://ps.air-outer.com` (or specify a custom URL).

👉 **[Register directly](https://agentrouter.org)** or **[Register with +$50 bonus](https://agentrouter.org/register?aff=34dc)**

---

## Quick Start

### 1. Get an API key

Sign in with an eligible GitHub account (> 1 year old) at [agentrouter.org](https://agentrouter.org) (or use [this link with +$50 bonus](https://agentrouter.org/register?aff=34dc)). In the dashboard, go to **Tokens**, click **Add Token**, select your models, and copy your `sk-...` key.

### 2. Install the extension

```bash
pi install npm:@madgagarin/pi-agentrouter
```

### 3. Set your key in Pi chat

```text
/agentrouter key sk-your-agentrouter-key
```

Or export it in your shell profile:

```bash
export AGENTROUTER_API_KEY="sk-your-agentrouter-key"
```

---

## Models & Pricing

Rates are pulled dynamically from the gateway API ($2.00 / 1M tokens base unit):

| Model | Provider | Context | Output | Reasoning | Input / 1M | Output / 1M | Groups | Endpoint |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `gpt-6.2-sol` | `agentrouter` | 1.05M | 128K | Yes | $12.00 | $60.00 | `default+` | `/v1/responses` |
| `deepseek-v4.1-flash` | `agentrouter` | 1M | 64K | Yes | $8.00 | $32.00 | `default+` | `/v1/chat/completions` |
| `gemini-4-carbon` | `agentrouter` | 1M | 64K | Yes | $4.00 | $20.00 | `core, svip` | `/v1beta` (`google-generative-ai`) |
| `gemini-4-neon` | `agentrouter` | 1M | 64K | Yes | $4.00 | $20.00 | `core, svip` | `/v1beta` (`google-generative-ai`) |

All models are registered under the unified **`agentrouter`** provider with per-model API and endpoint routing (`gpt-6.2-sol` via `/v1/responses`, `deepseek-v4.1-flash` via `/v1/chat/completions`, and `gemini-4-carbon` / `gemini-4-neon` via native Gemini `/v1beta`). Models in `core, svip` require your account to be in the `core` or `svip` group and enabled on your token in the dashboard. Use `/agentrouter check` to verify which models are active for your key.

> **Upgrading from v2.x:** v3.0.0 unifies `agentrouter-openai`, `agentrouter-clode`, and `agentrouter-gemini` into a single `agentrouter` provider and automatically migrates/cleans `settings.json`, `auth.json`, `models.json`, and `.agentrouter-models-cache.json` on startup. If legacy model warnings appear once on the first launch after `pi update`, restart Pi once for a clean list. Manually authored `~/.pi/agent/agents/*.md` files should be updated to use the `agentrouter/<model>` prefix.

---

## In-Chat Commands

| Command | Description |
| :--- | :--- |
| `/agentrouter` | Show active model, gateway origin, fallback model, extension ordering, and pacing delay. |
| `/agentrouter check` | Probe live model status (🟢 Ready, ⏳ 402 Exhausted, 🔑 Not in token) and show monthly spend. |
| `/agentrouter pricing` | Display current pricing table from the gateway. |
| `/agentrouter sync [--all]` | Add flagship models (or `--all` active models including Gemini 4) to `enabledModels` in `settings.json`. |
| `/agentrouter mirror [default\|ps\|<url>]` | Toggle between `https://agentrouter.org` and `https://ps.air-outer.com` (or set a custom gateway URL). |
| `/agentrouter fallback <model\|auto>` | Set preferred fallback model for 402/403/429/stream-crash recovery, or reset to `auto`. |
| `/agentrouter key <key>` | Save API key to configuration. |
| `/agentrouter pacing <ms>` | Set delay between requests (default: `3500` ms). |
| `/agentrouter fix-order` | Ensure extension loads before `pi-cache-optimizer` in `settings.json`. |
| `/compact` | Compact session history with stripped reasoning traces and file dumps. |

---

## Keybindings

| Shortcut | Action |
| :--- | :--- |
| `Ctrl + P` | Cycle to next enabled model (`gpt-6.2-sol` ➔ `deepseek-v4.1-flash`; `gemini-4-*` also selectable via `Ctrl + L`) |
| `Shift + Ctrl + P` | Cycle to previous model |
| `Shift + Tab` | Change reasoning depth (`off` ➔ `minimal` ➔ `low` ➔ `medium` ➔ `high` ➔ `xhigh`) |
| `Ctrl + T` | Toggle reasoning visibility |
| `Ctrl + L` | Fuzzy-search model picker |

---

## Recommended `settings.json`

Add this to `~/.pi/agent/settings.json` for quick model switching (standard `default` accounts use `gpt-6.2-sol` and `deepseek-v4.1-flash`; `core`/`svip` accounts can also add `gemini-4-carbon` and `gemini-4-neon` or select them via `Ctrl + L`):

```json
{
  "defaultProvider": "agentrouter",
  "defaultModel": "gpt-6.2-sol",
  "defaultThinkingLevel": "low",
  "enabledModels": [
    "agentrouter/gpt-6.2-sol",
    "agentrouter/deepseek-v4.1-flash"
  ]
}
```

---

## FAQ

#### How does error recovery and rate limiting work?
The extension intercepts requests at the transport level. If the gateway returns a temporary error:
- **Rate limits & TPM backoff (429 / Token Rate Limit):** Uses progressive exponential backoff with full jitter (`4s * 1.6^attempt + jitter`). Spanning up to 60s+ across attempts ensures Azure's rolling 60-second token bucket has time to refill naturally.
- **Node affinity & prompt cache migration:** When a backend node fails or hits rate limits, sticky affinity is broken and cleanly versioned (`prompt_cache_key-vN`, `session_id-rlN`), smoothly migrating the session to a healthy node to keep prompt caching warm on subsequent turns.
- **Decryption & Cross-Resource errors:** Strips node-bound ciphertext, Azure internal IDs (`rs_...`, `msg_...`), and dead `previous_response_id` links, preventing multi-instance cluster errors.
- **SSE Stream Inspection:** Intercepts mid-stream failures (like `event: response.done status:failed`) before they can crash Pi's stream parser.
- **WAF content blocks & poison redaction:** Strips binary dumps and performs non-destructive in-flight redaction of blocked output while preserving tool arguments.
- Diagnostic events are logged to `~/.pi/agent/.agentrouter-debug.log`.

#### Why does prompt caching matter?
DeepSeek heavily discounts cached input tokens compared to uncached ones. Because this extension prevents dynamic prompt rewrites and ensures prefix determinism, multi-turn coding sessions routinely achieve 90–95%+ cache hit rates, saving substantial token budget over long runs.

#### How do quotas, groups, and `/agentrouter check` work?
AgentRouter dynamically assigns accounts to groups (`default`, `core`, `svip`, or `probation` with a 2x multiplier) and rotates available channels. Running `/agentrouter check` sends lightweight live health probes to all active models in parallel without triggering fallback modals, displaying Ready (🟢 200 OK), Exhausted (⏳ 402), or Not Added to Token (🔑 403), along with your monthly spend in USD.

#### How do free credits and daily check-ins work?
AgentRouter is free and does not accept paid top-ups. Compute is distributed via welcome bonuses and daily rewards:
- **Welcome Bonus:** Eligible new accounts receive starting credits. Using the [optional referral link](https://agentrouter.org/register?aff=34dc) grants an extra **+$50.00** starting bonus *(Note: Registration requires a **GitHub account older than 1 year** or Linux.do OAuth).*
- **Daily Login Check-In:** The platform uses automatic login check-in (`登录签到`), granting **$25.00** per day upon logging in. If you remain logged in from the previous day, log out and back in to trigger the daily check-in (*"签到成功，新增额度已到账"*).

#### What prompts appear when a model is unavailable or drops connection?
1. **Mid-stream connection drop:** Shows a prompt with a 30s countdown:
   - `⏳ Keep <model> (continue now)` — resumes on the current model.
   - `🔀 Switch to <fallback>` — switches to an available fallback model from `/api/pricing` and resumes.
   - `⏹️ Stop` — halts generation.
   *If no option is selected within 30s, it auto-retries on the current model. After 3 consecutive drops, it auto-switches to the fallback model.*
2. **Rate Limit (429):** 60s countdown prompt to retry immediately, switch to a fallback model, or stop. Auto-retries when the 60s timer expires.
3. **Quota / Access Error (402 / 403):** Prompts to switch to an available fallback model or stop.

#### Why does it rewrite the User-Agent?
AgentRouter returns `401 unauthorized client detected` for `pi/<version>` headers. The extension rewrites outgoing User-Agent headers on `fetch` to whitelisted formats (`pi (...)` / `pi-coding-agent`), preserves all auth and custom headers, clones request bodies so retries don't fail, and auto-retries if a 401 occurs.

#### How do I install or develop the extension locally?
To run directly from a local git clone:
```bash
pi install /path/to/pi-agentrouter
```
Pi loads the local directory directly from the resolved path without copying, so any edits to `index.ts` take effect immediately.

#### Does pacing slow down other providers?
No. Request pacing is isolated per provider via dedicated lock files and applied exclusively to requests routed to AgentRouter (`agentrouter.org` / `ps.air-outer.com`). Direct provider connections (Google Gemini, Anthropic, local Ollama) run without pacing delays.

#### Using custom subagents (`pi-subagents`)
AgentRouter validates requests against the `pi-code` signature. If you define custom subagents in `~/.pi/agent/agents/*.md`, use the unified `agentrouter/<model>` prefix and set `systemPromptMode: append` in their frontmatter.

---

## License

MIT © [madgagarin](https://github.com/madgagarin)
