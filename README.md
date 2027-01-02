# Fine print check

**Live site:** https://09-teokim-project-02-terms-and-conditions.netlify.app

A terms and conditions checker that runs in the browser. Give it a terms of service, privacy policy or Korean housing lease (전세·월세 계약서) and it highlights suspicious clauses, gives a risk score, and explains each one with a fairer wording and what you can do about it.

## Use it

Open the live site, or open `index.html` in a browser. There is nothing to install or build.

- Paste text, or open or drop a PDF, text or HTML file. Scanned PDFs without readable text are not supported.
- For a link, the page walks you through copying the text from that site, since browsers don't let it read other sites directly.

## What it covers

- Website terms in English, Korean, Japanese, Chinese, Spanish, French, German and Portuguese
- Korean housing leases, including common jeonse-fraud clauses
- A warning when it is given a contract type it has no rules for

## Notes

- Scanning happens in your browser, and the last text you scanned is kept in that browser's local storage.
- An internet connection is needed for PDFs (pdf.js loads from cdnjs) and for the web fonts.
- The "Ask Claude" second opinion only appears when the page runs as a Claude artifact. It is hidden elsewhere.
- This is pattern matching, not legal advice. A clean score doesn't make a contract safe.
