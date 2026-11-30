# PL B2B Risk Oracle — Polish VAT White List, KRS & Split Payment API (n8n / Make / MCP)

Automated real-time Polish B2B counterparty due diligence in a single API or MCP call. Built for **n8n**, **Make**, and **AI agents (Claude, Cursor)** to verify Polish contractors before paying invoices.

**Run on Apify Store:** https://apify.com/lupik/pl-b2b-risk-oracle

## What it checks in 1 call (by Polish NIP)
- **Polish Ministry of Finance VAT White List** (*Biała Lista Podatników VAT*) + official `mfRequestId` audit proof
- **Bank account (NRB) verification** against the MF White List
- **KRS Open API** bankruptcy and liquidation risk flags
- **Deterministic Risk Score (0–100)** and **Split Payment (MPP)** recommendation (15,000 PLN threshold & VAT Annex 16)

## Example Output
```json
[
  {
    "nip": "5261040828",
    "companyName": "GŁÓWNY URZĄD STATYSTYCZNY",
    "vatStatus": "Czynny",
    "status": "verified",
    "mfRequestId": "1ya62-99db1ln",
    "krsNumber": null,
    "checkDate": "2026-11-30",
    "riskAssessment": {
      "riskScore": 0,
      "riskLevel": "LOW",
      "flags": [],
      "bankAccountOnWhiteList": null,
      "splitPaymentMppRecommended": false
    }
  }
]
```

## 1. Ready-to-use n8n Workflow Template
1. Download [`n8n-workflow.json`](https://github.com/maciekkier321-beep/polish-vat-krs-n8n-mcp-checker/blob/main/n8n-workflow.json) from GitHub.
2. In n8n, open a workflow and click **Import from File**.
3. Open the **Check Polish VAT & KRS (Apify)** HTTP Request node and replace `YOUR_APIFY_API_TOKEN` with your Apify token.

## 2. Claude Desktop / Cursor MCP Setup
Add this to your MCP configuration to let AI agents verify Polish companies automatically:

```json
{
  "mcpServers": {
    "apify-pl-b2b": {
      "command": "npx",
      "args": ["-y", "@apify/actors-mcp-server", "--actors", "lupik/pl-b2b-risk-oracle"],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```

## 3. Direct REST API / Make.com HTTP Call
- **Method:** `POST`
- **URL:** `https://api.apify.com/v2/acts/lupik~pl-b2b-risk-oracle/run-sync-get-dataset-items?token=YOUR_APIFY_API_TOKEN`
- **Body (JSON):** `{"nip": "5261040828", "bankAccount": "", "amount": 20000}`

## Automatyczna weryfikacja kontrahentów B2B w n8n i Make (Polska)
Jedno wywołanie po numerze NIP zwraca czysty JSON ze statusem VAT z Białej Listy MF (wraz z urzędowym `mfRequestId`), weryfikacją rachunku bankowego (NRB), flagami upadłości/likwidacji z KRS oraz rekomendacją Mechanizmu Podzielonej Płatności (MPP / Załącznik nr 16). Gotowy szablon do zaimportowania w n8n znajduje się w pliku [`n8n-workflow.json`](https://github.com/maciekkier321-beep/polish-vat-krs-n8n-mcp-checker/blob/main/n8n-workflow.json).

## Pricing
Pay-per-event on Apify: **$0.10 per successful verification** (invalid NIPs and government API outages are free).
