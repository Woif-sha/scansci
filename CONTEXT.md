# Academic Evidence Acquisition

This context defines the language used to describe scansci's user-facing academic search and PDF acquisition boundaries.

## Language

**User Route**:
A natural-language task contract with one user-recognizable outcome. A route may select one MCP tool or orchestrate several tools without exposing that choice to the user.
_Avoid_: Tool route, MCP route

**Support Workflow**:
An institutional-access or diagnostic workflow that restores a User Route and then returns control to it. It is not a successful end result by itself.
_Avoid_: User route, terminal task

**Paper Library**:
A user-configured local directory whose root contains only verified final paper PDFs and, when nested, the single configured Scan Cache directory.
_Avoid_: Cache, candidate directory, publisher workspace

**Scan Cache**:
A distinct user-configured logical location containing per-identifier candidates and metadata, sessions, runtime state, run diagnostics, quarantine, and indexes. It may be one named child of the Paper Library but never the same directory.
_Avoid_: System-selected cache location

**Download Candidate**:
A source payload held under the Scan Cache until format, identity, and requested source/version evidence satisfies the promotion gate.
_Avoid_: Final PDF, successful HTTP response

**Promotion**:
The move of one verified Download Candidate into the Paper Library as the unique final paper PDF.
_Avoid_: Copying run outputs, trusting a `.pdf` suffix

**Authenticated Publisher Session**:
A publisher-domain-specific session established in a browser/profile the acquisition capability can reuse. Institution SSO may help establish it but does not make sessions interchangeable across publishers.
_Avoid_: Generic institution login, system-browser login without import evidence

**Explicit Local Configuration**:
A path or setting chosen through conversation and stored only in the user's local scansci configuration. It is not part of the portable Skill definition.
_Avoid_: Skill default, repository configuration

**Search Depth**:
A user-visible minimum process contract for literature discovery. It governs the required search evidence and stopping rule, but never guarantees that a fixed number or every relevant work will be found.
_Avoid_: Result count, completeness guarantee

**Quick Search**:
A Search Depth for rapid orientation or a small representative candidate set, using the shortest process that still verifies delivered identities and access status.
_Avoid_: Shallow search, unverified search

**Standard Search**:
The default Search Depth for ordinary literature discovery, requiring an auditable plan, query check, verified candidates, access status, and an explained stopping point.
_Avoid_: Default search, normal search

**Systematic Search**:
An explicitly requested Search Depth that executes a reproducible, domain-appropriate retrieval protocol and reports any incomplete source coverage. It prepares evidence for later review work but is not itself a systematic review.
_Avoid_: Systematic review, completeness guarantee

**Search Summary**:
An agent-shaped conversational synthesis of literature search results, completion status, and material limitations, adapted to the user's request. It has no fixed schema and is not a persisted result artifact.
_Avoid_: Search Receipt, audit log, fixed report

**Search Completion Status**:
The outcome class determined by required search sources and quality gates: `complete` when all required work succeeds, `complete_with_limits` when optional coverage fails or a declared resource boundary stops further discovery, and `incomplete` when any required source or gate fails.
_Avoid_: Result count, download status

**Runtime Tool Schema**:
The MCP tool definitions exposed to the agent in the current session and the sole source for executable facts such as available tools, names, parameters, defaults, enums, capability descriptions, and return contracts.
_Avoid_: Static tool manual, cached tool inventory

**Orchestration Contract**:
The stable Skill-authored policy for completing a User Route, including sequencing, pause boundaries, source priorities, quality gates, completion evidence, and failure handling, independent of current MCP tool mechanics.
_Avoid_: Tool manual, parameter reference

**Capability Requirement**:
A semantic capability and verifiable postcondition that binds one Orchestration Contract step to a compatible tool selected from the Runtime Tool Schema.
_Avoid_: Hard-coded tool name, preferred-tool alias

**Runtime Binding**:
The agent-owned selection of one or more currently available tools that best satisfies a User Route and its Capability Requirements without making internal tool choice a user decision.
_Avoid_: User tool selection, preferred-tool list

**Capability Gap**:
A runtime condition where no available tool or tool composition can satisfy a User Route's Capability Requirements; any resulting limitation and partial completion status must be stated explicitly to the user.
_Avoid_: Silent degradation, best-effort completion

**Route Evidence**:
The user-visible evidence the agent interprets against an Orchestration Contract to decide whether a User Route is complete; MCP output supplies evidence but does not make the judgment.
_Avoid_: Tool success, MCP conclusion
