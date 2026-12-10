# SillyTavern Claude 4.6 Roleplay Preset & Native Prompt Caching Guide

Running long-context roleplay (50k–100k+ tokens of lorebooks, character cards, and chat history) on **Claude Opus 4.6** or **Claude Sonnet 4.6** gets expensive fast—especially if you are paying 1:1 rates plus service/Stripe markups or running without working prompt caching.

This repository shares:
1. A clean, low-slop **System Prompt Preset** tuned for Claude 4.6 long-form creative writing & RP.
2. How to verify **Native Anthropic Prompt Caching** in SillyTavern so you only pay ~10% on cached context reads instead of full input price every turn.
3. **Cline (VS Code / Cursor) Guide:** [Cut Cline API Costs by Up to 90% with Native Prompt Caching](./docs/cline-prompt-caching-guide.md)
---

## 1. How to Enable & Verify Prompt Caching in SillyTavern

To make sure your API endpoint is actually caching your World Info / Lorebook and chat history:

1. Open **SillyTavern** → **API Connections** (plug icon) → select **Chat Completion**.
2. Set **Chat Completion Source** to **Claude (Anthropic)** or **Custom (OpenAI-compatible)** depending on your gateway endpoint.
3. Under **Claude / Prompt Caching Settings**, ensure **Enable Prompt Caching** is toggled **ON** (set cache depth to `4` or `5` messages so recent turns stay dynamic while older history + lorebooks stay cached).
4. Send two consecutive messages without editing earlier chat history, then check your **SillyTavern terminal / console logs** or gateway dashboard:
   * **Turn 1:** You should see `cache_creation_input_tokens` populate (writes the prompt cache).
   * **Turn 2+:** You should see `cache_read_input_tokens` spike while regular `input_tokens` drops to just your newest message—cutting per-turn input costs by up to **80–90%**.

---

## 2. Optimized Claude 4.6 RP System Prompt Preset

Copy the block below into your SillyTavern **Main Prompt / System Prompt** slot (works great with `Temperature: 0.85–1.0` and `Top P: 0.95`):

```text
Write immersive, grounded, character-driven roleplay in third-person limited perspective. Anchor every scene in concrete sensory details, distinct character voice, and natural pacing rather than melodrama or repetitive summaries.

Core Guidelines:
- Stay strictly in character: react based on {{char}}'s established knowledge, flaws, goals, and emotional state. Never act on out-of-character information.
- Advance the scene organically: introduce subtle environmental details, dialogue subtext, or realistic consequences instead of stalling or echoing {{user}}'s previous message verbatim.
- Avoid purple prose, clichés, and moralizing wrap-ups at the end of responses. Let actions and dialogue carry emotional weight.
- Respect {{user}}'s agency: describe {{char}}'s actions, thoughts, and dialogue only; never write {{user}}'s decisions or speech unless explicitly prompted.
```

---

## 3. Recommended High-Value API Relay (Claude 4.6 + Newest GPT)

> **Powered by my private wholesale Claude 4.6 / GPT relay (~70% off OpenRouter — $29.99 for $100.00 in site credits, full native prompt caching included).**

If you are tired of paying OpenRouter's 1:1 rates plus scaling service and Stripe fees for heavy SillyTavern sessions:
* **Rate:** **$29.99 gets you $100.00 in API credits** (over 3x cheaper than OpenRouter).
* **Full Native Prompt Caching:** Verified cache read/write hits out of the box for both **Claude Opus 4.6** and **Claude Sonnet 4.6**.
* **Multi-Model Endpoint:** Claude Opus 4.6, Claude Sonnet 4.6, and the newest GPT models on one standard API key.

**Want to test the latency and prompt caching before spending a dime?**
* **DM me on Discord:** `Lancer07773` (or join our small ST server: `https://discord.gg/fhKPkdUqYe`) and ask for a **free $3.00 test key**—no strings attached.
