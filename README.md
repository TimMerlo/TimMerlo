# Hi, I'm Teymur 👋

I work in **air cargo and aircraft parts logistics** and build **AI automations with n8n** that take repetitive work off logistics teams: reading documents, checking data, and alerting people only when something needs attention.

- 🎓 All 5 n8n Academy certificates + Anthropic Academy courses
- 🛠 n8n · Claude API · Supabase (PostgreSQL, pgvector) · Python · JavaScript · SQL
- 🌍 Baku, Azerbaijan (UTC+4) · open to remote work

## Portfolio projects

All projects run end to end in my own n8n and use **fake demo data**. Each README shows the measured results. The SLI Generator is based on a task from my daily work.

| Project | What it does | Stack |
|---|---|---|
| [SLI Generator](https://github.com/TimMerlo/sli-generator-n8n) | Turns an order spreadsheet into a finished Shipper's Letter of Instruction (Word): about 5 min → 1 min or less each, ~70 hours saved a year on ~1,000 SLIs; runs on Mac and Windows, no paid API | n8n (self-hosted), JavaScript, Word template |
| [Booking Email Triage](https://github.com/TimMerlo/booking-email-triage-n8n) | Turns a free-text booking email into structured data, calculates chargeable weight, lists what's missing and drafts a reply for a human to check | n8n, Claude, Supabase, Telegram |
| [Invoice vs Packing List Check](https://github.com/TimMerlo/invoice-packing-list-check-n8n) | Reads both PDFs and reports every mismatch (quantities, weights, totals, HS codes) before customs | n8n, Claude, Supabase |
| [Cargo Knowledge Assistant (RAG)](https://github.com/TimMerlo/cargo-knowledge-assistant-rag-n8n) | Chat assistant that answers only from the team handbook and cites its sources; 15/15 on the test set | n8n, Voyage AI, pgvector, Claude |
| [Shipment Tracking Alerts](https://github.com/TimMerlo/shipment-tracking-alerts-n8n) | Checks open shipments every 30 min and sends one Telegram alert per real problem, never twice | n8n, Supabase, Claude, Telegram |
| [Weekly Logistics KPI Report](https://github.com/TimMerlo/logistics-kpi-report-n8n) | SQL views + Claude summary + chart, sent to Telegram every Monday | n8n, Supabase SQL, Claude |
