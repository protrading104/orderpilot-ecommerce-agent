# 🛒 OrderPilot — AI E-commerce Support Agent

"Where is my order?" answered in seconds, 24/7. An **n8n AI agent** sits in Telegram, looks up real orders in the store database (Google Sheets demo), reports status / carrier / tracking / ETA in plain words, and **escalates refunds and edge cases to a human manager** instead of guessing.

> 💼 **Available for hire** — [my Fiverr profile](https://www.fiverr.com/protrading104)

## How it works

```
Customer in Telegram: "Where is my order NG-10242?"
   └─► AI Agent (Gemini)
         ├─ tool: find_order — looks the id up in the Orders sheet (never invents data)
         ├─ tool: escalate_to_manager — refunds / cancellations / unknown orders / angry customers
         └─ memory: per-chat buffer (10 turns)
   ─► "Your order is on its way with DPD (DPD-55120987), ETA Dec 19" — in the customer's language
```

- **No hallucinated orders** — the agent must call `find_order`; an unknown id triggers escalation, not a made-up answer.
- Status phrasing is human: processing → "being packed", in_transit → carrier + tracking + ETA, cancelled → the reason.
- The Sheets database is a demo stand-in — the same tool pattern plugs into Shopify, WooCommerce or any orders API.

## Repo contents

| Path | What it is |
|---|---|
| `workflows/orderpilot-setup.json` | Run once — creates the Orders spreadsheet and seeds 6 demo orders |
| `workflows/orderpilot-support-agent.json` | The Telegram support agent (with a manual test path) |
| `sample-data/orders.csv` | The demo orders (delivered / in transit / processing / cancelled) |

## Quick start

1. Import both JSONs, attach **Telegram**, **Google Sheets**, **Google Gemini** credentials.
2. Run **Setup**, pick the created spreadsheet in `find_order`, set your manager chat id.
3. Activate and ask your bot about `NG-10242` — then ask for a refund and watch the escalation.

## Stack

n8n · AI Agent with tools · Google Gemini · Google Sheets · Telegram Bot API

---
*Want this on your store's orders? → [Hire me on Fiverr](https://www.fiverr.com/protrading104)*
