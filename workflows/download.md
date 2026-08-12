# PDF acquisition workflow

This workflow covers known identifiers, a single title, and citation lists. Search results enter only after the user selects a finite set.

## Known identifiers

### 1. Form the request set

**Capability Requirement:** Recognize DOI, DOI URL, arXiv ID, and PMID values. Safely normalize outer whitespace, URL wrappers, full-width punctuation, and Unicode hyphens while retaining the mapping from original input to normalized value.

**Postcondition:** Classify every input as verified, invalid, or unresolved. Continue valid items in a mixed set; one bad item never blocks the rest. A finite identifier set explicitly supplied by the user needs no second item confirmation.

Apply only format repairs that preserve meaning. If repair would require guessing identifier characters, mark the item unresolved and state the missing evidence.

## Single title and citation lists

Input may be one title or a file/pasted mixture of titles, APA citations, BibTeX, and DOI values. Resolve a single title as one exact bibliographic record. If the input is only a finite identifier set, use the known-identifier branch without queue confirmation.

### 1. Parse entries

**Capability Requirement:** Bind available Runtime Tool Schema capabilities to split the input into traceable entries while retaining each original-to-parsed mapping.

**Postcondition:** Every original entry maps to exactly one record for verification or an explicit invalid result; parser-level success never replaces per-item evidence.

### 2. Complete and verify identities

**Capability Requirement:** Discover missing bibliographic facts and verify identity by DOI, PMID, arXiv ID, or a corroborated combination of title, authors, year, and scholarly records.

Classify entries as:

- verified: identity evidence is sufficient for the download queue;
- invalid: the input is not a usable literature record;
- unresolved: it may be a paper, but current evidence cannot identify it uniquely.

**Postcondition:** The actual queue contains only verified items. Preserve invalid and unresolved entries for final delivery. One failure never blocks other verified items.

## Shared download contract

Before any local side effect, read [`../conventions/storage.md`](../conventions/storage.md). It is the sole artifact-routing contract.

### 1. Establish local storage

**Capability Requirement:** Read the actual Paper Library and Scan Cache paths from local scansci configuration and read the separate explicit-confirmation marker. The portable Skill never stores, infers, or illustrates a user's absolute paths.

The marker contains only:

```json
{
  "schema_version": 1,
  "paper_library_explicit": true,
  "scan_cache_explicit": true
}
```

Actual paths remain only in local MCP configuration; the marker never duplicates them. The user chooses two distinct logical locations. The Scan Cache may be one named child of the Paper Library.

Evaluate each location independently:

- If its marker is `true`, reuse the configured location.
- If its marker is `false` or absent and the path is a built-in default, ask the user to choose that location before the first download.
- If its marker is `false` or absent and the path is non-default, show it once for confirmation or replacement.

Combine all unresolved locations into one prompt. This covers `{false,false}`, mixed default/non-default paths, and a single previously confirmed location without re-asking confirmed values.

A user choice or confirmation authorizes the corresponding local configuration and marker update without another confirmation. If the Runtime Tool Schema cannot inspect or update the required state, report the Capability Gap and stop before file side effects.

**Postcondition:** Local configuration supplies both real paths, each explicit state is verifiable, and the locations satisfy the storage convention; otherwise downloading does not begin.

### 2. Confirm the side-effect boundary

**Capability Requirement:** Determine whether the original request already authorizes the actual download set. For a queue created by title resolution, list parsing, or search selection, show the final verified items, count, and Paper Library, then obtain one confirmation for that set.

**Known identifiers:** The finite set supplied by the user is already authorized. Continue after storage is established.

**Single title and citation lists:** Confirm once after parsing and identity verification. The confirmation covers the real queue, not an already explicit storage path. If the user edits the queue, the edited set becomes the authorized boundary.

**Postcondition:** The known-identifier set has original authorization, or the generated queue has one explicit confirmation. No new item enters without authorization.

### 3. Acquire PDFs

**Capability Requirement:** Bind current Runtime Tool Schema capabilities to each verified identifier. Honor an explicitly requested or rejected source. Otherwise prioritize formal publishers and scholarly sources, using institutional access when required, then OA and other currently exposed legal capabilities. This is a category priority, not a static tool list. A publisher-only or no-OA request forbids tools whose source fallback cannot be constrained.

For a formal publisher route, start from the verified article or document URL and preserve that page context. A direct PDF URL is usable only when Route Evidence shows it returns the requested PDF in the current session. If it returns an authentication wall, challenge, HTML, or a browser-dependent response, preserve the blocked item and enter [`recovery.md`](recovery.md); do not race adjacent login or PDF endpoints as substitutes for the article flow.

Route all candidates and run artifacts to the Scan Cache. Promote exactly one PDF only after the storage convention's validation gate succeeds.

Preserve per-item identity and outcome. One failure never cancels other valid items, and invalid or unresolved items are not retried.

If Route Evidence shows that a paywall, institutional authentication, network, proxy, environment, or runtime problem blocks acquisition and recovery would change the next action, read [`recovery.md`](recovery.md). Preserve the item, attempted source categories, failure evidence, and this step's postcondition. Retry this step after recovery; login or diagnostics are not download success.

**Postcondition:** Every verified item has success or failure Route Evidence. A successful item has one usable, verified final PDF in the Paper Library and no new cache/runtime artifact beside it. Record any unmet capability or access condition as a Capability Gap.

### 4. Deliver outcomes

**Capability Requirement:** Interpret each input's Route Evidence into an actionable per-item result, using file availability and final location as success evidence.

Report:

- success: normalized identifier and final PDF path;
- failure: identifier, conclusion, and only the necessary user action;
- invalid or unresolved: original input, current classification, and missing evidence.

**Postcondition:** Every input has a determinate result and every success path is usable. Label mixed outcomes as partial completion and retain invalid/unresolved list entries.
