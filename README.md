# Rekto PDF

A PDF editor that changes the text itself and keeps your files on your device.

**Open it: https://rekto.pt-pro.ch** (no sign-up)

This repository is the public place for bug reports, questions, release notes and test files. The app is closed source, so its code is not here.

## What it does

- **Edits the actual line.** Click a line and type. It changes in the document's font and in the same place. No white patch.
- **Redacts for real.** The text under the black box is removed from the file.
- **Signs.** Your drawn signature, or a certificate signature that shows later changes.
- **Scans.** Turns a crooked photo of a page into a straight PDF with searchable text.
- **Converts.** PDF to Word, Excel, PowerPoint and CSV, and Word, Pages, Excel, PowerPoint and many other files to PDF.
- **Pages, forms, notes, compression, passwords, PDF/A** and more.

## Three free checks, no account

Each one runs in your browser. The file is not uploaded.

- [Is the text really gone under a black box?](https://rekto.pt-pro.ch/black-box-test/)
- [What does your PDF say about you?](https://rekto.pt-pro.ch/what-your-pdf-says/) Author, program, dates, hidden notes.
- [Is this Swiss QR-bill valid?](https://rekto.pt-pro.ch/swiss-qr-bill-check/)

## Where your file goes

Nowhere. Documents are opened, changed and saved on your device.

You can check this yourself:

1. Open the editor once, then switch the internet off. Edit and save a PDF. Text recognition needs one run online first to save its data.
2. Look at the page's security policy: `connect-src 'self'`. The browser blocks connections to any other address.

There is a server for sign-in, payment and teams. It knows your email and how long your plan lasts. It does not receive documents.

## Free and paid

Free: editing text, your own drawn signature, pages, notes, forms, redaction, compression, password, scanning a photo.

Pro: PDF to Word, Excel, PowerPoint and CSV, text recognition in existing PDFs, document checks, certificate signatures, PDF/A. Everyone gets 3 free tries a month. Prices are on [the site](https://rekto.pt-pro.ch/#price). A payment on the site covers one month or one year and does not renew by itself.

## What it does not do yet

- Text does not reflow to the next line. You edit line by line.
- Complex tables sometimes need a manual touch in Excel.
- The iPhone, iPad and Mac apps are finished and waiting for App Store review. They are not in the store yet: https://rekto.pt-pro.ch/get/ always shows what you can install today.
- A signature legally equal to a handwritten one is not offered.
- The interface has 29 languages. Native speakers have not proofread them all yet, corrections are welcome.

## Test files

[`samples/`](samples) holds three versions of one made-up contract:

- `black-box-only.pdf`: a black rectangle over a line. Select it, copy, paste: the text is still there.
- `really-redacted.pdf`: the same line redacted in Rekto. There is nothing to copy.
- `bookmark-leak.pdf`: the line is gone from the page, but its words are still in the bookmarks. In January 2021 the European Commission's vaccine contract with AstraZeneca was readable this way.

Use them to see how your own tools behave.

## Report a problem

Open an issue and say what you did, what you expected, your browser, and which program made the PDF.

**Please never attach real contracts, invoices, signatures or IDs.** Issues are public. A made-up file that shows the same problem is perfect.

---

Rekto PDF · made in Lausanne by [PT-PRO](https://pt-pro.ch)
