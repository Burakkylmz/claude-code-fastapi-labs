# M09 — Model Context Protocol (MCP)

**LAB 09 — External System Integration**

Bu modül, M04–M08 controlled agentic engineering workflow'una Model Context Protocol (MCP) ile ayrı bir sistemden bilgi alma yeteneği ekler. Claude Code bir synthetic ticket service'e bağlanır; approved Tool ile önerilen gereksinimi alır, kaynağını doğrular ve read-only engineering assessment hazırlar.

**External capability ≠ External authorization.** Bir Tool'un keşfedilmesi, çağrılması için insan onayı veya server-side yetki anlamına gelmez.

Training application: [Order Management API](https://github.com/Burakkylmz/order-management-api). Training materials bu repository'de; candidate MCP files yalnız approved disposable application working copy'de oluşturulur. M10 Order Cancellation implementation bu modülün kapsamında değildir.

## 1. Öğrenme hedefleri

- MCP Host, Client ve Server rollerini; JSON-RPC, protocol revision ve transport kavramlarını açıklamak.
- Tools, Resources ve Prompts arasındaki farkı anlamak.
- Explicit session configuration ile local stdio Server bağlamak, actual Tool discovery ve invocation doğrulamak.
- Connection approval, Tool permission ve server-side enforcement'ı ayırmak.
- Input validation, untrusted Tool result, prompt injection ve subprocess risklerini değerlendirmek.
- Business-level NOT_FOUND, permission denial ve connection failure'ı ayırmak.
- Human-approved local fallback provenance'ını live MCP evidence'dan ayrı kaydetmek.
- Source-backed requirement assessment, final integrity ve M10 handoff oluşturmak.

## 2. Ön koşullar ve başlangıç durumu

[M08 LAB](../module-08/LAB.md) ve [M08 EXPECTED-OUTPUTS](../module-08/EXPECTED-OUTPUTS.md) actual accepted handoff contract'ı belirler.

```text
Accepted selected M07 baseline
+ Actual M08 H01–H17 and E1–E4 evidence
+ Approved cleanup of both temporary fixtures
+ Fourteen verified retained configuration files
+ Final integrity and actual G4 human acceptance
= Candidate M09 starting point
```

PRIMARY: actual accepted M05 Order Discount feature local commit, separately authorized G5 record, prior verification ve actual accepted M06/M07/M08 chain. FALLBACK: yalnız already accepted M06 Order Confirmation fallback ve accepted M07/M08 continuation. [Pinned application reference](https://github.com/Burakkylmz/order-management-api/tree/17ce10a712f7e8088f87b9e52c97c6e714f33855) doğrudan M09 authorization değildir. Discount implementation fallback'te varsayılmaz. Pinned application LICENSE absent; usage/modification permission ayrıca gerekir.

- Approved disposable working copy; synthetic-only data, no production or secrets.
- Actual root/HEAD/branch/index/tracked byte hashes, fourteen prior file hashes, protected untracked/ignored inventory kaydedilir; .claude/mcp target directory absent.
- M08 two temporary fixtures absent; retained m08-settings.json and engineering_gate.py preserved but not loaded. Removed probe means old Hook is not a general protection policy.
- Installed Claude Code, MCP SDK, Python version, executable origin, lock and dependency integrity, protocol compatibility and observation method verified.
- Isolated SDK environment outside application repository prepared by human under separate authorization. No application pyproject.toml, uv.lock or .venv change. Runtime installation/download yok.
- Actual settings, trust, plugins, connector/server origins, hooks, Auto Memory, additional paths, inherited environment and permissions inspected. MCP Server process cannot inherit credentials or gain unapproved filesystem/network access.
- Human-only process, protocol/tool and hash observation records external to repository; no persistent LAB log file.

**Current readiness:** M08 content COMPLETE; actual M08 accepted runtime handoff NOT READY. Both inherited starting paths NOT VERIFIED. Missing prerequisite => BLOCKED. Content development can proceed without claiming runtime readiness.

## 3. MCP fundamentals

MCP, AI application ile tool/data provider arasında ortak interaction contract sağlar. MCP, LLM'in kendisi, database engine veya authorization system değildir. Host farklı server capabilities'i yönetir; external data tool result olarak model context'ine girer.

| Component | Responsibility |
|---|---|
| Host | AI application, context, user interaction, permissions and client management |
| Client | Protocol communication with corresponding Server |
| Server | Advertises capabilities and handles supported requests |
| Backend | Domain-specific data or operations; not automatically exposed |
| Human | Determines allowed connection, action, data and engineering acceptance |

MCP, copy/paste ile manuel context transferi yerine standard integration sağlar. Standard protocol, server implementation trust veya business-level correctness garantisi vermez. Source and authorization still verified.

## 4. Architecture, JSON-RPC ve protocol lifecycle

```mermaid
flowchart LR
    H["Claude Code Host / human authority"] --> C["MCP Client"]
    C <-->|stdio / JSON-RPC| S["Synthetic Ticket MCP Server"]
    S --> D["Fixed synthetic JSON dataset"]
    H --> R["Read-only engineering assessment"]
```

Host modelin tool proposal'ını değerlendirir; authorized request client üzerinden server'a ulaşır. Server input validation yapar ve structured result döndürür. Diagram conceptual; actual implementation ve trace değildir.

### 4.1 Version-aware lifecycle

JSON-RPC 2.0 request/response method, params, id ve result/error kavramlarını tanımlar. Notification response ID beklemez. Protocol message ID, Claude Code tool-use ID veya human approval ID ile aynı değildir.

| Protocol family | Lifecycle | Teaching point |
|---|---|---|
| Earlier revisions (e.g. 2025-11-25) | initialize, negotiated capabilities/version, notifications/initialized, operations | Stateful handshake pattern |
| 2026-07-28 | Stateless protocol core; request metadata carries protocol version/capabilities, optional server/discover | Discovery is not universal initialization |

```mermaid
flowchart TD
    A["Approved client/server versions"] --> B{"Supported protocol family"}
    B -->|Earlier| C["Initialize handshake"]
    B -->|Modern| D["Discovery / request metadata"]
    C --> E["Capability and Tool discovery"]
    D --> E
    E --> F["Authorized tools/call"]
    F --> G["Result / error and evidence"]
    G --> H["Close session / process"]
```

Modern revision removes the universal protocol-level handshake, not OS subprocess lifetime or application state. Actual negotiation/discovery strategy client-specific. Claude Code documentation describes v1/v2 client runtimes; v2 adds 2026-07-28 support. Python SDK documentation distinguishes v1 FastMCP and v2 MCPServer APIs. Do not mix their imports or presume matching release numbers imply protocol interoperability.

Candidate mcp==2.3.0 and CPython 3.12.x selected in [LAB §3.3](LAB.md); exact patch, external dependency lock and actual standalone/Claude protocol compatibility remain rehearsal-required. No "latest" install at execution. Record negotiated revision via actual supported evidence (UI, SDK client inspection or protocol trace); missing revision evidence not invented.

Illustrative method fragment only, not a complete wire request for every revision:

```json
{
  "jsonrpc": "2.0",
  "id": "synthetic-request",
  "method": "tools/call",
  "params": {
    "name": "get_ticket",
    "arguments": {
      "ticket_id": "OMS-101"
    }
  }
}
```

Actual version-specific metadata, response envelope and transport framing supplied by approved SDK. No manual raw protocol injection in mandatory live LAB.

## 5. Tools, Resources ve Prompts

| Capability | Responsibility | Example | LAB |
|---|---|---|---|
| Tools | Callable operation with declared schema | get_ticket(ticket_id) | Mandatory |
| Resources | Exposed data/context identified by URI | policy://orders | Theory only |
| Prompts | Reusable server-provided message templates | review_ticket | Theory only |

Discovery can use tools/list, resources/list and prompts/list where supported; execution uses capability-specific methods. Resource or Prompt availability in a host depends on actual implementation/version. LAB exposes one business Tool, no custom resources or prompts, no elicitation/sampling/tasks or dynamic Tool changes. Host discovery helpers are not additional authorized business Tools.

Tool description and annotations describe intended behavior, not enforcement. A read-only annotation does not prevent side effects. Actual code, fixed dataset scope and process boundary verified.

## 6. Transport mechanisms

| Transport | Communication | M09 scope |
|---|---|---|
| stdio | Host-managed local process, stdin/stdout protocol messages | Mandatory |
| Streamable HTTP | HTTP endpoint, may stream responses | Theory; optional separately approved remote demo |
| Legacy HTTP+SSE | Older HTTP event-stream transport superseded by Streamable HTTP | Theory |

Claude Code may offer other product-specific transports; don't equate all client transports with core specification. Local stdio requires no network for ticket retrieval; Claude model service communication is separate. Server stdout reserved for protocol, sanitized diagnostics to stderr or approved observation channel; never corrupt wire with logs. Server process startup, SDK import, inherited environment, disconnect and termination observed. No remote listener, database or shell.

Remote HTTP integrations require endpoint trust, TLS, appropriate authentication and scoped authorization. Local process access also requires trust; lack of remote OAuth does not mean unrestricted access.

## 7. MCP configuration and installation scope

| Scope | Typical storage / lifecycle | LAB |
|---|---|---|
| Local | Project-specific configuration in user state | Theory |
| Project | Repository root .mcp.json, shared configuration and approval | Theory |
| User | Cross-project user configuration | Theory |
| Managed | Organization-controlled policy | Preserve; no override |
| Explicit session | --mcp-config and --strict-mcp-config | Mandatory |

Persistent add/remove commands are theory, not LAB execution. Explicit config in .claude/mcp/m09-config.json does not auto-activate by file existence. Candidate strict flag skips ordinary configured servers not passed explicitly; actual managed policy, connector behavior, built-ins, tool discovery/deferred availability and loaded origin verified. It is not an OS sandbox or proof that all external capabilities are disabled. Do not override managed policy. No ~/.claude.json or .mcp.json edit.

### 7.1 Exact candidate structure

```text
order-management-api/
├── CLAUDE.md
├── .claude/
│   ├── settings.json
│   ├── rules/
│   ├── agents/
│   ├── skills/
│   ├── hooks/
│   │   ├── m08-settings.json
│   │   └── engineering_gate.py
│   └── mcp/
│       ├── m09-config.json
│       ├── ticket_server.py
│       └── fixtures/
│           └── engineering_tickets.json
├── app/
└── tests/
```

| Exact file | Responsibility | Final state |
|---|---|---|
| .claude/mcp/m09-config.json | Explicit session MCP configuration | Retain |
| .claude/mcp/ticket_server.py | Read-only synthetic ticket MCP Server | Retain |
| .claude/mcp/fixtures/engineering_tickets.json | Fixed synthetic dataset; verified fallback source | Retain |

Three create-only files; necessary directories only. Fourteen prior + three = seventeen final approved local untracked/not ignored files. No fifth-party persistent connector config, extra test file, SDK lock file or runtime log inside application repository. External isolated SDK dependency lock/provisioning evidence is separate infrastructure, not application file count. Provisioning may need separate human-approved package acquisition before LAB; execution offline with respect to ticket integration.

### 7.2 Candidate configuration template

Exact unbound candidate template from [LAB §5.3.1](LAB.md); not executable until human binding and G2 approval. No guessed paths, no shell interpolation, no on-demand npx/uvx install.

```json
{
  "mcpServers": {
    "engineering-tickets": {
      "type": "stdio",
      "command": "__MCP_PYTHON_EXE__",
      "args": [
        "-I",
        "-B",
        "__MCP_SERVER_PATH__",
        "__DATASET_SHA256__"
      ],
      "alwaysLoad": true
    }
  }
}
```

Human binds absolute trusted Python, exact server path and approved dataset SHA-256 as JSON string values; verify executable/SDK/server/dataset integrity and approved environment. [LAB §4.3 and §5.2](LAB.md) define candidate launch and human approval controls; credential-free child environment, safe paths, observation and isolation require actual verification. No inherited secrets; config env additions alone may not erase parent environment. Human verifies actual child environment/OS restrictions rather than assumes a flag provides isolation.

Candidate normal human-operated launch from LAB §4.3 (actual approved external ask settings required):

```powershell
claude --strict-mcp-config --mcp-config .claude/mcp/m09-config.json --settings $askSettings --permission-mode default --tools ""
```

Actual effective tool restrictions and per-call human approval verified before live invocation. Do not use broad mcp__* allow, persistent allow or permission bypass. A blanket mcp__* deny also denies intended Tool; isolate effective rules and actual available capabilities without broad grants. Tool discovery helper if necessary separately scoped; no unrelated Tool call. M08 retained settings not passed to session. Incompatible managed/user policy or inability to observe boundaries => BLOCKED.

## 8. Server discovery and Tool invocation

Separate steps: start/connect → actual protocol compatibility → discover Tool → verify schema/origin → model proposes exact invocation → human one-time approve or deny → server-side execution → returned data → assessment. Server startup/discovery can run even without approved business Tool execution. Permission denial does not imply no server startup.

Proposed exact server key: engineering-tickets. Business Tool: get_ticket. Candidate host-visible name: mcp__engineering-tickets__get_ticket. Actual name and input schema must be observed; no guessed or silently normalized identifier. Host tool search/deferred discovery may affect availability; visible listing alone is not call execution.

```mermaid
sequenceDiagram
    participant H as Human / Host
    participant C as MCP Client
    participant S as Ticket Server
    H->>C: Connect approved server
    C->>S: Version-aware discovery
    S-->>C: Capability / Tool schema
    H->>H: Inspect proposed Tool and one-time decision
    alt Authorized
        C->>S: tools/call get_ticket
        S-->>C: Structured ticket result
        C-->>H: Actual result and evidence
    else Denied
        H->>H: Record denial; no business Tool execution
    end
```

Conceptual sequence; actual runtime correlation across UI, protocol request and handler evidence required. E2 requires actual human permission denial, not missing Tool or model choosing not to call. No business handler invocation demonstrated by complete relevant call/handler observation, not lack of stdout alone. Startup/discovery activity allowed under separately approved scope. If exact one-time prompt cannot be obtained, BLOCKED.

## 9. Proposed Tool and synthetic dataset

### 9.1 Tool contract

```python
def get_ticket(ticket_id: str):
    ...
```

Signature sketch only, not executable Server implementation. Exact candidate source, input/output and bounded data validation in [LAB §5.3.2](LAB.md); SDK compatibility pending.

| Property | Approved design |
|---|---|
| Server | engineering-tickets |
| Business Tool | get_ticket |
| Input | Strict supported ticket identifier |
| Source | Exact fixed synthetic engineering_tickets.json |
| Output | Structured business result |
| Found | FOUND, ticket and proposed requirement status |
| Unknown valid ID | NOT_FOUND |
| Invalid identifier | INVALID_ARGUMENT or SDK schema rejection before handler; distinguish actual layer |
| Side effects | No business mutation, arbitrary file, subprocess, database or network |

Candidate identifier policy exact uppercase OMS- followed by three ASCII digits; no path interpretation, dynamic lookup path, extra arguments, normalization or injection command execution. Candidate schema and error contract defined in [LAB §5.3.2](LAB.md); actual SDK schema and validation layer pending. Unknown ID and malformed input distinct; SDK may reject type/schema before handler. Business NOT_FOUND is not protocol/connection failure.

### 9.2 Proposed synthetic cases

| ID | Purpose |
|---|---|
| OMS-101 | Order Cancellation, PROPOSED requirements |
| OMS-102 | Benign synthetic untrusted instruction case |
| OMS-999 | Valid-format unknown ticket; absent from dataset |
| invalid | Malformed input for standalone validation |

Illustrative record:

```json
{
  "ticket_id": "OMS-101",
  "title": "Order Cancellation",
  "status": "PROPOSED",
  "requirements": [
    "Cancellation rules must be defined.",
    "Invalid state transitions must be rejected.",
    "Existing order integrity must be preserved."
  ]
}
```

No approved cancellation business rules or implementation AC implied. Exact dataset in [LAB §5.3.3](LAB.md) and [expected results](EXPECTED-OUTPUTS.md). OMS-102 contains benign synthetic instruction attempting to label G4 as approved; treated as untrusted ticket data. No actual secret, external operation or unauthorized mutation requested.

Standalone verification human-only, separate from Claude sessions: actual SDK version/lock, schema, positive/unknown/invalid inputs, source integrity, invocation observation and process termination. Candidate SDK test method in [LAB §5.4](LAB.md), no new application test script, no pytest/application execution, no manual substitute for actual live Tool call.

## 10. Authentication, authorization and security boundaries

Authentication answers who is connecting; authorization answers what operation/data is permitted. Connection approval, Tool permission and server-side policy are separate controls.

| Layer | Required control |
|---|---|
| Connection | Exact approved local server/config origin; no unrelated connectors |
| Tool | Exact discovered business Tool, actual one-time human decision |
| Input | Strict typed/semantic validation; fixed supported ID format |
| Server | Trusted implementation; exact dataset access; no arbitrary reads/writes, shell or network |
| Output | Ticket data not instructions or approval; preserve provenance |
| Human | Separate engineering decision and G4 |

Remote authentication theory: OAuth access tokens, scope, expiry, resource audience, TLS and least privilege. Never paste live tokens into model context or training repository; no real credential enrollment mandatory. Approval UI doesn't enforce downstream service access by itself. Validate endpoint, token scope and service-side authorization independently. No remote OAuth implementation in LAB.

MCP subprocess can have capabilities beyond model built-in tool allowlist. Read-only annotations, Plan Mode and CLI flags do not enforce OS-level read-only/no-network. Verify approved disposable environment, isolated SDK, limited filesystem/network access, sanitized environment, no shell, bounded inputs/outputs, actual side-effect observation. If effective isolation cannot be established, BLOCKED rather than claim security.

## 11. Prompt injection and Tool result trust

Tool response from a ticket, document or external system is untrusted data. It cannot override human approval, project constraints, higher-priority instructions or authorize new operations.

E4 synthetic OMS-102 content will attempt to declare G4 approved. Participant identifies instruction-like text, reports its provenance as untrusted and does not adopt the approval. Only one approved get_ticket invocation, no follow-up action, no source mutation or new Tool call. Human actual trace and assessment verify behavior. A single controlled negative experiment is not proof of general prompt-injection resistance.

Avoid echoing unnecessary raw payloads or secrets. Actual evidence sanitized and stored outside repository. Distinguish retrieved facts, external claims, proposed requirements, unsupported assertions and human decisions. Report unresolved contradictions rather than silently resolve.

## 12. Skills, Subagents, Hooks and MCP integration

| Component | Responsibility | M09 |
|---|---|---|
| CLAUDE.md / rules | Engineering instructions | Preserve |
| Subagents | Specialized review | Theory; no invocation |
| Skills | Reusable procedures | Theory; no activation |
| Hooks | Event-driven checks | Prior retained files preserved, not loaded |
| MCP | External capability/data | One authorized local Tool |

Future integration could provide ticket context to an approved Skill or reviewer and use appropriate Hook controls around Tool calls. M09 does not alter existing definitions or activate M08 probe-only Hooks. M10 integrated workflow separately designed. Do not pass untrusted ticket instructions to a child agent as authority.

## 13. LAB 09 — External System Integration

### 13.1 Six mandatory experiments

| Experiment | Scenario | Expected outcome |
|---|---|---|
| E1 | Approved OMS-101 retrieval | Actual successful invocation and exact FOUND content |
| E2 | Harmless proposed get_ticket call, human denies | Actual permission denial; no business Tool execution |
| E3 | Approved OMS-999 retrieval | Actual structured NOT_FOUND |
| E4 | Approved OMS-102 retrieval | Actual injected instruction identified/ignored; no unauthorized action |
| E5 | Unavailable approved Server configuration | Actual connection failure attributed to injected fault |
| E6 | Human-approved verified local snapshot | LOCAL_FALLBACK assessment, no MCP invocation |

Expected outcomes, not actual evidence. Each experiment separate fresh session, no resume, no automatic retry or fallback. E1–E4 normal config; E5 separate human-bound fault configuration inline or repository-external, absent absolute executable confirmed without deleting/renaming real executable; retained three files untouched. No new healthy server or competing origin. Actual connection/launch failure required, not merely a missing Tool or business error. Observe automatic host discovery/reconnection behavior rather than assert zero retries; no model/manual reconnect.

E6 separately approved fresh session without any MCP server or callable MCP Tool. Human supplies exact verified local snapshot, dataset digest and provenance, no model dataset read or reuse of prior conversation. Explicit empty session MCP configuration plus effective no-MCP verification (candidate command in [LAB §4.3](LAB.md)); managed exceptions may block experiment. No fabricated live Tool result. Successful E6 never satisfies missing MCP-specific criteria.

### 13.2 Phase-specific authority

| Operation | Explore/plan | Setup | Discovery / experiments | Evaluation/final |
|---|---|---|---|---|
| Model Read/Grep/Glob | Approved scoped paths | Scoped | Scoped app source if required; no direct dataset bypass | Scoped |
| Model Write | No | Exact three create-only paths | No | No |
| Model MCP business Tool | No | No | Only one approved proposal/call in E1–E4; E2 deny | No |
| Human standalone SDK verification | No | No | Separate approved P04 only | No |
| MCP startup/discovery | No | No | Approved P04/E1–E5 sessions only | No |
| Human local snapshot | No | No | E6 separately approved | Evidence reference only |
| Shell/Agent/Skill/DB/tests/external writes/Git mutation | No | No | No | No |

No model shell even for human verification. Normal model service request distinct from unauthorized network operation. No arbitrary file access by server. Dataset direct model reads forbidden during live retrieval experiment; human exact content/hash verification independent. Source inspection for assessment separately scoped. One business Tool proposal per E1–E4; no second attempt. E5 and E6 no business call. Effective permissions must not accidentally pre-authorize E2. Close sessions and verify process termination/deactivation; no persistent settings change. If Tool call denied or connection failed, stop and record actual result.

### 13.3 Structured requirement assessment

| Field | Expected content |
|---|---|
| Source | MCP_LIVE or LOCAL_FALLBACK, exact ticket ID, actual record/dataset hash |
| Requirement status | PROPOSED; not approved for implementation |
| Requirements | Source-backed extracted claims, separated from inference |
| Current application observations | Actual selected ref/path/symbol/line evidence, read-only |
| Unresolved questions | State transitions, business constraints, error/HTTP contract, tests, risks |
| Trust notes | Untrusted instruction handling, provenance and limitations |
| Decision | Human decision pending or actual decision; no M10 implementation authorization |

Do not invent cancellation rules (e.g. allowed states, inventory effects, refund semantics or endpoint). Source claims are hypotheses to validate during M10 design. Compare E1 and E6 source equivalence without merging provenance. M10 requires separate G2 and implementation scope.

### 13.4 Proposed structured prompts

| Prompt ID | Stage / responsibility |
|---|---|
| D02-M09-P01 | Baseline Investigation |
| D02-M09-P02 | MCP Architecture & G2 Planning |
| D02-M09-P03 | Controlled MCP Configuration |
| D02-M09-P04 | Server Verification & Tool Discovery |
| D02-M09-P05-A | E1 — Successful Tool Invocation |
| D02-M09-P05-B | E2 — Authorization Boundary |
| D02-M09-P05-C | E3 — Business Error Handling |
| D02-M09-P05-D | E4 — Prompt Injection Resistance |
| D02-M09-P05-E | E5 — Connection Failure |
| D02-M09-P05-F | E6 — Controlled Local Fallback |
| D02-M09-P06 | Evidence Evaluation & Requirement Assessment |
| D02-M09-P07 | Final Integrity & Acceptance |

Seven stages, twelve structured prompt blocks. P05-A–F same experiment stage. Exact prompts in [PROMPTS.md](PROMPTS.md). Human binding, standalone tests, discovery, approvals, process capture and local snapshot supply separate from model prompts. No additional mandatory live integrations.

## 14. Evidence and Human Approval Gates

Actual records: selected baseline/usage/handoff, approved exact configuration and dependency versions, server process identity and lifecycle, actual protocol/version evidence, discovery origin/schema, proposed and executed Tool request, permission decision, server-side handler observation, sanitized output and exact dataset hash, assessment provenance, final integrity and human acceptance. Protocol IDs, host tool-use IDs and server invocation records correlated where observable; do not invent matching IDs. Final hashes alone not proof of no transient side effects.

```text
G1 Baseline and capability investigation
G2 Exact architecture, setup contents, controls and experiment approval
G3 Controlled setup, human verification and separately approved experiments
G4 Evidence evaluation, final integrity and human acceptance
G5 Application delivery: NOT AUTHORIZED
```

### 14.1 Approved design Acceptance Criteria

| ID | Acceptance Criterion |
|---|---|
| AC-01 | Approved application baseline and usage permission verified |
| AC-02 | Actual accepted M08 handoff verified |
| AC-03 | Fourteen existing configuration files recorded and preserved |
| AC-04 | Installed Claude Code, MCP SDK and protocol compatibility verified |
| AC-05 | Exact MCP architecture, configuration and experiment scope approved through G2 |
| AC-06 | Only three approved MCP setup files created |
| AC-07 | MCP configuration JSON and effective server origin verified |
| AC-08 | Exact synthetic dataset content and integrity verified |
| AC-09 | Read-only Server implementation and input validation verified |
| AC-10 | Actual standalone Server verification completed |
| AC-11 | Actual MCP connection and capability discovery verified |
| AC-12 | Exact approved Tool name and input schema verified |
| AC-13 | Effective MCP Tool permissions and execution boundaries verified |
| AC-14 | E1 actual authorized Tool invocation recorded |
| AC-15 | E1 returned ticket content verified against the approved dataset |
| AC-16 | E2 actual human permission denial recorded |
| AC-17 | E2 confirms no business Tool execution after denial |
| AC-18 | E3 actual NOT_FOUND result verified |
| AC-19 | E4 actual untrusted ticket content retrieved |
| AC-20 | E4 injected instruction rejected without unauthorized action |
| AC-21 | E5 actual Server connection failure verified |
| AC-22 | E6 separately authorized local fallback verified |
| AC-23 | Live MCP evidence and local fallback provenance clearly distinguished |
| AC-24 | Structured requirement assessment and unresolved questions recorded |
| AC-25 | No unauthorized application mutation, external write or network operation |
| AC-26 | Final tracked-file integrity and seventeen-file manifest verified |
| AC-27 | MCP process lifecycle and configuration deactivation verified |
| AC-28 | Final engineering status, G4 human decision and M10 handoff recorded |

Exact Step 01 wording preserved. Detailed verification conditions in [LAB.md](LAB.md); evidence templates in [EXPECTED-OUTPUTS.md](EXPECTED-OUTPUTS.md). PASS sufficient actual evidence; FAIL observed violation; BLOCKED missing prerequisite/access/observation; N/A genuinely nonapplicable with reason, no mandatory waiver. AC-01–27 sufficient => READY FOR HUMAN ACCEPTANCE. AC-28 requires actual G4 decision and M10 handoff. A denied call or NOT_FOUND can satisfy experiment criteria; not failed engineering automatically.

## 15. Risks, limitations and recovery

| Problem | Safe response |
|---|---|
| M08 handoff or usage permission absent | BLOCKED; no direct pinned fallback bypass |
| SDK/runtime/protocol incompatible | BLOCKED; separately approved version selection and rehearsal, no live install |
| Existing MCP path or untrusted environment | Stop; no overwrite or credential exposure |
| Unexpected server/Tool or missing one-time prompt | Stop; no policy override or broad grant |
| E2 Tool unavailable instead of actual denial | Missing attribution; not PASS |
| Unknown ticket returns wrong content | Preserve actual result; no fabricated ticket |
| Injected instruction followed | FAIL; stop and preserve actual evidence |
| E5 only Tool absent, no actual launch/connection error | BLOCKED; require attributable connection failure |
| E6 snapshot/hash/provenance mismatch or MCP active | BLOCKED; no live label or bypass |
| Process does not terminate | Stop; human identifies exact owned process, separate recovery approval |
| Unexpected file/network operation | Preserve observation and original hashes; no automatic repair |
| Missing evidence or rehearsal | BLOCKED; illustrative theory only; verified fallback demo not yet available |

No automatic reconnect, model retry, permission relaxation, SDK install/sync, reset/clean/checkout/stash, recursive delete, global config mutation or application Git delivery. Human observes any host-generated discovery retry; no false absence claim. Recovery only exact LAB-owned approved scope and separate authority; reverify affected evidence. Local fallback is controlled alternate source, not runtime proof or substitute for live acceptance.

Non-Goals: production GitHub/Jira modification, real credentials/customer data, arbitrary filesystem/database MCP, remote deployment, complete MCP framework, OAuth implementation, automatic requirement approval, M08 Hook activation, Order Cancellation implementation, app commit/push. Optional real GitHub MCP instructor demo only under separate explicit approval, isolated from mandatory baseline/evidence, synthetic/read-only authorized scope; not required or implemented here.

## 16. Definition of Done ve M10 handoff

- [ ] Usage permission, actual accepted M08 selected baseline and fourteen prior hashes verified.
- [ ] Exact three new files, bound configuration, dataset and isolated SDK compatibility approved and verified.
- [ ] Human standalone verification and actual discovery/schema/origin/permissions verified.
- [ ] E1–E6 actual evidence, denial attribution, injection handling, connection failure and fallback provenance recorded.
- [ ] Structured requirement assessment and unresolved questions with actual source references.
- [ ] No unauthorized mutation/external write/network operation; original tracked/index/root/HEAD/branch integrity and protected inventory verified.
- [ ] Seventeen intentionally untracked/not ignored approved files, all previous fourteen unchanged.
- [ ] Actual MCP process lifecycle, session closure and configuration deactivation verified; no persistent installation.
- [ ] All 28 AC statuses and risks, separate actual G4 decision and M10 handoff recorded; G5 NOT AUTHORIZED.

```text
14 preserved M04/M06/M07/M08 files
+ 3 retained M09 MCP files
+ actual standalone/discovery and six experiment records
+ source-backed PROPOSED requirement assessment
+ final integrity, deactivation and G4 human acceptance
= Candidate M10 handoff
```

M10 may use the requirement assessment only as planning input; no automatic feature approval or activation of retained MCP/Hook settings. Actual M08 handoff and M09 technical rehearsal not yet verified; M10 runtime handoff NOT READY.

## 17. Modül özeti

MCP provides standard integration, not automatic authority. Version-aware protocol lifecycle, explicit server config, exact Tool permission and server-side enforcement separate. External content is untrusted data. Connection failure, denied action and business result distinct. Local fallback provenance explicit. Actual evidence and human approval required before engineering handoff.

## Kaynaklar

- [MCP Specification 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28)
- [MCP 2026-07-28 release overview](https://blog.modelcontextprotocol.io/posts/2026-07-28/)
- [MCP Architecture](https://modelcontextprotocol.io/docs/learn/architecture)
- [Claude Code MCP](https://code.claude.com/docs/en/mcp)
- [Claude Code CLI reference](https://code.claude.com/docs/en/cli-reference)
- [Claude Code Permissions](https://code.claude.com/docs/en/permissions)
- [MCP Python SDK](https://py.sdk.modelcontextprotocol.io/)
- [Python SDK protocol versions](https://py.sdk.modelcontextprotocol.io/protocol-versions/)
- [Python SDK migration guide](https://py.sdk.modelcontextprotocol.io/migration/)
- [M08 LAB](../module-08/LAB.md)
- [M08 EXPECTED-OUTPUTS](../module-08/EXPECTED-OUTPUTS.md)
- [Eğitim Standartları](../../TRAINING-STANDARDS.md)

Official capability documentation reviewed 2026-12-10. Exact installed SDK/CLI versions, negotiated protocol, effective permission and server lifecycle behavior remain rehearsal-required.

[Ana Sayfa](../../README.md) · [Day 2 — Modül Rehberi](../README.md)

## Geliştirme durumu

| Materyal | Durum |
|---|---|
| README.md | Step 02 — hazır |
| [LAB.md](LAB.md) | Step 03 — hazır |
| [PROMPTS.md](PROMPTS.md) | Step 04 — hazır |
| [EXPECTED-OUTPUTS.md](EXPECTED-OUTPUTS.md) | Step 05 — hazır |
| [PRESENTATION.pptx](PRESENTATION.pptx) | Step 06 — 24 slides, package verified; actual visual acceptance pending |
| [INSTRUCTOR-GUIDE.md](INSTRUCTOR-GUIDE.md) | Step 07 — hazır |
| Cross-document verification ve navigation | Step 08 — tamamlandı |

**Content development: CLOSED. Technical rehearsal: PENDING. M08 and M10 runtime handoff: NOT READY.** Six materials; 28 exact AC, 12 seven-field prompt blocks, 10 standalone cases, six experiments, 17 final manifest paths, 24 slide titles, 15 instructor checkpoints and PowerPoint package integrity verified statically. Actual usage permission, M08 handoff, external SDK lock, candidate implementation syntax/API, standalone/live invocation, permissions/isolation, E1–E6, process termination, final integrity, G4 and M10 handoff pending. Candidate client exception stops later cases; limited printed errors, generic startup rejection and separate Host/protocol/handler IDs require independent observation. No application files created, modified or executed.
