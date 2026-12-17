PDF.js 6.5.438 (Mozilla, Apache-2.0 - see LICENSE), the "legacy" build from the
pdfjs-dist npm package, which also runs on older iPhones:

    legacy/build/pdf.min.mjs        -> pdf.min.js
    legacy/build/pdf.worker.min.mjs -> pdf.worker.min.js

Renamed to .js so every server sends them as JavaScript. Loaded only when a PDF
is imported (js/pdf.js). To update: npm pack pdfjs-dist@<version>, copy the
same two files, and change the version above.
