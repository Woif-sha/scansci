---
name: scansci
description: Search, verify, and acquire academic literature with scansci.
disable-model-invocation: true
---

# scansci

Run only after explicit user invocation. This Skill covers academic literature discovery, bibliographic identity verification, and PDF acquisition. Paper reading, OCR, analysis, comparison, summarization, translation, review writing, and non-academic PDFs are out of scope.

## Orchestration contract

- Treat the current Runtime Tool Schema as the sole authority for executable tool facts. Bind each workflow's Capability Requirements to the available capabilities.
- Treat tool output as Route Evidence. Completion means the original User Route meets its postconditions; otherwise preserve useful partial results and state the Capability Gap.

## Dispatch

- Topic or author search, including search-then-download: read [`workflows/search.md`](workflows/search.md). Load the download workflow only after the user selects a finite set from the Search Summary.
- A single title, one or a finite set of DOI, DOI URL, arXiv ID, or PMID values, or a citation file/pasted list requested as PDFs: read [`workflows/download.md`](workflows/download.md). It routes the storage convention before file side effects.
- Explicit institutional access or diagnostics, or Route Evidence that authentication, network, proxy, environment, or runtime recovery would change the next action: read [`workflows/recovery.md`](workflows/recovery.md). It routes the storage convention before session or runtime writes, then returns to the original User Route.

Load only the workflow needed by the current route. Search, configuration, login, and diagnostics are intermediate work, not completion of the original request.
