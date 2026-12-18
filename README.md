# PlainBill

**Private invoices, made simple.** PlainBill is an offline invoice maker for freelancers and independent operators. It creates a clean, print-ready invoice in your browser, remembers drafts on this device, and exports line items as CSV.

Use the hosted app at https://surajbakawat-ra.github.io/plainbill/ or download this repository for offline use. The hosted app is static; invoice information stays in the visitor's browser.

The optional Freelancer Kit buy button appears after a seller has connected a payout provider. To turn it on, add the public product checkout URL to `checkout.json` in the project repository and commit the change. Keep all card, buyer, and payout details inside the checkout provider.

## Use it

Open `index.html` in a current browser. No installation, login, server, or internet connection is needed after download. Fill in the invoice, then choose **Print / save PDF**. In the print dialog, select **Save as PDF**. Use **Saved invoices** to keep named invoices in this browser, or **Duplicate** to make the next invoice from the current one. On the hosted site, the app also caches itself for offline use after the first visit.

The ZIP download contains the app and this guide. You can also bookmark the hosted app and use it offline after the first load.

## Features

- Live invoice preview with business and client details, reference, dates, line items, tax, amount paid, and amount due.
- Browser local storage for the current draft and saved invoice list.
- Print styling for A4 PDF output; CSV export for line items.
- Responsive layout, no third-party scripts, tracking, ads, account, or data upload.
- Hosted app assets are cached locally for offline reopening after the first load.
- Currency formatting using the browser's internationalization data.

## Privacy

Invoice data is stored in your browser's local storage. It does not leave the device through PlainBill. Anyone with access to this browser profile may see saved invoices. Clearing browser storage deletes them. Export PDFs and CSV files to keep your own backups.

## Limits

PlainBill prepares invoices; it does not send them, collect payments, calculate jurisdiction-specific tax obligations, or replace accounting advice. Check your local invoice requirements and verify amounts before sending.

## Demand research

Before building, public Hacker News search was checked for “freelancer invoice” and “invoice generator.” The Algolia-backed HN search returned 315 and 183 matches respectively over the two-year window ending December 2026. Results include existing tools and discussions; this is a lightweight problem signal, not proof of purchase intent or market size. Source: [Hacker News Search API](https://hn.algolia.com/api).

## License

MIT. See `LICENSE`.
