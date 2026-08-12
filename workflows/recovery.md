# Institutional access and recovery

Load this Support Workflow only for an explicit institutional-access/diagnostic request or when Route Evidence shows recovery would change the original search or download step. Login, diagnostics, and environment readiness are never standalone completion evidence.

Before session, browser, runtime, diagnostic, or temporary-file writes, read [`../conventions/storage.md`](../conventions/storage.md).

## 1. Preserve the retry point

Record the original User Route, blocked step, papers/query, completed work, source policy, failure evidence, and remaining postcondition. Ask only for information required to restore an absent retry point.

**Postcondition:** the exact original step can be retried without expanding scope or repeating an authorized queue/path confirmation.

## 2. Select the smallest branch

- `institutional_access`: paywall, expired or publisher-specific session, required institutional authentication;
- `diagnostics`: network, proxy, environment, browser, or runtime evidence determines the next action;
- `capability_gap`: no current capability can restore the step without violating source or storage policy.

Return ordinary no-results, closed/unknown OA status, or a single failed source with remaining allowed sources to the original workflow.

When the blocked step involves a publisher browser, institutional return, direct PDF endpoint, challenge page, or a publisher-specific failure response, read [`../gotchas/publisher-access.md`](../gotchas/publisher-access.md) before choosing the next action. Its exact-match stop conditions do not apply to unrelated publishers or ordinary paywalls.

**Postcondition:** concrete evidence supports one branch.

## 3. Establish publisher access

Run only for `institutional_access`.

Bind a current authentication capability suited to the publisher and institution. Keep login and download on one execution surface, browser backend, and persistent publisher profile. Resolve those identities before browser writes only when multiple runtimes/profiles are exposed or the existing session's owner is unclear. Prefer a scansci-owned browser/session that the downloader can reuse. A login in an unrelated system-browser profile is not reusable unless the Runtime Tool Schema exposes an explicit session-import capability.

Publisher sessions are domain-specific: an IEEE session does not authenticate ACM. Store publisher and institution state separately in the Scan Cache. The user completes SSO, CAPTCHA, OTP, or credentials in the visible login interface; automation remains idle on human-verification pages and never collects or repeats credentials.

Open the verified publisher article or document URL first. When access is required, activate the institutional entry exposed by that page, complete the publisher/institution round trip, and return to the same article context. Treat a publisher home page, a generic federation page, or a populated cookie jar as intermediate evidence only.

When Route Evidence reports synchronous Playwright inside an active asyncio loop, restarting the same MCP version or installing a browser does not change that boundary. Use an available scansci execution surface outside the loop, or report a Capability Gap; do not modify upstream code unless requested.

**Postcondition:** Route Evidence shows the reusable session can reopen the target article and expose its formal full-text/PDF action, not merely that login UI opened, SSO completed, or cookies were stored.

## 4. Acquire through the authenticated session

Retry the publisher article/PDF in the authenticated scansci session:

- ordinary paywall: session-cookie replay may be sufficient;
- browser-state-dependent access, authenticated `403`, or a challenge: keep the same live browser context, return to the publisher article, activate its formal `Download PDF` control, and capture the browser download event or PDF response;
- DOI redirect connection closure: resolve the verified direct publisher article/document URL and retry without the redirect.

Keep the user's source policy. Do not replace a requested publisher version with OA or a different source. Route the captured payload to the paper's Scan Cache owner, then apply the storage convention's promotion gate. HTTP `200`, content type, a `.pdf` filename, or a browser download event alone is not success.

**Postcondition:** the blocked item has a verified formal PDF candidate or specific failure evidence.

## 5. Diagnose other failures

Run only for `diagnostics`. Use the smallest current capability that distinguishes the next action. Diagnose the original failure; avoid general health checks and silent fallback. Keep transport/runtime, authentication, subscription entitlement, publisher response, and network risk as separate conclusions. Execute only reversible recovery already authorized within the task.

**Postcondition:** the failure is repaired or converted into one specific user action, Capability Gap, or viable retry.

## 6. Return and retry

Restore the saved User Route and retry its exact blocked step with the original papers, query, source policy, Search Depth, queue, and local configuration. The original workflow classifies completion.

Report only the recovery conclusion, required action, and retry outcome. The Support Workflow ends after control returns to the original route and that route has an honest final status.
