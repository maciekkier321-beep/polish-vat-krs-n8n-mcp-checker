# PL B2B Risk Oracle — Polish VAT White List, KRS & Split Payment (n8n / Make / MCP)

Automated real-time Polish B2B counterparty verification in a single API / MCP call. Built for **n8n**, **Make**, and **AI agents (Claude, Cursor)** to verify Polish contractors before paying invoices.

**Run on Apify:** https://apify.com/lupik/pl-b2b-risk-oracle

## What it checks in 1 call (by NIP)
- **Polish Ministry of Finance VAT White List** (Biała Lista VAT) + official `mfRequestId` audit proof
- **Bank account (NRB) verification** against the White List
- **KRS Open API** bankruptcy and liquidation risk flags
- **Deterministic Risk Score (0–100)** and **Split Payment (MPP)** recommendation (15,000 PLN threshold & VAT Annex 16)

## Automatyczna weryfikacja kontrahentów B2B (Polska)
Jedno wywołanie po numerze NIP zwraca czysty JSON ze statusem VAT z Białej Listy MF (wraz z urzędowym `mfRequestId`), weryfikacją rachunku bankowego (NRB), flagami upadłości/likwidacji z KRS oraz rekomendacją Mechanizmu Podzielonej Płatności (MPP / Załącznik nr 16).

## Pricing
Pay-per-event on Apify: **$0.10 per successful verification** (invalid NIPs and government API outages are free).
