---
title: E-Commerce Inventory Crisis Agent
emoji: 🛒
colorFrom: red
colorTo: red
sdk: gradio
sdk_version: 5.9.1
app_file: app.py
pinned: false
license: mit
short_description: AI inventory crisis detection and automated purchase orders
python_version: "3.10"
---

# Inventory Crisis Agent

Monitors store inventory for stockout risk and drafts purchase orders with Slack and supplier alerts.

**Status:** Working prototype | **Stack:** Python, Gradio, n8n | **Run:** `python app.py`

[What It Does](#what-it-does) · [Workflow Architecture](#workflow-architecture) · [Crisis Thresholds](#crisis-thresholds) · [Project Structure](#project-structure)

## What It Does

* **Stock monitoring**: Checks store inventory on an hourly schedule in the n8n workflow
* **Risk scoring**: Compares stock with sales velocity and ad spend to estimate days until stockout
* **Purchase orders**: Drafts purchase orders and supplier email text for crisis items
* **Team alerts**: Posts Slack alerts and drafts waitlist customer email text

## Workflow Architecture

The n8n workflow fetches inventory, detects crisis items, and routes alerts to Slack, suppliers, and waitlist customers. The Gradio app includes sample scenarios plus a tab for entering SKU data.

```mermaid
flowchart TD
    A[Hourly Schedule] --> B[Fetch Inventory]
    B --> C[Detect Crisis Items]
    C --> D{Crisis Detected}
    D -->|YES| E[Draft Purchase Order and Alerts]
    E --> F[Post Slack Alert]
    F --> G[Email Supplier]
    G --> H[Email Waitlist Customers]
    D -->|NO| I[Log All Clear]
```

## Crisis Thresholds

| Level | Days remaining | Action |
| --- | --- | --- |
| Critical | Under 1 day | Draft purchase order and Slack alert |
| High | Under 3 days | Draft purchase order and Slack alert |
| Medium | Under 7 days | Slack alert |
| OK | At least 7 days | Logged |

Sample scenarios in the app use invented stock, sales, and ad spend inputs to show each crisis level.

## Setup

* **Install**: Run `pip install -r requirements.txt`
* **Secret**: Add `OPENAI_API_KEY` in the Hugging Face Space settings or enter a key in the app
* **Workflow**: Configure store, Slack, and email credentials in n8n
* **Run locally**: Run `python app.py`

## Project Structure

```text
inventory-crisis-agent/
  app.py
  requirements.txt
  README.md
```

Built by Aravind Kumar. More systems at github.com/stack-overflow-survivor

Part of a public AI engineering portfolio covering serving, agents, retrieval, and evaluation.
