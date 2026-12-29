<p align="center">
  <img src="https://cportz.com/cportz-icon-512.png" alt="CPortz logo" width="84" height="84" />
</p>

# CPortz Client Portal — Gemini CLI Extension

Connect [Gemini CLI](https://geminicli.com) directly to your B2B customer or partner portal powered by **[CPortz](https://cportz.com)** using keyless **OAuth 2.1 + PKCE** (`https://cportz.com/api/portal/mcp`).

Instead of digging through email threads or PDFs, invited buyers and project stakeholders can inspect custom negotiated pricing, check live inventory and lead times, track orders and freight shipments, request compliance documents, review encrypted Amazon S3 proofs, and prepare 15-minute price-locked reorder drafts — with mandatory human approval before any order submits.

## Installation

```bash
gemini extensions install https://github.com/cportz/gemini-client-portal
```

## Connect via OAuth 2.1

After installing and restarting Gemini CLI, authenticate with your CPortz portal account:

```text
/mcp auth cportz-client-portal
```

Gemini CLI automatically discovers CPortz's RFC 9728 / RFC 8414 OAuth 2.1 metadata, opens your browser to CPortz's consent screen, lets you choose your portal and scopes, and stores rotating tokens securely on your machine. No API keys or passwords ever enter the prompt.

## What You Can Do

- **Custom Catalog & Negotiated Pricing:** Browse your portal's approved brands and SKUs, compare contracted rates against list price, and check stock or backorder lead times.
- **Orders, Quotes & Live Freight Tracking:** Inspect order history, line items, open quotes, and parcel/LTL carrier checkpoints (UPS, FedEx, USPS, DHL, R+L Carriers).
- **Compliance Docs & Purchase Orders:** Request COA, SDS, CoC, TDS, Invoice, or BOL documents and inspect uploaded POs.
- **Project Milestones & S3 Proofing:** Review project phases, check off assigned client tasks, review encrypted Amazon S3 proofs, read call summaries, and message your vendor team.
- **Safe Two-Phase Order Drafting:** Prepare a 15-minute price-locked order or quote draft with an itemized breakdown and a 1-click browser authorization link. Orders never submit automatically without human approval.

## Example Prompts

- *"Call `get_portal_overview` and summarize my portal, role, enabled modules, and any active alerts."*
- *"Search my catalog and compare my negotiated contract prices against list prices for in-stock items."*
- *"Show my recent orders, active shipment tracking checkpoints, and open compliance document requests."*
- *"Prepare a reorder draft for 2 units of the first in-stock item in my catalog and show the itemized total and browser approval link without submitting."*

## Security & Scope Isolation

- Keyless **OAuth 2.1 + PKCE (`S256`)** with rotating refresh tokens and immediate revocation from your portal (`Connect AI` -> `Disconnect`).
- Strictly scoped to your portal and stakeholder role (View-Only Partners remain read-only; vendor-only margins, passwords, billing, and destructive deletes are permanently excluded from MCP).

## Links

- **Website:** https://cportz.com
- **MCP Documentation:** https://cportz.com/mcp
- **Interactive Demo (No Login):** https://cportz.com/demo
- **Vendor Workspace Extension:** Looking to manage customer portals as a vendor admin? Install [`cportz/gemini-workspace`](https://github.com/cportz/gemini-workspace) (`https://cportz.com/api/mcp`).
- **Privacy Policy:** https://cportz.com/privacy
- **Terms of Service:** https://cportz.com/terms
- **Support:** support@cportz.com
