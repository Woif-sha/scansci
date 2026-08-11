# Local storage convention

Read this file before any PDF-acquisition or recovery step writes local files. Real absolute paths remain only in local scansci configuration.

## Invariants

- **Paper Library** and **Scan Cache** are distinct logical locations. The Scan Cache may be a single named child of the Paper Library; it is the only permitted non-paper entry there.
- The Paper Library root contains only verified final paper PDFs. No candidate, partial transfer, alternate source, index, manifest, diagnostic, session, browser profile, or runtime directory belongs there.
- Every intermediate artifact has one cache owner: paper identity, session, runtime, run, quarantine, or index.
- Promotion moves one verified candidate into the Paper Library. Do not keep a second final-PDF copy in a run directory.

## Canonical layout

```text
<Paper Library>/
├── <verified final paper>.pdf
└── <Scan Cache>/                 # only when nested
    ├── by-id/<identifier-key>/   # metadata, candidates, verification, receipt
    ├── sessions/
    │   ├── publishers/<publisher>/
    │   └── institutions/<institution>/
    ├── runtime/                  # browser, Tor, temporary transfers
    ├── runs/<run-id>/            # manifest, logs, diagnostics, screenshots
    ├── quarantine/               # HTML-as-PDF, corrupt or rejected payloads
    └── indexes/                  # DOI index, source-health databases
```

Use a reversible filesystem-safe key: `doi_` plus percent-encoded DOI, `arxiv_` plus normalized arXiv ID, or a stable hash when no authoritative identifier exists.

## Routing

| Artifact | Destination |
| --- | --- |
| Per-paper metadata and unverified candidates | `by-id/<identifier-key>/` |
| Publisher/institution cookies and browser state | `sessions/` |
| Browser, Tor, `.part`, and transfer state | `runtime/` |
| Batch manifests, logs, JSON, and screenshots | `runs/<run-id>/` |
| HTML challenge pages, malformed or rejected payloads | `quarantine/` with the truthful extension |
| DOI/source indexes | `indexes/` |
| Verified final paper | Paper Library root |

When source policy rejects OA or another source, retain only the evidence needed to explain the rejection; do not download its PDF. If a disallowed or invalid payload already exists, route it to `quarantine/`, never the Paper Library.

## Promotion gate

A final PDF must have all applicable evidence: `%PDF-` signature, nontrivial size, successful parser open, expected DOI or corroborated title/authors, requested source/version, and a usable final filename. HTML, a `200` response, or a `.pdf` suffix is insufficient.

Run tools with their working/output directory inside the Scan Cache. If a capability would place Tor, indexes, diagnostics, or a publisher workspace beside final papers and cannot redirect them, use another compatible capability or report a Capability Gap. Move only the verified final PDF to the Paper Library; if promotion requires a copy, remove the cache copy after the final file is verified.

**Postcondition:** the Paper Library root has no new entry except verified final PDFs and, when nested, the single configured Scan Cache directory.
