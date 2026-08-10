# Literature search workflow

Topic and author searches share this workflow. Search Depth is a minimum process contract, not a fixed result count or completeness guarantee. Deliver an adaptive conversational Search Summary; do not create a fixed schema, pagination contract, sort order, or persisted receipt.

## 1. Set scope and Search Depth

**Capability Requirement:** Extract the topic or author, research boundaries, date range, intended use, and speed/coverage preference. Decide whether missing information would materially change the query boundary.

- For clear scope, briefly state the interpreted scope and search immediately.
- Ask only for a missing boundary that would materially change the query.
- When no date range is given, prioritize the latest three years while retaining foundational or highly relevant older work when the task needs it.

Choose a cumulative minimum process:

- **Quick Search:** Use for explicit rapid orientation or a small representative set. Take the shortest path that still verifies delivered identities and OA status.
- **Standard Search:** Default. Define a plan, check the query, cover task-required sources, verify identities and OA status, and explain the stopping point.
- **Systematic Search:** Use only when explicitly requested. Run a reproducible, domain-appropriate retrieval protocol, record the actual query boundary and required-source coverage, and state gaps. It prepares evidence; it is not a systematic review.

**Postcondition:** The query boundary is executable and Search Depth is explicit, or the workflow is paused at the one user choice that materially changes scope.

## 2. Plan sources and quality gates

**Capability Requirement:** Select required sources, optional sources, and quality gates from the task, field, and current Runtime Tool Schema. Consider IEEE, ACM, other formal scholarly databases, publisher records, and OA sources as task-dependent categories, never as a fixed count or static tool list.

Quality gates cover query relevance, identity verification for delivered candidates, OA status required by the selected Search Depth, and actual coverage of required sources. Systematic Search also requires a protocol and source rationale that can be restated in the conversation.

**Postcondition:** Every required source and quality gate has a rationale and observable completion evidence. Record any requirement unsupported by the Runtime Tool Schema as a potential Capability Gap rather than silently substituting it.

## 3. Classify search scale

**Capability Requirement:** Run enough initial retrieval to classify the query by its next action:

- `narrow`: verify the small result set and expand only when needed;
- `workable`: continue with the plan;
- `broad`: preserve scope, split into query families, then merge and deduplicate;
- `revise_query`: pause for one material scope correction.

Only `revise_query` changes the user's scope. Handle `broad` internally instead of delegating query design to the user.

**Postcondition:** The query follows an executable `narrow`, `workable`, or `broad` path, or the single required scope correction is explicit.

## 4. Resolve author identity

Run only for author searches.

**Capability Requirement:** Distinguish author entities with affiliation, field, name variants, collaborators, and publication evidence. Continue on an unambiguous match. When several candidates remain plausible, show only the evidence needed for the user to choose; rank alone is not identity.

**Postcondition:** The search is bound to one sufficiently supported author entity, or attribution pauses until the user resolves the ambiguity.

## 5. Search, verify, and locate OA status

**Capability Requirement:** Execute the plan, merge and deduplicate records, then determine bibliographic identity and OA status separately for every candidate to be delivered.

Prefer DOI, PMID, or arXiv ID for identity. Without an authoritative identifier, combine title, authors, year, and independent scholarly records. Keep unresolved records separate from verified candidates and state the missing evidence.

OA status is independent: `open`, `closed`, and `unknown` do not change a verified identity. Closed or unknown access is not a search failure.

**Postcondition:** Every delivered candidate has a verified identity and separate OA status; unresolved identities are listed separately.

When authentication, network, proxy, environment, or runtime failure blocks a required source and recovery would change the search, read [`recovery.md`](recovery.md). Preserve the query, Search Depth, unfinished required sources, and quality gates; retry the blocked search step after recovery.

## 6. Stop and classify completion

**Capability Requirement:** Stop against Search Depth, required sources, quality gates, marginal discovery value, and declared resource limits. Never substitute a result count for process completion.

Use exactly one Search Completion Status:

- `complete`: all required sources and quality gates succeeded;
- `complete_with_limits`: required work succeeded, but optional coverage failed or a declared time, access, or cost boundary stopped further discovery;
- `incomplete`: any required source or quality gate failed.

**Postcondition:** Evidence supports the status, stopping reason, and material limitations. Tool success, a large result set, or closed OA status alone cannot determine completion.

## 7. Deliver and hand off downloads

**Capability Requirement:** Synthesize verified candidates, OA status, completion evidence, and limitations into a Search Summary shaped to the user's goal. For combined requests, preserve the selection boundary and hand only the chosen set to PDF acquisition.

Emphasize useful verified candidates, identity or author-resolution evidence, OA status, Search Completion Status, stopping reason, and material limits. Adapt detail and structure to the request instead of enforcing a report template.

For search-then-download, deliver the Search Summary and wait for a finite selection. Then read [`download.md`](download.md). Pass verified identifiers through the known-identifier branch; resolve selected items without identifiers through the title/list identity boundary. Search does not authorize downloading every candidate.

**Postcondition:** A search-only route ends with a usable Search Summary. A combined route enters PDF acquisition only after selection and completes on final PDF outcomes, not search success.
