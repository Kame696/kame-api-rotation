<div align="center">

# 🐢⚡ KAME: free API key rotation for AI agents

### A key hits its limit? Another answers. A model is slow? Another is asked too.

[![Version](https://img.shields.io/badge/both_ports-1.9.1.7-blue.svg)](#pick)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Hermes port](https://img.shields.io/github/stars/Kame696/kame-api-rotation-for-hermes?label=Hermes&style=social)](https://github.com/Kame696/kame-api-rotation-for-hermes)
[![Agent Zero port](https://img.shields.io/github/stars/Kame696/kame-api-rotation-for-agent-zero?label=Agent%20Zero&style=social)](https://github.com/Kame696/kame-api-rotation-for-agent-zero)

</div>

An API key has a limit. When you reach it, or when the model is overloaded, your agent waits or stops with an error.

**KAME keeps it going.** Give it several keys and models, and it changes between them by itself. It is free and runs inside your agent: no proxy, no account, no telemetry.

<a id="pick"></a>
## 🚪 Pick your agent

| Your agent | Install | |
|---|---|---|
| **Hermes** | Hermes Market → Plugins → **API Rotation** | **[Open the page →](https://github.com/Kame696/kame-api-rotation-for-hermes)** |
| **Agent Zero** | Plugins → Plugin Hub → **KAME** | **[Open the page →](https://github.com/Kame696/kame-api-rotation-for-agent-zero)** |

Then put all your keys in your provider's key field, separated by commas, and restart the agent once. Both ports ship **1.9.1.7** and share one engine.

## 🔬 How it works

<p align="center"><img src="assets/kame-flow.png" alt="How a request goes and comes back. Your agent asks and KAME picks the healthiest key. If it answers in time, you get the reply. If the model is slow, another one is asked too and the first to answer wins. If the key is at its limit, it rests as long as the provider asks and the next key is picked. If the model is busy, the next one on your list is asked." width="640" /></p>

## 🆚 How is it different from plain rotation?

<p align="center"><img src="assets/kame-compare-2.png" alt="Plain rotation just swaps keys. KAME learns from the errors. No rotation, plain round-robin and KAME, side by side. A key hits its limit: a healthy key answers and the other rests. One model ran out: same key, next model. The model is slow: KAME asks another too and the first wins. Every key is at its limit: it waits for the first one back. It learns each model's pace, its requests a day, and which model fails." width="640" /></p>

<sub>The ten projects: their pages and a code search, 2026-12-24. "None" is what that found, not a proof that none exists. Seen one? Tell me and I will correct it.</sub>

<a id="agents"></a>
## 🤖 Your agent knows too

Ask it **"how are my keys?"**. It knows how many are free, which models are busy and which one gave each answer. It never sees a key. An agent that is installing KAME for someone can read [`llms.txt`](llms.txt).

<a id="faq"></a>
## ❓ Questions

<details>
<summary><b>How do I use several Gemini API keys as one?</b></summary>

Create one key per Google Cloud project, because the quota is per project. Put them all in the key field, separated by commas. KAME uses them as one pool and rests each key as long as Google says, never more than an hour.
</details>

<details>
<summary><b>How do I fix <code>429 RESOURCE_EXHAUSTED</code> or "quota exceeded"?</b></summary>

Install KAME with more than one key. A refused call moves to the next key at once, and the refused key comes back by itself when its quota does.
</details>

<details>
<summary><b>Can it change to another model by itself?</b></summary>

Yes, only to models you put on your list. Your own model leads again as soon as it answers well.
</details>

<details>
<summary><b>Which providers work?</b></summary>

Any your agent uses with an API key: Gemini, OpenAI, Anthropic, OpenRouter, Groq, Mistral, NVIDIA, DeepSeek, Cerebras, SambaNova, Cloudflare and more. KAME reads the error itself, not the provider's name.
</details>

<details>
<summary><b>Do my keys leave my computer?</b></summary>

Each key goes only to its own provider. Screens and logs show a short code in its place, never the key.
</details>

<details>
<summary><b>Does it use more of my quota?</b></summary>

A little: an extra request leaves when a reply is late, stops in the middle, or, on free keys with requests to spare today, together with a model that is often very late. The switch **Save requests** turns this off, and the page shows what was really sent.
</details>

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

<a id="license"></a>
<div align="center">

⭐ **If KAME saved you a wait, a star on your agent's page helps others find it.**

Made by **[KAME](https://github.com/Kame696)** · Discord [`kame055856`](https://discord.com/users/92623334981775360) · [MIT license](LICENSE)

<sub>Free API key rotation · API key load balancing · LLM key rotation · Gemini API key
rotation · 429 rate limit fix · RESOURCE_EXHAUSTED · automatic
model fallback · Agent Zero plugin · Hermes Agent plugin · multi-key LLM · AI agent
reliability</sub>

*Not affiliated with Agent Zero or Nous Research.*

</div>
