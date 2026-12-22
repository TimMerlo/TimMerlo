# Hi, I'm Teymur 👋

I work in **air cargo and aircraft parts logistics** and build **AI automations with n8n and Make** that take repetitive work off logistics teams: reading documents, checking data, and alerting people only when something needs attention.

- 🎓 All 5 n8n Academy certificates, all 6 Make Academy badges + Anthropic Academy courses
- 🛠 n8n · Make.com · Zapier · Claude API · Supabase (PostgreSQL, pgvector) · Python · JavaScript · SQL
- 🌍 Baku, Azerbaijan (UTC+4) · open to remote work

## About me (1:45 video)

https://github.com/user-attachments/assets/e12351f2-95be-4f5a-bf41-3c7b0c2f12f4

My experience, what I build, measured results and how I work. AI voice.

## Portfolio projects

All projects run end to end in my own n8n or Make account and use **fake demo data**. Each README shows the measured results. The SLI Generator is based on a task from my daily work.

| Project | What it does | Stack |
|---|---|---|
| [SLI Generator](https://github.com/TimMerlo/sli-generator-n8n) | Turns an order spreadsheet into a finished Shipper's Letter of Instruction (Word): about 5 min → 1 min or less each, ~70 hours saved a year on ~1,000 SLIs; runs on Mac and Windows, no paid API | n8n (self-hosted), JavaScript, Word template |
| [Booking Email Triage](https://github.com/TimMerlo/booking-email-triage-n8n) | Turns a free-text booking email into structured data, calculates chargeable weight, lists what's missing and drafts a reply for a human to check | n8n, Claude, Supabase, Telegram |
| [Invoice vs Packing List Check](https://github.com/TimMerlo/invoice-packing-list-check-n8n) | Reads both PDFs and reports every mismatch (quantities, weights, totals, HS codes) before customs | n8n, Claude, Supabase |
| [Supplier Invoice to Xero](https://github.com/TimMerlo/supplier-invoice-xero-n8n) | Reads a supplier invoice, checks it, asks a person to approve it and creates the bill in Xero | n8n, Claude, Xero |
| [Cargo Knowledge Assistant (RAG)](https://github.com/TimMerlo/cargo-knowledge-assistant-rag-n8n) | Chat assistant that answers only from the team handbook and cites its sources; 15/15 on the test set | n8n, Voyage AI, pgvector, Claude |
| [Shipment Tracking Alerts](https://github.com/TimMerlo/shipment-tracking-alerts-n8n) | Checks open shipments every 30 min and sends one Telegram alert per real problem, never twice | n8n, Supabase, Claude, Telegram |
| [AWB Email Agent](https://github.com/TimMerlo/awb-email-agent-make) | Reads a customer's "Where is my cargo?" email, finds the AWB even when written messily, looks up the shipment and drafts a reply; 4/4 test emails correct | Make.com, Make AI, Data store, Webhooks |
| [AWB Email Agent (Zapier version)](https://github.com/TimMerlo/awb-email-agent-zapier) | Same task rebuilt in Zapier: AI extracts the AWB, Zapier Tables lookup, AI drafts the reply into a review table; 4/4 test emails correct, with a Make vs Zapier comparison | Zapier, AI by Zapier, Zapier Tables, Webhooks |
| [Weekly Logistics KPI Report](https://github.com/TimMerlo/logistics-kpi-report-n8n) | SQL views + Claude summary + chart, sent to Telegram every Monday | n8n, Supabase SQL, Claude |

## Practice project

| Project | What it does | Stack |
|---|---|---|
| [Document Request Tracker](https://github.com/TimMerlo/airtable-document-tracker) | Airtable base for a made-up document office: linked tables, a "due today" view, a status board, one automation and a written guide for a new assistant | Airtable |
