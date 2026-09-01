# Upstream and MCP maintenance

Load this workflow only when the user explicitly invokes `$scansci` without supplying a literature, download, access, or diagnostic request. The invocation is the maintenance request; proceed without asking for confirmation.

Maintain the existing `Rimagination/scansci-pdf` checkout and the MCP clients already configured to use it. This workflow never clones a second checkout, chooses a new source directory, overwrites local work, edits tracked MCP configuration in the upstream checkout, or installs the MCP into an unrelated client.

## 1. Resolve the existing installation

Inspect installed-package metadata and existing MCP registrations to resolve:

- the registered `scansci-pdf` executable;
- the Python environment that owns it;
- the editable project location;
- the MCP clients and scopes that already reference it.

Use the editable project location as the sole source checkout. Confirm that it is a Git repository whose `origin` identifies `Rimagination/scansci-pdf`. If the metadata is absent, registrations disagree on different installations, or the package is not backed by an editable checkout, stop and report the exact ambiguity. Do not clone or infer a replacement directory.

**Postcondition:** one existing upstream checkout, Python environment, executable, and set of configured clients are identified.

## 2. Inspect upstream safely

Capture the current commit, declared package version, branch, worktree status, and remote configuration, then fetch `origin` and its tags. Compare the checked-out branch with its upstream using ancestry, not commit counts alone.

- Clean and strictly behind: eligible for `--ff-only` update.
- Already equal: keep the checkout unchanged.
- Dirty, diverged, detached, or on a branch without a matching upstream: preserve it and report the condition; do not stash, reset, switch branches, merge, rebase, or pull.

Summarize the incoming commits and changed paths before mutation.

**Postcondition:** the checkout is classified as current, safely fast-forwardable, or preserved with a specific blocker.

## 3. Update and synchronize the installation

For a safely fast-forwardable checkout, update it with `--ff-only`. Reinstall from that same checkout into the owning Python environment as an editable package with the configured browser extra (`python -m pip install --upgrade -e "<checkout>[cloakbrowser]"`). Also reinstall when the checkout is current but installed version or editable source metadata does not match it.

On Windows, a running stdio MCP process may lock the console executable. Only when installation is required, stop processes whose executable or command line exactly matches the resolved `scansci-pdf` MCP command; leave their parent applications and unrelated Python processes running. Retry the installation once after those exact processes exit. Preserve and report any failure that remains.

Synchronize only existing client registrations. Their effective command must resolve to the newly installed executable and retain the `run` argument. Prefer local/user configuration over changing a tracked project `.mcp.json`. When multiple scopes merely resolve to the same executable, preserve the tracked configuration and report the client warning rather than changing upstream files.

**Postcondition:** the updated checkout, editable package, executable, and existing MCP registrations resolve to one installation.

## 4. Verify and report

Verify all of the following with fresh processes:

- checkout `HEAD` equals its fetched upstream and the worktree remains clean;
- installed version equals the checkout's declared version and the imported module path is inside that checkout;
- Python dependency checking reports no broken requirements;
- a fresh stdio MCP session initializes and returns a valid, nonempty tool schema;
- each configured client with a health-check command can connect to the resolved executable.

Report the before/after version and commit, a concise functional summary of upstream changes, client connectivity, and any process restart needed for an already-open agent to reload the new MCP server. When no update exists, report that the source is current together with the installation and connectivity result.

**Postcondition:** the user knows whether an update occurred and has evidence that the existing MCP installation is current and reachable, or one precise blocker with all local work preserved.
