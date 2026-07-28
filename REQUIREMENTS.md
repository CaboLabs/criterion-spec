# Criterion — General-Purpose Requirements

This document extends Criterion's scope beyond rule evaluation to general-purpose declarative processing: ETL, data processing, data mapping/transformation, and integration work. It records the target use cases, the requirements they impose, a gap analysis against the current specification (`README.md`) and the Java prototype (`../criterion`), and a phased plan for the required spec updates.

The specification itself remains in `README.md`. All constructs proposed here have been drafted, decided, and promoted into the core spec body (2026-07-26).

---

## 1. Target Use Cases

| Use case | What it demands from the language |
|---|---|
| **Rules** (original) | Boolean/valued decisions over inputs and fetched data. Covered today. |
| **ETL** | Read bulk data from databases, files (local, FTP/SFTP/S3), and APIs; transform records; write to similar destinations. |
| **Data processing** | Iterate collections, aggregate, filter, compute derived values, date/string manipulation. |
| **Data mapping / transformation** | Build new objects and arrays from extracted values; restructure documents (JSON↔JSON, CSV→JSON, XML→JSON). |
| **Integration** | Invoke REST APIs (all methods), receive live messages (HTTP endpoint, TCP, UDP), route and forward data, handle errors and retries. |

## 2. Design Decisions (agreed 2026-07-26)

1. **Listeners are engine-hosted triggers.** A rule declares a top-level `trigger` section (protocol, port, format). The engine owns the socket/server lifecycle and invokes the rule once per received message; the message is bound to a rule input. Rule logic stays request/response — no long-running `listen` blocks inside `logic`.
2. **Rule = procedure (unified model).** Any rule (id, input, output, logic) is callable from another rule via a `call` construct. A document may also embed private helper procedures in a local `procedures` array, callable only from that document. One formalism for rules, procedures, and composition.
3. **Native connectors: `http`, `db`, `file` (local / FTP / SFTP / S3), plus TCP/UDP/HTTP listeners via `trigger`.** S3 is a `remote` protocol of the `file` access type. Message brokers (Kafka, AMQP, MQTT), FHIR, and proprietary transports are provided as Access Type Libraries — declared in the same Criterion syntax, expanding to native access configs (decided 2026-07-26; no SDK-extension concept, no `ext:` namespace, plain names — a library type may later become native).
4. **Documents:** `README.md` stays the single spec; this file holds requirements and the roadmap.

## 3. Requirements

Status values: **specified** (in README core), **candidate** (drafted, pending promotion), **missing** (not in spec). Priority: **MVP** or **later**.

### 3.1 Language Core

| # | Requirement | Priority | Status |
|---|---|---|---|
| R1 | Typed variables, inputs with defaults, output contract | MVP | specified |
| R2 | Expressions: arithmetic, comparison, logic, string functions | MVP | specified |
| R3 | Control flow: if/else, forEach, while, return, switch/case (added 2026-07-26; nested if = canonical chain pattern, no elseif) | MVP | specified (switch promoted to core 2026-07-26) |
| R4 | Loop control: `break`, `continue`; `while` max-iteration guard | MVP | specified (promoted to core 2026-07-26) |
| R5 | Object/array **construction** — build a new object or array from expressions (essential for mapping) | MVP | specified (promoted to core 2026-07-26) |
| R6 | Collection functions: `append`, `size`, `get`/`set` by path or index, `merge`, `keys`, `has`, `indexOf`, `slice`, `sort`, `distinct`, `join`, `in` (membership) | MVP | specified (promoted to core 2026-07-26) |
| R7 | String `split` (string → array) | MVP | specified (promoted to core 2026-07-26) |
| R8 | Regex functions: `matches`, `regexExtract`, `regexReplace`, with an optional `flags` argument (`i`, `m`, `s`) | MVP | implemented |
| R8b | Criterion Regex Profiles: ECMAScript is the reference flavour, pinned semantics for the points engines disagree on, **simple** profile (no lookaround or backreferences, linear time) for file selection and **core** for the functions, **extended** reserved. Out-of-profile patterns are a compile-time error, never a silent difference (USER DECISION 2026-07-27 — spec is the contract for every implementation language, and constraining per site keeps hostile file names off the backtracking path) | MVP | implemented (`CriterionRegex` validating translator) |
| R8c | Regex conformance suite (`conformance/regex/`): machine-readable cases every implementation runs, including the patterns that must be rejected | MVP | implemented (46 cases, run by `RegexConformanceTest`) |
| R9 | Date/time functions: `now`, `today`, `parseDate`, `formatDate`, `dateAdd`, `dateDiff`, `yearsAgo` (already in prototype) | MVP | specified (promoted to core 2026-07-26) |
| R10 | Type conversion as first-class functions (`toInt`, `toDecimal`, `toString`, `toBoolean`, `toDate`) — today they exist only as Data Source Literal `transform`s | MVP | specified (promoted to core 2026-07-26) |
| R11 | Null handling: `isNull`, extraction `default`, defined null semantics | MVP | specified (promoted to core 2026-07-26) |
| R12 | Error handling: engine-internal only (USER DECISION 2026-07-26) — no try/catch, no user-facing error values; propagation + structured error object + defined code table. Prototype's `isError`/`TError` stay implementation-internal. | MVP | decided |

### 3.2 Composition (procedures)

| # | Requirement | Priority | Status |
|---|---|---|---|
| R13 | `call` construct: invoke another rule by id, pass named args matching its `input` contract, receive its `output`-typed result; usable as an expression (assignable Argument) | MVP | specified (promoted to core 2026-07-26) |
| R14 | Local `procedures` array: private helper rules embedded in the same document, callable by name from that document only | MVP | specified (promoted to core 2026-07-26) |
| R15 | Compile-time validation of calls: args match callee `input` types, result matches callee `output`; recursion policy defined (cycles disallowed in v1) | MVP | specified (promoted to core 2026-07-26) |
| R16 | Rule registry/resolution: how ids map to documents (engine configuration concern; spec defines only the id semantics) | MVP | specified (promoted; resolution order: local `procedures`, then registry) |

### 3.3 Data Acquisition (inbound, pull)

| # | Requirement | Priority | Status |
|---|---|---|---|
| R17 | HTTP source: methods, auth (basic/bearer/api_key), headers, params, body, in-URL variables | MVP | specified |
| R18 | DB source: named + inline connections, parameterised queries | MVP | specified (promoted to core 2026-07-26) |
| R19 | File source: local path (single file or folder), `recursive` tree scan, include by glob list or regex, exclude by glob list or regex, FTP/SFTP; formats json, csv, xlsx; `min_age` age guard against files still being written | MVP | implemented for local json/csv incl. every selection form and `min_age`; FTP/SFTP and xlsx pending |
| R20 | S3 (object storage) as `remote` protocol of `file`: bucket, region, key or prefix + filter, credentials | MVP | specified (promoted to core 2026-07-26) |
| R21 | XML sources with `xpath` extraction (XPathExtractor already in prototype) | MVP | specified (promoted to core 2026-07-26) |
| R22 | Pagination / large-source streaming semantics | later | missing |

### 3.4 Data Emission (outbound, push)

| # | Requirement | Priority | Status |
|---|---|---|---|
| R23 | HTTP action: POST/PUT/PATCH/DELETE, same auth/header model as source | MVP | specified (promoted to core 2026-07-26) |
| R24 | DB action: insert/update/delete, parameterised, named or inline connection | MVP | specified (promoted to core 2026-07-26) |
| R25 | File action: write/append local, FTP/SFTP/S3; formats json, csv | MVP | implemented for local write/append |
| R25b | File action disposal: `move` and `delete` of a file that has been read, with `path`/`target` accepting expressions so a polled file's path can be passed through | MVP | implemented |
| R26 | Action result binding (status/response into a variable) | MVP | specified (promoted; per-action result shapes defined) |
| R27 | TCP/UDP send | later | missing |

### 3.5 Live Intake (triggers)

| # | Requirement | Priority | Status |
|---|---|---|---|
| R28 | Top-level `trigger` section: `http_listener` (path, method, port), `tcp_listener`, `udp_listener` (port, framing, format); received message bound to a declared input | MVP | specified (promoted to core 2026-07-26) |
| R29 | Trigger response contract for `http_listener`: rule return value becomes HTTP response | MVP | specified (promoted to core 2026-07-26) |
| R30 | Scheduled trigger (cron or interval), with an optional `source` polled on each tick: file reader with `filter`, `min_age`, `sort`, `max_files`, `individual`/`batch` processing, engine-side `on_error` disposal, `concurrency` items of a tick in parallel, oldest-first ordering by default so a fast producer cannot starve old files, one session per item or per tick, no overlapping runs (USER DECISION 2026-07-27 — cron and reader are separate and composable, so the same schedule will drive db/ftp readers; disposal after a successful read is an explicit FILE Action, since a Data Source Block must not modify state) | MVP | implemented for the `file` source (`ScheduledTriggerListener`, `CronExpression`); db/remote sources pending |
| R31 | Broker consumers (Kafka/AMQP/MQTT) as trigger libraries (same library mechanism as access types) | later | missing |

### 3.6 Robustness, Security, Operations

| # | Requirement | Priority | Status |
|---|---|---|---|
| R32 | Secrets: reference engine-managed secrets in access configs (e.g. `{"secret": "name"}`) instead of passing credentials as rule inputs | MVP | specified (promoted to core 2026-07-26) |
| R33 | Per-access `timeout` and `retry` policy (count, backoff), with an engine default so no external call is ever unbounded | MVP | implemented for HTTP actions, HTTP data sources and DB actions |
| R33b | Database deadlines cover connecting and running the statement; where a driver does not honour a statement timeout the engine cancels the statement, and closes its connection when it cannot cancel, reporting `DB_TIMEOUT` (USER DECISION 2026-07-28 — if not native, the engine must interrupt the connection and err) | MVP | implemented (`JdbcTimeouts`) |
| R34 | Structured error objects for all failure classes (exists for missing input and data source; extend to actions, calls, triggers). Rule logic has no error-inspection construct: error checking is entirely engine-side (USER DECISION 2026-07-27), so `isError` was removed from the function registry | MVP | partial |
| R35 | Idempotency / transactional semantics for actions | later | missing |
| R36 | Observability hooks (execution listener exists in prototype) | later | partial (lifecycle log + notifiers) |
| R36b | Error notifications: every error and rule stop pushed immediately to engine-configured channels (HTTP webhook and SMTP email built in, host channels pluggable), delivered off the execution thread (USER DECISION 2026-07-27 — global configuration, not part of the rule document; SMTP settings included) | MVP | implemented (`EngineConfig`, `ErrorNotifier`, `WebhookErrorNotifier`, `SmtpErrorNotifier`) |
| R36c | Stop-failing-rule policy: `stop_after_failures` consecutive failed sessions undeploy the rule, log RULE_STOPPED and notify; a success resets the count, restart is an explicit admin deploy (USER DECISION 2026-07-27 — avoids accumulating identical errors while something needs fixing) | MVP | implemented (`RuleHealth`) |

### 3.6b Rule Lifecycle and Execution Model

USER DECISION 2026-07-27: the entry point determines the execution model — a rule declaring a listener is listener-driven, everything else is on demand — and when the port starts listening is configured in the listener itself.

| # | Requirement | Priority | Status |
|---|---|---|---|
| R39 | Loaded rules are templates: parsed, compile-checked, registered by `id`, not executing | MVP | implemented (`RuleManager.load`) |
| R40 | On-demand execution in four session phases (create session → initialize with inputs → execute → get result/errors), all keyed by the session id | MVP | implemented (`RuleManager` session API, `RuleExecution`) |
| R40b | Session state machine: `added`, `initialized`, `started`, `finished`, `archived`, `errored`, `expired`, with `started`+`finished` as the macro state "executing"; error transitions from add, init, start, execution and result retrieval; expiry transitions from the init, start, finish and result deadlines; retrieving the outcome archives and offloads the session (USER DECISION 2026-07-28, from the earlier engine's state machine) | MVP | implemented (`ExecutionStatus`, `RuleCache.reap`, `EngineConfig.configureSessionTimeouts`) |
| R41 | Listener-driven deployment: `deployment` field on the trigger (`on_load` default, `manual` for an explicit admin deploy); undeploy closes the endpoint, unload undeploys first | MVP | implemented for `http_listener` (`RuleManager.deploy/undeploy`) |
| R42 | Listener sessions: created by the arriving message, id generated at execution for the log, completion is the response itself | MVP | implemented for `http_listener` |
| R43 | Concurrency: HTTP and TCP listeners serve clients in parallel, one isolated session per message; UDP is fire-and-forget | MVP | implemented and tested for `http_listener`; TCP/UDP pending with their listeners |
| R44 | Lifecycle log: rule events (load/unload/deploy/undeploy), every session state transition with session id, timestamp and reason, and every error — complete traceability, so any execution can be replayed from the log alone | MVP | implemented in memory (`EngineLog`) |
| R44b | The log is the data source of a management view: queryable by rule, session, state and time, including what is executing right now; durable sink (relational or time-series, e.g. ClickHouse) replaces only the sink | MVP (query API), sink later | implemented (`LifecycleSink` seam, indexed `MemoryLifecycleSink`, `RuleManager.sessions()`); durable sink implementation later |
| R44d | Memory is a hand-off buffer, not the archive: flush on session end, on batch size, on interval, and immediately for errors (USER DECISION 2026-07-28) | MVP | implemented (`EngineLog`) |
| R44e | A batch the archive cannot take is spilled to local storage and replayed when it recovers — a logging outage never stops processing and never loses the trail (USER DECISION 2026-07-28) | MVP | implemented (`EngineLog` spill/replay, `LifecycleEventJson`) |
| R44f | MVP archive is a local file of JSON lines, rotated by size with a bounded number of older files kept, in the same format as the spill; a database sink is a later implementation of the same seam reading the same records (USER DECISION 2026-07-28 — file sink only while there is no database) | MVP | implemented (`FileLifecycleSink`, `EngineConfig.configureFileLog` / `criterion.log.file`) |
| R45 | Resource bounds on listeners: fixed worker pool, bounded wait then 503, per-request deadline then 504, keep-alive with an idle timeout and a per-connection request cap (USER DECISION 2026-07-28) | MVP | implemented for `http_listener` |
| R46 | Cooperative cancellation: a session carries a cancellation flag raised by the finish deadline, a listener deadline or an operator; every block is a checkpoint, so the logic ends with `EXECUTION_CANCELLED` and releases its thread instead of running on for a session that already ended. Thread interrupts are honoured the same way (USER DECISION 2026-07-28) | MVP | implemented (`RuleExecution.cancel/checkCancelled`, `Block.execute`, `RuleManager.cancelSession`) |
| R44c | Sessions reaching `errored` or `expired` notify through the configured channels | MVP | implemented |

### 3.7 Extensibility

| # | Requirement | Priority | Status |
|---|---|---|---|
| R37 | Access Type Libraries: parameterized access definitions in Criterion syntax expanding to native configs; plain names, compile-time param checking (USER DECISION 2026-07-26 — replaces the SDK `fetch`/`send` extension concept) | MVP (spec text) | specified (promoted to core 2026-07-26) |
| R38 | Libraries & export bundling: reusable procedures and access definitions grouped in libraries, selectable in editors; exporting a rule bundles all referenced library definitions — self-contained package, no engine plugin install | MVP (concept), format later | candidate (concept drafted; package format pending) |

## 4. Gap Analysis Summary

| Area | Spec (README) | Prototype (../criterion) | Action |
|---|---|---|---|
| Core expressions/control flow | complete (incl. switch) | complete (if/forEach/while, all functions; switch pending) | implement switch |
| Aggregates/transforms | complete list | all implemented + `String2Date` | add `toDate` transform to spec |
| Null/error values | specified (native null, optional flag; errors engine-internal) | `TNull`, `TError`, `isNull`, `isError` done | align prototype with optional-flag + error-code table |
| XML/XPath | absent | `XPathExtractor`, `HtmlDoc` exist | add `xpath` extraction; consider `html` source type |
| HTTP source | complete | old-format `HttpResolver` only | prototype migration |
| DB/File source | specified | absent | implement |
| Actions (outbound) | specified (http/db/file incl. S3) | absent | implement |
| Procedures/`call` | absent | absent | new spec section (decision 2) |
| Triggers/listeners | core section (http/tcp/udp listeners) | `http_listener` hosted by the engine (`TriggerListeners`) | implement tcp/udp listeners |
| Object/array construction & collection functions | absent | absent | new spec section — hard blocker for mapping use case |
| Date/regex/split functions | absent | partial (`yearsAgo`) | new spec section |
| Secrets/timeout/retry | absent | absent | new spec section |

## 5. Update Plan

### Phase 1 — Close open decisions, promote candidates (spec only)

> **Status: done 2026-07-26.** All open decisions closed; all Decided candidate sections promoted into the core spec body (README restructured into chapters).

1. Promote to core: Rule Metadata, Output Declaration, Iteration Blocks (forEach/while), FILE and DB access types, `aggregate`/`transform` enumerations, Variable Scope Rules, Variable Naming Rules.
2. Decide open items: else-if (recommend Option B — nested, no new syntax), jsonpath multi-path (recommend keep array/fallback), type coercion (recommend strict), error handling (recommend try/catch — integration needs local recovery, prototype already has `TError`).
3. Promote Null handling with `isNull` + extraction `default`; add `isError`.

### Phase 2 — New constructs (spec text, added as Candidate Features first)

> **Status: drafted 2026-07-26.** All twelve constructs below now have full spec text in `README.md` and at least one example each (`examples/features/05–18`, `examples/real_world/17–19`). Regex flavor decided: ECMAScript syntax. Promoted to core 2026-07-26.

Each item lists the intended shape; final syntax settled during drafting.

1. **`call` + `procedures`** (R13–R16)
   `{ "call": "rule-or-procedure-id", "args": { "a": "$x" } }` as expression; block form adds `"result": "varName"`. Top-level `"procedures": [ { rule-shaped } ]`.
2. **`trigger`** (R28–R29)
   `{ "trigger": { "type": "http_listener", "port": 8080, "path": "/intake", "method": "POST", "format": "json", "bind": "message" } }`; TCP/UDP variants with `framing` (`line`, `length_prefix`) and `format`.
3. **Object/array construction** (R5)
   Explicit constructors to avoid ambiguity with function-call syntax: `{ "object": { "k": <arg>, ... } }`, `{ "array": [ <arg>, ... ] }`, nestable.
4. **Collection functions** (R6, R7): `append`, `size`, `get`, `set`, `merge`, `keys`, `has`, `in`, `indexOf`, `slice`, `sort`, `distinct`, `join`, `split`.
5. **Date/time functions** (R9) and **regex functions** (R8); adopt `yearsAgo` officially.
6. **Conversion functions** (R10): `toInt`, `toDecimal`, `toString`, `toBoolean`, `toDate`.
7. **`break` / `continue`, `while` guard** (R4): `{ "break": true }`, `{ "continue": true }`, optional `"max_iterations"` on `while`.
8. **S3 file protocol** (R20) for source and action: `remote: { "protocol": "s3", "bucket", "region", "path", "credentials" | "secret" }`.
9. **File/S3 action** (R25) completing Action Blocks; action `result` binding (R26).
10. **`xpath` extraction** (R21) for `type: "XML"` sources.
11. **Secrets** (R32): `{ "secret": "name" }` accepted wherever credentials appear in access configs.
12. **`timeout` / `retry`** (R33) fields on all access types.

### Phase 3 — Examples

> **Status: done 2026-07-26** for all current spec text, including Phase 2 drafts.

- Maintain `examples/COVERAGE.md`: matrix of every spec clause → example file; every clause covered at least once (in place, includes Phase 2 constructs).
- End-to-end examples in place: ETL `real_world/17_etl_sftp_csv_to_db.json`, mapping `real_world/18_mapping_fhir_to_flat.json`, integration `real_world/19_integration_trigger_call_action.json`.

### Phase 4 — Prototype alignment (../criterion)

1. Migrate `HttpResolver` to spec `access` format; implement DB and FILE (local/FTP/SFTP/S3) access.
2. Implement Action Blocks, `call`/`procedures`, `trigger` hosting (HTTP/TCP/UDP listeners). Done for Action Blocks (http/db insert/local file), `call`/`procedures`, and `http_listener`; TCP/UDP listeners pending.
3. Implement new function groups (collections, dates, regex, conversions), `break`/`continue`.
4. Implement Access Type Library expansion (R37) and export bundling (R38); the plugin loader experiments become unnecessary for access types (libraries are data, not code).
5. Implement the lifecycle and execution model (R39–R44): session phases and states, listener deployment, engine log. Done except for TCP/UDP listeners and a durable log sink.

## 6. Explicitly Out of MVP

Streaming/chunked record processing, pagination, broker connectors (Kafka/AMQP/MQTT), scheduled triggers, TCP/UDP send, parallel execution, transactions/idempotency guarantees, custom function SDK. Each is recorded above with priority **later**.
