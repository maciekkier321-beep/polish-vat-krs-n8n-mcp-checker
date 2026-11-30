# PL B2B Risk Oracle — Polish VAT White List, KRS & Split Payment API (n8n / Make / MCP)

Automated real-time Polish B2B counterparty due diligence in a single API / MCP call. Built for **n8n**, **Make**, and **AI agents (Claude, Cursor)** to verify Polish contractors before paying invoices.

**Run on Apify Store:** https://apify.com/lupik/pl-b2b-risk-oracle

## What it checks in 1 call (by Polish NIP)
- **Polish Ministry of Finance VAT White List** (*Biała Lista Podatników VAT*) + official `mfRequestId` audit proof
- **Bank account (NRB) verification** against the MF White List
- **KRS Open API** bankruptcy and liquidation risk flags
- **Deterministic Risk Score (0–100)** and **Split Payment (MPP)** recommendation (15,000 PLN threshold & VAT Annex 16)

## Ready-to-use n8n Workflow Template
1. Download [`n8n-workflow.json`](./n8n-workflow.json) from this repository.
2. In n8n, open a workflow and select **Import from File**.
3. Open the **Check Polish VAT & KRS (Apify)** HTTP Request node and replace `YOUR_APIFY_API_TOKEN` with your Apify API token.

## Automatyczna weryfikacja kontrahentów B2B w n8n i Make (Polska)
Jedno wywołanie po numerze NIP zwraca czysty JSON ze statusem VAT z Białej Listy MF (wraz z urzędowym `mfRequestId`), weryfikacją rachunku bankowego (NRB), flagami upadłości/likwidacji z KRS oraz rekomendacją Mechanizmu Podzielonej Płatności (MPP / Załącznik nr 16). Gotowy szablon do zaimportowania w n8n znajduje się w pliku `n8n-workflow.json`.

## Pricing
Pay-per-event on Apify: **$0.10 per successful verification** (invalid NIPs and government API outages are free).
