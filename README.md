# es-support-agent

[简体中文](README.zh-CN.md) · [English](README.md) · [日本語](README.ja.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Русский](README.ru.md) · [Português](README.pt.md)

[![Live demo](https://img.shields.io/badge/live%20demo-online-46E3B7?logo=render&logoColor=white)](https://es-support-agent.onrender.com) [![Tests](https://github.com/Yuzhanbo-98/es-support-agent/actions/workflows/tests.yml/badge.svg)](https://github.com/Yuzhanbo-98/es-support-agent/actions/workflows/tests.yml) [![GitHub stars](https://img.shields.io/github/stars/Yuzhanbo-98/es-support-agent?logo=github)](https://github.com/Yuzhanbo-98/es-support-agent/stargazers) [![Python](https://img.shields.io/badge/python-3.11%2B-3776AB?logo=python&logoColor=white)](requirements.txt)

**A Spanish-language AI customer-service agent for [Shopify](https://www.shopify.com) stores run by Chinese cross-border sellers.**

> Evaluated on a real Shopify development store: **99%** pass rate on 32 hand-written cases (95/96). On order questions (lookup, return, refund, cancel) it scores **7/7**; Shopify Inbox's built-in AI scores 1/7.

> Sister project: [ShopLens](https://github.com/Yuzhanbo-98/shoplens-data-agent), a data-analysis agent for the owner of the same store.

An AI support agent for Chinese sellers on Shopify who sell to Spanish-speaking customers in Spain and Latin America. Shoppers chat in Spanish (any variety, or mixed with English). The agent answers from **live store data**: products, sizes, stock, shipping, policies and order status. It never refunds or cancels on its own. Those requests become tickets that the seller approves in a **Chinese-language dashboard**, and the shopper gets a Spanish notification.

Everything is hand-written: no LangChain or other agent framework, no vendor SDKs. Models are called over plain HTTP with `httpx`, through a small adapter that speaks both the OpenAI-compatible and Anthropic APIs, so the model can be swapped by changing config.

## Live demo

| | Link | Access |
|---|---|---|
| **Try the agent** (chat in Spanish) | [es-support-agent.onrender.com](https://es-support-agent.onrender.com) | Public. Free hosting sleeps when idle, so the first reply can take ~50 s |
| **The Shopify store** it serves: *Lumi Shiba Club*, a Shiba Inu merch shop (plushies, dog gear, tote bags, pins) | [lumi-es-test.myshopify.com](https://lumi-es-test.myshopify.com) | Development store, password-protected; ask me for the password |
| Seller dashboard (Chinese) | `/admin` on the demo host | Password-protected |

Try: *"¿Qué talla de collar le va a un shiba adulto?"* or *"¿Dónde está mi pedido #1001? Mi email es lucia@example.com"*.

> **Demo video:** _coming soon_

## Results

Evaluated on a real Shopify development store with 32 hand-written cases covering es-ES, es-MX, es-CO, es-AR, Spanglish, an English shopper, and 3 prompt-injection or off-topic attacks. Each case is scored with rule checks (required tool calls, required and forbidden phrases, reply in Spanish) plus an LLM judge for grounding and register. Model: DeepSeek V4.1 Flash.

| Stage | Pass rate |
|---|---|
| First run, mock data, rules only | 26/32 (81%) |
| After fixes, mock data, 3 runs, rules + judge | 92/96 (96%) |
| Real Shopify store, 3 runs, rules + judge | 92/96 (96%) |
| **Real store, after second round of fixes** | **95/96 (99%)** |

About **$0.002 per conversation** and **4.4 s** average latency on the real store.

The real-store runs used the store's original test catalogue (clothing and travel gear). The store has since been re-themed as a Shiba Inu shop and that catalogue is archived, so to rerun the Shopify evals, unarchive those 5 products first. The mock-store evals (`SHOP_BACKEND=mock`) reproduce the numbers as they are.

### Against Shopify's built-in AI agent

Shopify added a free AI agent to Shopify Inbox in 2026. I asked it the same questions on the same store (28 of the 32; the other 4 were not collected).

| | This agent | Shopify Inbox agent |
|---|---|---|
| Product, size and policy questions (21) | 21/21 | 19/21 |
| Orders: lookup, return, refund, cancel (7) | **7/7** | **1/7** |
| Total | **28/28** | 20/28 (71%) |

What this shows: on product questions Shopify's agent is about as good, and it is free. The gap is orders. Shopify's agent only finds orders on a signed-in customer account, and it cannot open return, refund or cancel requests. This agent verifies order number + email (important for guest checkout, which is common in cross-border stores) and routes requests to the seller for approval.

Caveats: the Shopify answers are one manual run; the test orders were guest orders, so a signed-in shopper would likely get order status; a "returns by chat" setting may not have been enabled. Per-case scores and replies are in [`evals/results/`](evals/results/).

## What I fixed along the way, and how

| Failure found by the evals | Fix |
|---|---|
| Agent told a customer "7 grey ones left" (leaking stock counts) | **Code:** tools no longer pass exact stock to the model, only `in_stock` and a `low_stock` flag |
| Asked "which product?" instead of searching when the customer said "el pañuelo" | Prompt: search first, ask only if several products match equally |
| Said size L was available "in both colours" when it existed in one | Prompt: check the exact size + colour combination before claiming stock |
| Used *tú* with Colombian and Mexican customers who expect *usted* (prompt fix alone did not hold) | **Code:** `register_hint()` detects *usted* / *vos* / Spain from the customer's words and tells the model explicitly |
| LLM judge marked correct answers as "made up" | Eval bug: the trace was truncated to 500 characters, so the judge could not see the size chart. Now logs full tool results |
| After the store's old catalogue was archived, product search could still return it | **Code:** `search_products` only queries `status:active` products; order lookup is unchanged, so old orders still work |

Rules a cheap model keeps breaking get moved from the prompt into code.

## Architecture

```mermaid
flowchart LR
  subgraph Shopify["Shopify store"]
    SF["Storefront<br/>(widget.js)"]
    API["Admin GraphQL API"]
  end
  subgraph Server["FastAPI service (Render)"]
    CHAT["/api/chat"]
    AG["Agent loop<br/>agent.py"]
    TL["6 tools<br/>tools.py"]
    SH["ShopifyShop<br/>shop.py"]
    DB[("SQLite<br/>conversations, tickets")]
    ADM["Seller dashboard<br/>/admin (Chinese)"]
  end
  LLM["LLM over HTTP<br/>(OpenAI-compatible / Anthropic)"]

  SF -- "Spanish message" --> CHAT --> AG
  AG <--> LLM
  AG --> TL --> SH --> API
  TL --> DB
  ADM -- "approve / reject" --> DB
  DB -- "Spanish notice" --> SF
```

**Tools:** `search_products`, `get_product_details`, `get_store_policies`, `lookup_order` (needs order number **and** email), `request_return_or_refund` (creates a ticket, refunds nothing), `handoff_to_human`.

**Auth:** Shopify's new Dev Dashboard apps no longer issue permanent tokens. `ShopifyShop` uses the client-credentials grant, caches the 24-hour token, renews it before expiry, and retries once on 401.

**Safety:** the prompt treats customer messages as untrusted (no discounts, no prompt disclosure, no off-topic answers). The public endpoint has per-IP rate limiting, and CORS only allows `*.myshopify.com` storefronts.

## Repository

```
es_agent/
  llm.py       model adapters (OpenAI-compatible + Anthropic), tool-call format conversion, retries
  agent.py     agent loop, system prompt, register detection
  tools.py     the 6 tools
  shop.py      MockShop (JSON) and ShopifyShop (Admin GraphQL, client-credentials auth)
  store.py     SQLite: conversations, messages, tickets
  server.py    FastAPI: chat API, widget.js, Chinese seller dashboard
  static/      widget.js (embeddable chat), demo.html
evals/         32 cases, runner, multi-model comparison, all result files
tools_scripts/ seed the dev store (policies + test orders), install the widget into the theme
tests/         26 unit tests, no API key needed
render.yaml    one-click deploy on Render
```

## Run it

```bash
pip install -r requirements.txt
python -m pytest -q                      # 26 passed, no network
cp .env.example .env                     # model URL, key, model name; Shopify settings
uvicorn es_agent.server:app --reload     # http://localhost:8000 (demo shop), /admin (dashboard)
```

Evals:

```bash
SHOP_BACKEND=mock    python -m evals.compare --judge   # reproducible, mock store
SHOP_BACKEND=shopify python -m evals.compare --judge   # against your dev store
```

Connecting a Shopify dev store, seeding it, deploying to Render and adding the widget to a theme are described step by step in the [Chinese README](README.zh-CN.md).

## Not built yet

- Packaged as a public Shopify App (OAuth install, theme app extension, billing)
- Carrying out approved refunds through Shopify's refund API (today the ticket status changes and the shopper is notified)
- WhatsApp and Mercado Libre channels, which Shopify's agent does not cover
- More models benchmarked (only DeepSeek so far)
