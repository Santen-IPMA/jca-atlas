# JCA Atlas

A static site for reading the EU joint clinical assessments (JCAs) published under the HTA Regulation (EU) 2021/2282. It shows the published reports in structured views, and every claim links to the report page it comes from, with the passage highlighted.

**Live site: https://santen-ipma.github.io/jca-atlas/**

## Views

- **PICOs**: every PICO of every assessment, with comparator, evidence, assessors' conclusion and source page
- **Methods**: each analysis the developer submitted, with the assessors' verdict and objections
- **Gaps**: what each JCA leaves without a usable result, traced from the scope to the assessors' words
- **Regulatory & HTA**: EMA, the JCA, G-BA and HAS for each medicine, and how the JCA feeds national HTA
- **Pipeline**: every JCA in the Commission's tracker (published, ongoing, discontinued) and medical devices

## AI assistant (placeholder)

The question box on the landing page is a placeholder. It is not connected to any model, and nothing typed there leaves the browser. It is reserved for an assistant that will use a Santen-approved internal model API and answer from the same documents, with each claim linked to its source page. The endpoint goes in `ASK_ENDPOINT` in `index.html`, which is empty for now.

## Run and publish

No build step and no dependencies. Open `index.html` through any static web server, or publish it with GitHub Pages: repository Settings → Pages → Deploy from a branch → `main`, folder `/ (root)`.

Everything is served from the site itself: fonts in `fonts/`, the PDF viewer in `vendor/pdfjs/`. The page makes no calls to other services.

## Contents

```
index.html      the site, with the structured data embedded
corpus.json     page text of the documents, for search and highlighting
pdf/            the source documents, unchanged
fonts/          Plus Jakarta Sans and Geist Mono (SIL Open Font License)
vendor/pdfjs/   PDF.js 3.11.174 (Apache License 2.0)
```

Files larger than 3.4 MB (`corpus.json` and five reports) are stored as `.part1`, `.part2`, … and joined by the page when it loads them; the bytes are unchanged.

The data is a snapshot; it is not updated automatically.

## Sources and licence

Compiled from public sources only; see `NOTICE.md`. Code MIT, structured data CC BY 4.0. Independent tool, not affiliated with or endorsed by the European Commission, the HTA Coordination Group or any national agency.
