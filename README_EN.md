# scansci

[简体中文](README.md) | English

`scansci` is a lightweight, manually invoked Agent Skill for academic literature discovery, bibliographic identity verification, and PDF acquisition. It orchestrates capabilities exposed by the separate `scansci-pdf` MCP server; the Skill is named `scansci`, while `scansci-pdf` refers to the MCP/upstream project.

## Scope

The Skill loads one of four workflows on demand:

- Bare-invocation maintenance: `$scansci` alone checks the existing `scansci-pdf` checkout for upstream changes, safely fast-forwards it, and synchronizes configured MCP clients.
- Topic or author search with Quick Search, Standard Search, or explicitly requested Systematic Search, including identity verification, OA status, and Search Completion Status.
- PDF acquisition from a finite DOI, DOI URL, arXiv ID, or PMID set, or from a title/citation list containing titles, APA citations, BibTeX, and DOI values.
- Institutional access and targeted recovery, loaded only when explicitly requested or needed by Route Evidence, followed by a retry of the original search/download route.

Paper reading, OCR, full-text extraction, analysis, comparison, summarization, translation, review writing, citation-format export, Zotero management, and non-academic PDFs are outside this Skill.

## Invocation

Select or invoke `scansci` explicitly in Codex, then provide a topic, author, paper identifier, title, or citation list. Invoking `$scansci` without an additional task checks and synchronizes the existing upstream checkout and MCP installation. `disable-model-invocation: true` prevents ordinary academic discussion, DOI text, or adjacent tasks from starting it automatically.

Interaction boundaries:

- A finite identifier set supplied by the user downloads without a second item confirmation.
- A queue produced by title/list resolution contains only verified identities and is confirmed once with its count and Paper Library.
- Search-then-download first delivers a Search Summary, waits for a finite selection, and only then loads PDF acquisition. Search never authorizes downloading every candidate.
- Login and diagnostics are recovery steps. They return to the original task; tool success alone is not User Route completion.

## Local storage

Verified final PDFs go to the root of the user-selected Paper Library. Candidates, sessions, browser/Tor runtime, run diagnostics, quarantined responses, and indexes go to a distinct Scan Cache. The Scan Cache may be one named child of the Paper Library but cannot be the same directory. Real paths exist only in local `scansci-pdf` MCP configuration; neither the portable Skill nor this repository stores personal absolute paths.

The local confirmation marker contains only `schema_version`, `paper_library_explicit`, and `scan_cache_explicit`; it never copies real paths. Path confirmation lives in [`workflows/download.md`](workflows/download.md), while [`conventions/storage.md`](conventions/storage.md) is the sole artifact-routing contract.

Built-in default paths require a user choice before the first download. Existing non-default paths are confirmed or replaced once, then reused.

Institutional access prefers a scansci session the downloader can reuse. Publisher sessions do not cross domains; the user completes credentials and verification only in the visible login interface. Cookie replay may serve ordinary paywalls, while Cloudflare-protected downloads stay in the same live browser context and activate the publisher's formal download control. See [`workflows/recovery.md`](workflows/recovery.md).

Formal publisher acquisition starts from the verified article page and keeps in-page institutional login, the return to the article, the formal PDF control, and response capture on one execution surface and persistent publisher profile. Conditional publisher/runtime failure classification lives in [`gotchas/publisher-access.md`](gotchas/publisher-access.md). Its IEEE `418` stop applies only to exact `Unable to Load Page`/`Unusual Traffic Detected` evidence and does not alter ordinary recovery for other publishers.

## Structure

```text
scansci/
├── SKILL.md                 # manual boundary, runtime contract, minimal dispatch
├── workflows/
│   ├── maintenance.md       # upstream and MCP maintenance on a bare invocation
│   ├── search.md            # topic/author search and download handoff
│   ├── download.md          # identifiers, citation lists, shared download contract
│   └── recovery.md          # institutional access and targeted recovery
├── conventions/
│   └── storage.md           # sole Paper Library/Scan Cache routing convention
├── gotchas/
│   └── publisher-access.md  # session continuity, failure classes, IEEE 418 exception
├── CONTEXT.md               # maintainer glossary; absent from the runtime path
├── AGENTS.md                # repository collaboration rules
└── docs/agents/             # issue, label, and domain-document conventions
```

`SKILL.md` points only to the workflow needed by the current request. `CONTEXT.md` supports maintenance and design discussions but is not referenced by the runtime entry, keeping ordinary invocations lean.

## Design rules

- Runtime Tool Schema is the sole authority for tool capabilities, names, parameters, defaults, and return contracts.
- Workflows define stable Capability Requirements, confirmation boundaries, postconditions, and Route Evidence without binding to volatile tool implementations.
- Search Summary adapts to the user's goal; there is no fixed result schema or persisted search receipt.
- Capability Gaps remain explicit and preserve useful partial results instead of silently claiming completion.
- Structure grows only under observed pressure. This compact layout loads workflows and one storage convention on demand; it has no routing manifest, synchronization script, or acceptance scaffold.

## Development and license

This repository derives from [`Rimagination/scansci-pdf/skill`](https://github.com/Rimagination/scansci-pdf/tree/master/skill) at upstream commit [`a4f4d2a`](https://github.com/Rimagination/scansci-pdf/commit/a4f4d2a970e8e95eb1878933c339ba8579d0e7d1). Specifications and work items live in this repository's GitHub Issues.

Commit only the Skill definition, required agent configuration, licensing, and concise project documentation. Do not commit papers, downloaded files, citation exports, credentials, cookies, caches, research notes, or other generated artifacts. The project retains Apache License 2.0; users remain responsible for applicable law, publisher terms, and institutional-access policies.
