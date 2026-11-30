# Build a fictional invoice with an approval status

[Invoice automation](https://noca.ai/solutions/invoice-automation/) is the Noca solution this demo belongs to. This repository holds a short prompt for a public page with fictional data. It does not connect to a live system.

## What the demo does

The page shows invoice INV-2026-0142 from Northwind Labs to Harbor Analytics GmbH, with two line items, calculated totals, and an approval status. The Download button saves the PDF. It does not sign in to an ERP.

There is no public Noca URL yet. Add it to `demo_url` when the published view link loads without a sign-in.

## Flow

```mermaid
flowchart LR
  page[Public page] --> change[Change the approval status]
  change --> file[Download invoice PDF]
```

## Quick start

1. Read the prompt below.
2. Paste it into Noca and publish the page.
3. Change the approval status and download the invoice PDF.
4. Create a free Noca account if you need one: [sign up](https://app.noca.ai/signup?utm_source=github&utm_medium=referral&utm_campaign=invoice-automation-demo).

## The exact prompt

```text
Create a public invoice page. Prefill seller Northwind Labs and customer Harbor Analytics GmbH, invoice INV-2026-0142, two line items, an approval status, calculated totals, and a Download button for the PDF. No login and no ERP.
```

## How it works

The prompt asks for the page and the fictional records. Noca builds the page. This repository stores the prompt and the product links. It does not call an outside API. When you publish the view URL, that link becomes the live demo.

## FAQ

### Where is the live demo?

A public view URL is added here after the page is published in Noca. Until then, the prompt in demo/prompt.md is the demo.

### Does this demo connect to a live ERP?

No. Harbor Analytics GmbH, Northwind Labs, and Maya Cohen are fictional. Do not add a live ERP connection to this sample.

### What should happen when the approval status changes?

The page should download an updated invoice PDF. A dialog with only Done is not enough for this demo.

### Can I run this from Claude or ChatGPT?

Yes, through the Noca MCP Server, once a real connection exists. Do not paste a workspace URL into this repo.

### Why is there no local script?

A local script would not show the Noca solution. The published page is the demo.

### How is this different from the quote-to-cash demo?

The quote-to-cash demo is a quote with discount approval. This demo is the invoice, with an approval status and a PDF download.

## Related Noca products

- [Invoice automation](https://noca.ai/solutions/invoice-automation/)
- [Document Generation](https://noca.ai/document-generation/)
- [Digital Signatures](https://noca.ai/digital-signature/)
- [NetSuite Integration](https://noca.ai/integrations/netsuite/)
- Solution: [Invoice automation](https://noca.ai/solutions/invoice-automation/)
- Customer story: [Eshnav](https://noca.ai/customers/eshnav/)
- Comparison: [Noca vs PandaDoc](https://noca.ai/compare/noca-vs-pandadoc/)

## About Noca

Noca is an AI business automation platform that combines apps, forms, document generation, e-signatures, workflows, AI agents and 60+ enterprise integrations (Salesforce, NetSuite, SAP, Priority, HubSpot, monday.com and more). Teams build with natural-language prompts and run their processes from ChatGPT, Claude and Grok through the Noca MCP Server.
