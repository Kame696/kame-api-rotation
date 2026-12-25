<div align="center">

<img src="assets/kame-cover.png" alt="KAME: API key rotation for AI agents" width="220" />

# 🐢⚡ KAME: free API key rotation for AI agents. When one key hits its limit, another answers

### Give it several API keys and models. When one is refused or slow, it uses another, by itself.

[![Hermes port](https://img.shields.io/github/stars/Kame696/kame-api-rotation-for-hermes?label=Hermes%20port&style=social)](https://github.com/Kame696/kame-api-rotation-for-hermes)
[![Agent Zero port](https://img.shields.io/github/stars/Kame696/kame-api-rotation-for-agent-zero?label=Agent%20Zero%20port&style=social)](https://github.com/Kame696/kame-api-rotation-for-agent-zero)
[![Version](https://img.shields.io/badge/both_ports-1.9.1.7-blue.svg)](#pick)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](#license)

**Free · runs inside your agent · no proxy · no account · no telemetry**

**[I use Hermes →](https://github.com/Kame696/kame-api-rotation-for-hermes)** · **[I use Agent Zero →](https://github.com/Kame696/kame-api-rotation-for-agent-zero)**

</div>

---

| Today | With KAME |
|---|---|
| The agent stops on a rate limit (`429`, quota) | It moves to your next key |
| A slow or overloaded model leaves you waiting | Your next model is asked too; the first answer wins |
| One refusal, and you read error messages | It reads the error and decides: wait, another key, or another model |

<p align="center"><img src="assets/hermes-page.png" alt="KAME in Hermes: one ring per model, one slice per key, in the order the models are asked" width="90%" /></p>

<sub>The same page in both agents. Sample data: keys never appear on it.</sub>

**Is it for you?**

- ✅ Free keys that hit limits (on Gemini, each project has its own quota).
- ✅ One key that sometimes stalls: it gets a second try.
- ✅ Several providers: your model leads, your list follows.
- ➖ Not needed with one paid key that never hits a limit and no second model.

## 🆚 Plain rotation swaps keys. KAME learns from the errors

<p align="center"><img src="assets/kame-compare.png" alt="No rotation, plain round-robin and KAME, side by side. A key hits its limit: a healthy key answers and the other rests as long as the provider asks. Only one model ran out: the same key goes on with another model. The model is slow: KAME calls another model and the first to answer wins. Every key is at its limit: it waits for the first one back and goes on." width="75%" /></p>

<sub>The ten projects were read on 2026-12-24, their pages and a code search. "None found" is what that showed, not a proof that none exists. Seen one? Tell me and I will correct it.</sub>

<a id="agents"></a>
## 🤖 Made for you, and for your agent

Your agent is a user of KAME too:

- **It knows its own state.** Each message brings it one short line: how many keys are free, which models are overloaded, how long the last reply took. About 100 tokens, never a key; `KAME_NO_AGENT_LINE=1` turns it off.
- **It can look closer.** A read-only tool, `kame_state`, tells it which model gave each answer and which tools were used.
- **You can just ask:** "how are my keys?"

An agent that is setting this up for someone finds the short version in [`llms.txt`](llms.txt).

<a id="pick"></a>
## 🚪 Pick your agent

<table>
<tr>
<td width="50%" valign="top">

### 🅰️ Agent Zero

**[kame-api-rotation-for-agent-zero →](https://github.com/Kame696/kame-api-rotation-for-agent-zero)**

Open the **Plugin Hub** inside Agent Zero and search **KAME** — or unzip the
[latest release](https://github.com/Kame696/kame-api-rotation-for-agent-zero/releases/latest)
into `/a0/usr/plugins/`.

Then, in **Settings → Model Provider**, delete the key in your provider's **API key** field and put **all your keys there, separated by commas**: `key1,key2,key3`. No command needed.

</td>
<td width="50%" valign="top">

### 🅷 Hermes Agent (Nous Research)

**[kame-api-rotation-for-hermes →](https://github.com/Kame696/kame-api-rotation-for-hermes)**

In the Hermes app: **Capabilities → Plugins → API Rotation → Install**. Or on the command line:

```bash
hermes plugins install Kame696/kame-api-rotation-for-hermes/hermes-kame-api-rotation
hermes plugins enable hermes-kame-api-rotation
```

Restart Hermes once. Then, where your provider's key already is (the Hermes dashboard or `~/.hermes/.env`), delete it and put **all your keys in that one field, separated by commas**: `GOOGLE_API_KEY=key1,key2,key3`. No command needed.

</td>
</tr>
</table>

Both ports ship **1.9.1.7** and share one decision core (the same file in both), with one set of rules, defaults and timings.

## ⚡ Does it make a difference?

Measured on 2026-12-24 in slow hours of Google, on free Gemini keys, 12 chats a version, on one PC. Average wait for the model at each step:

| | KAME 1.9.1.5 | KAME 1.9.1.6 | Longest wait |
|---|---|---|---|
| Hermes | 39.0 s | **13.6 s** | 148 → 30 s |
| Agent Zero | 18.1 s | **8.9 s** | 221 → 31 s |

Every chat was answered. Part of the size is the minute each chat fell in, and in a calm hour the two versions were equal: the gain is in the slow hours.

## 🔬 How it works

```mermaid
flowchart TD
    A([🤖 Your agent asks for a reply]) --> B[🔑 Pick the healthiest key<br/>least loaded, not resting]
    B --> C{{📡 What happens?}}
    C -->|✅ first word in time| OK([✨ Reply shown<br/>with the model and the time])
    C -->|⏱ late| E[🏁 Ask your next model<br/>or another key too]
    E --> OK
    C -->|❌ 429| G[💤 Rest that key as long as the<br/>provider says, 1 hour at most]
    G -.->|next key| B
    C -->|❌ 503 or far too slow| I[🔀 Next model of your list]
    I --> J([🎯 Your model leads again<br/>when it answers well])

    style B fill:#10b981,color:#fff
    style OK fill:#10b981,color:#fff
    style E fill:#3b82f6,color:#fff
    style G fill:#f59e0b,color:#fff
    style I fill:#8b5cf6,color:#fff
    style J fill:#8b5cf6,color:#fff
```

<details>
<summary><b>🧩 Everything each port does</b></summary>

| | Agent Zero | Hermes |
|---|---|---|
| Healthiest key per call, next key at once on a failure | ✅ | ✅ |
| Provider's own retry timing; per-minute vs daily vs out of credit | ✅ | ✅ |
| 76 providers studied in their own documentation (837 error shapes) | ✅ | ✅ |
| Your fallback models: your main model leads while it answers well, then your list | ✅ KAME's own list | ✅ Hermes' list |
| One live status line in plain words; click the chip for your models and the last replies | ✅ in the Calling LLM line | ✅ above the message box |
| A late reply raced by the next model; the first to answer is shown | ✅ | ✅ |
| A busy or slow model skipped for a while, then tried first again | ✅ | ✅ |
| Backup key raced for a slow first word; keys asked together when quota runs dry | ✅ | ✅ |
| Continues an answer the provider cut mid-stream | ✅ | ✅ |
| Tells the agent whether retrying an error will help | ✅ | ✅ |
| A refusal no key can fix (a safety block) goes straight back; no key is rested for it | ✅ | ✅ |
| Your provider's prompt cache stays on; a model that refuses it is remembered | ✅ | ✅ Hermes' own |
| Your agent knows its keys: one line with each message and the read-only tool `kame_state` | ✅ | ✅ |
| Fallback presets: your main model and its list saved under a name | ✅ | ✅ |
| What KAME did over time: replies answered, replies saved from a provider error | ✅ | ✅ |
| A main model that keeps failing no longer makes you wait: the next model answers at once while yours is asked beside it, and yours leads again the moment it answers | ✅ | ✅ |
| Thoughts show live; a reply that stops mid-thought is asked again on another key, then on the next model (at most two extra requests, limit learned per model) | ✅ | ✅ |
| A model that answers 503 is raced by the next model of your list from the retry's first instant | ✅ | ✅ |
| A model left out after failing is looked at again (10 min, doubling, at most 2 h); a best model that keeps failing is asked at most every 5 min | ✅ | ✅ |
| A reply is never left waiting when something else could answer: another provider, the same key when you have one, another key with no list; an answer that goes silent is continued | ✅ | ✅ |
| Speech with your rotated Gemini keys | — local voice, no key | ✅ optional |
| Listening with your rotated Gemini keys | — local voice, no key | ✅ optional |
| Which model answered each reply, and how long it took | ✅ a line after the reply | ✅ a Desktop notice |
| Live panel: keys, rests, events, fallback list, settings | ✅ | ✅ |
| Key management in the chat (`/kame-keys`) | ✅ | ✅ |

</details>

## ❓ FAQ

**Is it really free?** Yes. MIT license, no account, no telemetry, nothing to upsell.

**How do I rotate Gemini API keys / combine Gemini free tier quotas?** Create one key per
Google Cloud project (quota is per project), paste them all, comma-separated. KAME uses them
as one pool and rests each key as long as Google says, never more than an hour.

**How do I fix `429 RESOURCE_EXHAUSTED` or "quota exceeded" in my agent?** Install KAME with
more than one key. A refused call moves to the next key at once, and the refused key comes
back by itself when its quota does.

**Can it fall back to another model automatically?** Yes — only to models *you* listed,
and your main model leads again as soon as it answers well.

**Which providers?** Any your agent speaks to: Gemini, OpenAI, Anthropic, OpenRouter, Groq,
Mistral, NVIDIA, DeepSeek, Cerebras, SambaNova, Cloudflare, local models and more. There is
no provider allowlist — decisions are made on the evidence in each response.

**Is it a proxy? Do my keys leave my machine?** No proxy. Each key goes only to
its own provider; logs, events and pages show a short fingerprint, never the key.

**Does it use more of my quota?** A little. An extra request leaves when a reply is stuck: slower
than usual, stopped mid-thought, or silent half-way. On free keys with requests to spare today it
may leave together with a model that is often very late. "Save requests" turns this off, and the
page shows what was really spent.

## ⭐ Like it?

KAME is free, MIT, and built by one person against real quotas that really run out. A ⭐
on either port costs nothing and helps other people find it.

<a id="license"></a>
## 📜 License

MIT: this page ([LICENSE](LICENSE)) and both ports. Release history:
[Agent Zero](https://github.com/Kame696/kame-api-rotation-for-agent-zero/blob/main/CHANGELOG.md) ·
[Hermes](https://github.com/Kame696/kame-api-rotation-for-hermes/blob/main/CHANGELOG.md)

<div align="center">

Built by [**KAME**](https://github.com/Kame696) · Discord [`kame055856`](https://discord.com/users/92623334981775360)

<sub>Free API key rotation · API key load balancing · LLM key rotation · Gemini API key
rotation · 429 rate limit fix · RESOURCE_EXHAUSTED · automatic
model fallback · Agent Zero plugin · Hermes Agent plugin · multi-key LLM · AI agent
reliability</sub>

*Not affiliated with Agent Zero or Nous Research.*

</div>
