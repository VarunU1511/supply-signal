# SupplySignal

Supplier evidence review for security and privacy teams. Turns policy checks into a source-linked review queue: extracted claims, policy exceptions, evidence references, and a human decision.

## Demo
Open `index.html` in a browser. Sample OCR claims and supplier details are synthetic. The UI does not upload files or call an LLM.

## Production direction
Add a FastAPI ingestion service for PDF/DOCX parsing and OCR, a Postgres evidence ledger, object storage, and a retrieval pipeline that stores page and clause offsets. Use a provider adapter for extraction, enforce JSON schemas, retain source spans for each claim, and require reviewer approval before status changes. Add tenant isolation, encryption, audit logging, and retention controls before handling real supplier records.

## Deploy
Publish this folder as a static site on GitHub Pages, Netlify, or Cloudflare Pages. No build command is required.
