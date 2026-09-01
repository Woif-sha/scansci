---
name: scansci
description: Search, verify, and acquire academic literature with scansci; a bare invocation maintains its scansci-pdf MCP.
disable-model-invocation: true
---

# scansci

Run only after explicit user invocation. This Skill covers academic literature discovery, bibliographic identity verification, PDF acquisition, and bare-invocation maintenance of its existing `scansci-pdf` MCP installation. Paper reading, OCR, analysis, comparison, summarization, translation, review writing, and non-academic PDFs are out of scope.

## Orchestration contract

- Treat the current Runtime Tool Schema as the sole authority for executable tool facts. Bind each workflow's Capability Requirements to the available capabilities.
- Treat tool output as Route Evidence. Completion means the original User Route meets its postconditions; otherwise preserve useful partial results and state the Capability Gap.

## Dispatch

- A bare `$scansci` invocation with no literature or diagnostic request: read [`workflows/maintenance.md`](workflows/maintenance.md). The bare invocation authorizes safe upstream inspection, fast-forward update, and synchronization of existing MCP registrations; it does not authorize cloning a replacement checkout or discarding local work.
- Topic or author search, including search-then-download: read [`workflows/search.md`](workflows/search.md). Load the download workflow only after the user selects a finite set from the Search Summary.
- A single title, one or a finite set of DOI, DOI URL, arXiv ID, or PMID values, or a citation file/pasted list requested as PDFs: read [`workflows/download.md`](workflows/download.md). It routes the storage convention before file side effects.
- Explicit institutional access or diagnostics, or Route Evidence that authentication, network, proxy, environment, or runtime recovery would change the next action: read [`workflows/recovery.md`](workflows/recovery.md). It routes the storage convention before session or runtime writes, then returns to the original User Route.

Load only the workflow needed by the current route. Search, configuration, login, and diagnostics are intermediate work, not completion of the original request.
