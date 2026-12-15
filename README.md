# Money Bookie

Personal monthly money planner: money in, money out, plan vs actual.

Single-page web app (`index.html`). Data is stored in the browser that opens it. Optional PIN encrypts it on the device (AES-GCM, key from PIN via PBKDF2). Optional sync keeps an encrypted copy in a private GitHub Gist of the user, so phone and computer share the same data. `vendor/` holds pdf.js for reading card statements in the browser.

Live: https://mintchocc.github.io/money-bookie/
