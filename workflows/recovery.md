# Institutional access and recovery

This file defines Support Workflows. Load it only on an explicit institutional-access/diagnostic request or when Route Evidence shows recovery would change the next action. Ordinary search and download routes do not preload it. Login, diagnostics, and environment readiness are never standalone completion evidence.

## 1. Preserve recovery context

**Capability Requirement:** Record the original User Route, blocked step, relevant papers or query, completed work, failure evidence, and remaining postcondition. For explicit recovery requests, identify the search or PDF outcome the recovery is meant to restore.

**Postcondition:** The Support Workflow has a retry point. Without an original-task context, ask only for the minimum information needed to define one.

## 2. Select a recovery branch

**Capability Requirement:** Interpret the blocked step's evidence and choose the smallest Support Workflow that can restore it, or establish a Capability Gap in the current Runtime Tool Schema.

- `institutional_access`: paywall, expired login, required institutional authentication, or an explicit institutional-access request;
- `diagnostics`: network, proxy, environment, or runtime failure where diagnosis determines a repair or alternative;
- `capability_gap`: no current capability can restore the blocked step.

Return ordinary no-results, closed/unknown OA status, a single source failure, or a route with remaining higher-priority sources to the original workflow instead of widening into recovery.

**Postcondition:** The branch is supported by concrete failure evidence, or an evidence-backed Capability Gap is ready to report.

## 3. Restore institutional access

Run only for `institutional_access`.

**Capability Requirement:** Bind an authentication capability suited to the paper, publisher, or institution from the Runtime Tool Schema and open the required login interface directly. Tell the user exactly what to do there and when to return. Credentials stay in the login interface; never collect, store, or repeat them in conversation or the Skill.

Honor an explicitly requested access source. Otherwise preserve the download workflow's source priority without hard-coding a login tool or institution as the default.

**Postcondition:** Route Evidence shows the authenticated session can serve the blocked step, or authentication has a clear failure/Capability Gap. Opening the interface or completing a login action is not completion of the original task.

## 4. Diagnose failures

Run only for `diagnostics`.

**Capability Requirement:** Select the smallest current Runtime Tool Schema capability that distinguishes the next action for the network, proxy, environment, or runtime failure. Diagnose only the original failure; do not expand an ordinary error into a general health check or hide it with silent fallback.

Report the conclusion and necessary action. Pause when the user must change an external network, grant authority, or choose configuration. Execute only reversible recovery actions already authorized within the task.

**Postcondition:** The failure is repaired or converted into a specific user action, Capability Gap, or viable action in the original workflow.

## 5. Return and retry

**Capability Requirement:** Restore the saved User Route context, retry the exact blocked step, and return new Route Evidence to the original workflow.

Reuse the original papers, query, source preference, Search Depth, download queue, and local configuration. Do not re-confirm an authorized set or path, and do not expand scope during recovery.

Let the original workflow classify the retry:

- search returns to Search Completion Status and Search Summary;
- PDF acquisition returns to per-item success, failure, unresolved status, and final paths;
- an unmet postcondition returns partial results and a Capability Gap.

Report only the diagnostic conclusion, required action, and retry result. The Support Workflow ends only after control returns to the original User Route and that route has an honest final status.
