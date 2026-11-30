# PL B2B Risk Oracle — Polish VAT White List, KRS & Split Payment API (n8n / Make / MCP)

Automated real-time Polish B2B counterparty due diligence in a single API or MCP call. Built for **n8n**, **Make**, and **AI agents (Claude, Cursor)** to verify Polish contractors before paying invoices.

**Run on Apify Store:** https://apify.com/lupik/pl-b2b-risk-oracle

## What it checks in 1 call (by Polish NIP)
- **Polish Ministry of Finance VAT White List** (*Biała Lista Podatników VAT*) + official `mfRequestId` audit proof
- **Bank account (NRB) verification** against the MF White List
- **KRS Open API** bankruptcy and liquidation risk flags
- **Deterministic Risk Score (0–100)** and **Split Payment (MPP)** recommendation (15,000 PLN threshold & VAT Annex 16)

## 1. Ready-to-use n8n Workflow Template
1. Download [`n8n-workflow.json`](./n8n-workflow.json) from this repository.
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
