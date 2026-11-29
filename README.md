# Invoice bank-detail check (Australia)

A single HTML file that compares the payment details on two invoices from the same supplier: BSB and account number,
PayID and BPAY biller code. It tells you whether they changed. Payment redirection scams swap these details on
genuine-looking invoices.

- **Private by construction:** files are read in your browser with PDF.js. The page's Content-Security-Policy is
  `connect-src 'none'`, so it can't send data anywhere.
- **Masked output:** only the last four digits of account numbers are shown.
- **Handles:** account numbers next to or after the BSB, "Acc:" abbreviations, table layouts, multiple accounts,
  PayID, and BPAY biller codes (reference numbers ignored). Skips the customer's own direct-debit account.

**Limitations:**
- A match only means the two documents agree; if the earlier invoice was fraudulent, both can be wrong.
- Scanned image-only PDFs have no text to read.
- Detection has only been measured on synthetic test invoices, not independently validated.
- Always confirm a change by phoning the supplier on a number you already hold.

Hosted version: https://invoice-bank-check.pages.dev · Licence: MIT
