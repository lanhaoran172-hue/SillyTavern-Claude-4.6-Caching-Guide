# How to Cut Cline API Costs by Up to 90% with Native Prompt Caching

Autonomous coding agents like **Cline** (for VS Code and Cursor) are remarkably capable, but they come with a well-known catch: every single step in a multi-turn task resends your system prompt, tool definitions, and open file context. On standard pay-as-you-go rates—or rate-limited monthly subscriptions—a single refactoring session can burn through your quota in hours.

By combining **Anthropic's native prompt caching** with a low-latency, discounted gateway like **[lanhaoran.top](https://lanhaoran.top)**, you can run `claude-sonnet-4-6` and `claude-opus-4-6-thinking` with **no 5-hour or monthly caps** at a fraction of official API pricing.

---

## Why Provider Selection Matters in Cline

A common mistake when configuring a custom endpoint in Cline is choosing **OpenAI Compatible**.

* **OpenAI Compatible mode (`/v1`):** Works for basic chat completions, but **does not send Anthropic `cache_control` headers**. Every turn re-bills your entire repository context at full input rates.
* **Anthropic mode (Recommended):** Cline automatically inserts ephemeral cache breakpoints on your system prompt, tool schemas, and conversation history. Once written, subsequent turns read cached context at **10% of the base input cost**.

---

## Step-by-Step Setup Guide

### 1. Generate Your API Key
1. Register or log in at **[lanhaoran.top](https://lanhaoran.top)**.
2. Open **API Keys (令牌)** in the left sidebar and click **Add New Key**.
3. Leave the quota set to **Unlimited** (or set your own spend limit) and copy your `sk-...` key.

### 2. Configure Cline Settings
1. Open the **Cline** sidebar in VS Code or Cursor and click the **Settings (gear icon)** in the top right.
2. Set **API Provider** to **`Anthropic`**.
3. Check **Use custom base URL** and enter:
   ```text
   [https://lanhaoran.top](https://lanhaoran.top)
