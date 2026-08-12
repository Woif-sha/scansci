# Publisher access gotchas

Read this reference from the recovery workflow when a formal publisher download depends on institutional login, a live browser context, or a publisher-specific failure response. It changes the next action only for the matched evidence below.

## Session continuity

- Keep article navigation, institutional entry, federation return, and PDF activation on one execution surface, browser backend, and persistent publisher profile.
- Prove an Authenticated Publisher Session by reopening the target article and serving its formal full-text/PDF action. A successful login command, SSO completion, publisher-domain URL, or cookie count is insufficient.
- Start from the verified article/document URL and use its institutional entry. A generic WAYF/federation URL or direct PDF servlet may discard article, SeamlessAccess, local-storage, or transient-token context.
- Replay cookies through a plain HTTP client only when Route Evidence shows that the publisher route is cookie-complete. Keep the live browser for context-dependent routes.
- Treat MCP transport closure, dependency/import failure, sync-browser/async-loop incompatibility, and missing browser runtime as execution failures. They do not prove publisher denial or missing subscription access.

## Failure classifier

| Evidence | Conclusion | Next action |
| --- | --- | --- |
| MCP tool missing, transport closed, import error, or browser cannot launch before navigation | Runtime/capability failure | Repair or select one usable execution surface, then retry the preserved article step. |
| Article loads and asks for institution sign-in | Authentication required | Continue the institutional-access branch from the article page. |
| Article loads after institutional return but offers purchase/no full text | Subscription entitlement missing | Report the entitlement boundary; use library/purchase access rather than technical bypass. |
| Article loads but formal PDF action returns an auth wall, `403`, or challenge | Browser-state-dependent publisher access | Retry the formal control once in the same live context and capture the response/download. |
| Normal user browser works but the scansci profile fails | Automation/runtime/profile split | Reconcile the reusable profile, or ask for explicit authorization to use the working browser session. |
| Normal user browser and scansci profile fail alike | Publisher/network-side condition | Stop automated retries and report the smallest supporting evidence. |

Ordinary paywalls, authentication redirects, `401`/`403`, challenges, and timeouts continue through the general recovery workflow. A site-specific stop condition applies only when its exact evidence is present.

## IEEE Xplore `418`

Match this branch only when IEEE returns HTTP `418` or an IEEE page whose title/body identifies `Unable to Load Page`, `Unusual Traffic Detected`, or `Error 418`.

- Classify it as an IEEE risk response, not login success/failure, subscription entitlement, or HTTP `408` timeout.
- Stop further IEEE article, `stamp.jsp`, and `stampPDF` requests for the run. Preserve one diagnostic packet and leave the Paper Library unchanged.
- Do not rotate proxies, spoof fingerprints, copy cookies into direct HTTP requests, or poll the IEEE endpoints. Retry later at most once from the article page in the same visible persistent profile.
- If the article page recovers, resume the general publisher flow: in-page Institutional Sign In, institution round trip, return to the article, formal PDF control, capture, validate, and promote.
- If a normal browser check is needed, ask the user to observe it or explicitly authorize browser control. A normal-browser success isolates an automation/profile problem; the same `418` isolates a publisher/network-side condition.

An observed `408` remains a separate timeout diagnosis. Preserve its status line, URL, response headers or page title, and time before choosing a network recovery action.

## Evidence hygiene

Retain only the evidence that changes the branch: time, publisher, normalized identifier, requested URL, final URL, HTTP status when observable, page title/body signature, whether institutional return completed, and whether a PDF response/download was captured. Keep cookies, authentication headers, SAML assertions, credentials, and raw HAR files out of repository artifacts and user-facing output.
