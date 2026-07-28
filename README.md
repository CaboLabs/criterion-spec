# Criterion Rule Specification

Criterion is a declarative processing language and engine expressed in JSON. Originally a rule format, it covers general-purpose data work: rules, ETL, data processing, data mapping/transformation, and integration. This is the public specification of the format.

## Introduction

A Criterion document describes a **rule** — a typed, callable unit of logic. The two central top-level sections are `input` and `logic`:

- **`input`** — the runtime contract. Declares the values the caller must supply when evaluating the rule. A missing required input is an error before execution begins.
- **`logic`** — a sequence of Blocks that defines what the rule does.

The complete set of top-level sections:

| Section | Purpose |
|---|---|
| `name`, `id`, `version`, `description` | Identification. See [Rule Metadata](#rule-metadata). |
| `input` | Caller-supplied values. See [Input Declarations](#input-declarations). |
| `output` | Declared return type. See [Output Declaration](#output-declaration). |
| `logic` | The executable Block List. See [Logic Blocks](#logic-blocks). |
| `procedures` | Private helper rules callable from this document. See [Procedures and Rule Composition](#procedures-and-rule-composition). |
| `access_types` | Private access type definitions. See [Access Type Libraries](#access-type-libraries). |
| `trigger` | Engine-hosted listener that invokes the rule per received message. See [Triggers](#triggers--live-message-intake). |

A rule may also declare internal variables inside `logic` blocks and fetch data from external sources via Data Source Blocks. Input contract, internal variables, and data sources are distinct mechanisms and serve different purposes.

How a loaded rule is executed — on demand through a session, or driven by its listener — is described in [Rule Lifecycle and Execution Model](#rule-lifecycle-and-execution-model).

```json
{
  "name": "Sample Rule",
  "id": "sample-rule-v1",
  "version": "1.0.0",
  "input": [
    {
      "var": "input1",
      "type": "string"
    },
    {
      "var": "input2",
      "type": "integer"
    }
  ],
  "logic": [
    ...
  ]
}
```

---

## Rule Metadata

The top-level `id`, `description`, and `version` fields identify a rule for tooling, registries, and versioning.

`name`, `id`, and `version` are required; `description` is optional. `id` and `version` are required because they are the handles for rule management: registries, deployment, auditing, and `call` resolution all identify a rule by `id` and select or pin it by `version` (see [Procedures and Rule Composition](#procedures-and-rule-composition)). Local procedures inside a document's `procedures` array are exempt — they are identified by `name` only and are not managed as standalone documents.

```json
{
  "id": "eligibility-check-us-v1",
  "name": "US Eligibility Check",
  "description": "Returns true if the person is 18 or older and located in the US",
  "version": "1.0.0",
  "input": [
    { "var": "age", "type": "integer" },
    { "var": "country", "type": "string" }
  ],
  "logic": [...]
}
```

---

## Input Declarations

Input declarations define the rule's public runtime contract. They appear in the top-level `input` array and are resolved before execution begins — not during logic execution.

| Field | Required | Description |
|---|---|---|
| `var` | yes | Variable name. Available as `$name` throughout the rule. |
| `type` | yes | Data type. See [Criterion Data Types](#criterion-data-types). |
| `default` | no | Value used when the caller does not supply this input. Makes the input omittable. Must match the declared `type`. |
| `optional` | no | Boolean. When `true`, the input is nullable: the caller may pass `null` or omit it (yielding `null`). Inputs are non-nullable by default. See [Null / Missing Value Handling](#null--missing-value-handling). |

### Required Input

An input with no `default` is required. If the caller does not provide it, the engine must reject the evaluation before execution begins and return a structured error. It is a compile-time error to reference an undeclared variable.

```json
{ "var": "patient_id", "type": "string" }
```

### Optional Input

An input with a `default` is optional. When the caller omits it, the engine substitutes the default value before execution starts.

```json
{ "var": "max_results", "type": "integer", "default": 10 }
```

The `default` value must be a literal compatible with the declared `type`. Variable references and function calls are not valid as defaults.

### Error: Missing Required Input

When a required input is not provided, the engine returns a structured error and does not execute the rule:

```json
{
  "error": {
    "code": "MISSING_REQUIRED_INPUT",
    "message": "Required input 'patient_id' was not provided",
    "input": "patient_id"
  }
}
```

### Input Declarations vs Variable Declarations

Input declarations (top-level `input` array) and variable declarations inside `logic` blocks use the same `var`/`type` syntax but serve different roles:

| | Input declaration | Variable declaration |
|---|---|---|
| Location | top-level `input` array | `logic` block |
| Populated by | the caller at evaluation time | the rule's logic (via assignment) |
| Missing value | error or `default` | unassigned — error if used before set |
| Visible to caller | yes — public contract | no — internal to the rule |

Example showing both in one rule. `score` and `threshold` are caller-supplied. `adjusted` is internal — the caller never sees it.

```json
{
  "name": "Score Check",
  "input": [
    { "var": "score",     "type": "integer" },
    { "var": "threshold", "type": "integer", "default": 50 }
  ],
  "output": { "type": "boolean" },
  "logic": [
    { "var": "adjusted", "type": "integer", "=": { "+": ["$score", 5] } },
    { "return": { ">=": ["$adjusted", "$threshold"] } }
  ]
}
```

---

## Output Declaration

The top-level `output` field declares the rule's return type, giving consumers and implementors a type contract for what the rule returns.

`output` is optional. Two constraints apply when other features are used: a rule invoked via `call` must declare `output` (its return type must be known at compile time — see [Procedures and Rule Composition](#procedures-and-rule-composition)), and local procedures must declare it for the same reason. When `output` is present, every `return` value must match it (see [Type System](#type-system)).

```json
{
  "name": "Is Eligible",
  "input": [
    { "var": "age", "type": "integer" }
  ],
  "output": { "type": "boolean" },
  "logic": [
    { "return": { ">=": ["$age", 18] } }
  ]
}
```

---

## Basic

Criterion Rules have three basic operations: variable declaration, value assignment and the combination of both in the same operation, which we call declare-assign or dec-assign.

### Variable Declaration

Variable declarations inside `logic` blocks create **internal** working variables. They are not part of the rule's public interface and are never supplied by the caller. For caller-supplied values, see [Input Declarations](#input-declarations).

A variable declaration has a `var` name and a `type`. The variable exists from the point of declaration to the end of its enclosing block. Using a variable before it has been assigned a value is a compile-time error.

```json
{
  "var": "myVar",
  "type": "integer"
}
```

Refer to the [Criterion Data Types](#criterion-data-types) section to see the possible types a variable can have.


### Arguments

The values that can be assigned or used as function parameters are called Argument. Arguments can have four types:

1. Literal: represents a simple constant value of a certain type like the integer `2` or the string `"hellow world"`.
2. Value Reference: represents the reference to an existing variable by its name, and always starts with `$`, for instance `$myVar`.
3. Return Literal: represents the value returned by a function, and which can be assigned to a variable.
4. Data Source Literal: represents a value that is extracted and retrieved from a Data Source (JSON, XML, etc).


### Value Assignment

As mentioned in the previous section, the Criterion Rule Format defines four types of values (called Arguments) that can be assigned to variables: Literal, Value Reference, Return Literal and Data Source Literal. The following examples show how to assign each type of Argument.

#### Literal Value Assignment

Literals are constant values given "inline", like numbers and strings. In this example, `2` is a Literal assigned to variable `myVar`. Note the `$` prefix indicates that is a reference to an existing (declared) variable.

```json
{
  "$myVar": 2
}
```

#### Value Reference Assignment

A Value Reference is a reference to an existing variable and represents the access to that variable's value. In this example we are assigning the value of variable `anotherVar` to the variable `myVar`.

```json
{
  "$myVar": "$anotherVar"
}
```

#### Return Literal Assignment

A Return Literal represents a value that is returned by calling a function. In this example the function is `+`, the normal arithmetic addition, that adds two values: the value of the variable `anotherVar` and the literal `2`.

```json
{
  "$myVar": {
    "+": ["$anotherVar", 2]
  }
}
```

#### Data Source Literal Assignment

The Data Source Literal represents a value that is extracted from a Data Source, like a JSON or XML document.

In this example, we reference the "patient" [Data Source](#data-source-block), and extract an exact data point using JSON Path, the patient's gender, and assign that to the patient_sex` variable:

```json
{
  "$patient_sex": {
    "source": "@patient",
    "extract": {
      "jsonpath": "$.gender"
    },
    "aggregate": "first",
    "transform": "noop"
  }
}
```


### Declare Assignment

This operation is the combination of Variable Declaration and Value Assignment. The values that can be assigned are [Arguments](#arguments) as mentioned on the previous sections.

#### Dec-Assign Literal

Note for the assignment, the key `=` is used. Then the other two keys are exactly the same to a Variable Declaration (`var` and `type`).

```json
{
  "var": "myVar",
  "type": "integer",
   "=": 2
}
```

#### Dec-Assign Value Reference

This example declares the variable `myVar` and assigns the value of `anotherVar` to it.

```json
{
  "var": "myVar",
  "type": "integer",
  "=": "$anotherVar"
}
```

#### Dec-Assign Return Literal

This example declares the variable `myVar` and assigns the value returned by the `+` function to it.

```json
{
  "var": "myVar",
  "type": "integer",
  "=": {
    "+": ["$anotherVar", 2]
  }
}
```

#### Dec-Assign Data Source Literal

This example extracts the value form the `patient` Data Source, and assigns it to the variable `sex`.

```json
{
  "var": "sex",
  "type": "string",
  "=": {
    "source": "@patient",
    "extract": {
      "jsonpath": "$.gender"
    },
    "aggregate": "first",
    "transform": "noop"
  }
}
```

---

## Logic Blocks

### Return Block

The Return Block is used to return a value from the rule, and stop the rule execution. It's like the `return` keyword from most programming languages. The types of values that can be returned are: literal, value reference, return literal and data source literal.


#### Return Block Literal

In this example, the rule would return a boolean value `true`.

```json
{
  "return": true
}
```

#### Return Block Value Reference

In this example the rule would return the current value of `anotherVar`.

```json
{
  "return": "$anotherVar"
}

```

#### Return Block Return Literal

```json
{
  "return": {
    "<": ["$value1", 1000]
  }
}
```

#### Return Block Data Source Literal

This example returns a value extracted from the `patient` Data Source.

```json
{
  "return": {
    "source": "@patient",
    "extract": {
      "jsonpath": "$.gender"
    },
    "aggregate": "first",
    "transform": "noop"
  }
}
```

### Block List

Defines a list of blocks that can be used by the rule or by other blocks. For instance the rule's `logic` section is a Block List. Another example is the If-Else's `then` and `else` blocks are Block Lists. In this example we have a Block List with two blocks: a Dec-Assign and a Return block.

```json
[
  {
    "var": "a",
    "type": "integer",
    "=": 1
  },
  {
    "return": "$a"
  }
]
```

### If-Else Block

This is a flow-control block that checks a boolean condition. When the condition evaluates to `true`, the blocks in the `then` Block List are executed; otherwise the blocks in the `else` Block List are executed. The condition must resolve to `boolean` — passing any other type is a compile-time error.

```json
{
  "if": "$is_pending",
  "then": [
    {
      "return": 555
    }
  ],
  "else":[
    {
      "return": 890
    }
  ]
}
```

---

### Else-If / Chained Conditions

There is no `elseif` syntax. Nested `if` inside `else` is the canonical pattern for chained boolean conditions — no new syntax, no second way to write the same logic. For dispatching on the value of a single expression, use the [Switch-Case Block](#switch-case-block) instead.

```json
{
  "if": { "<": ["$score", 50] },
  "then": [{ "return": "fail" }],
  "else": [
    {
      "if": { "<": ["$score", 70] },
      "then": [{ "return": "pass" }],
      "else": [{ "return": "distinction" }]
    }
  ]
}
```

---

### Switch-Case Block

Dispatches on the value of one expression. The `switch` value is evaluated once, then each entry in `cases` is tested in order; the first matching case's `do` Block List executes and the block ends — there is no fall-through. If no case matches, the optional `default` Block List executes.

Two match forms per case:

- `"==": <value>` — matches when the switch value equals the given Argument.
- `"in": [<value>, ...]` — matches when the switch value equals any element of the given array.

All case values must be type-compatible with the `switch` expression — checked at rule compilation time. `switch` accepts any Argument (variable reference, function result, Data Source Literal, `call`).

```json
{
  "switch": "$triage_color",
  "cases": [
    { "==": "red",              "do": [ { "return": "IMMEDIATE" } ] },
    { "==": "orange",           "do": [ { "return": "VERY_URGENT" } ] },
    { "in": ["yellow", "green"], "do": [ { "return": "STANDARD" } ] }
  ],
  "default": [ { "return": "UNCLASSIFIED" } ]
}
```

Chained *boolean* conditions (each branch testing a different expression) are not switch material — use nested `if`/`else` for those.

---

### Iteration Blocks

#### forEach

Iterates over each element of an array variable, binding the current element to a named variable for use inside the `do` block.

The variable named in `as` is implicitly typed: its type is taken from the `items` declaration of the array variable referenced in `forEach`. Operations inside `do` that are incompatible with that type must produce a type mismatch error at rule compilation time, not at runtime.

For example, if `$items` is declared as `array` of `date`, the rule below must fail to compile because `+` does not accept `date` operands:

```json
{ "var": "items", "type": "array", "items": "date" }
```

```json
{
  "forEach": "$items",
  "as": "item",
  "do": [
    { "$total": { "+": ["$total", "$item"] } }
  ]
}
```

`+ ERROR: type mismatch — '+' expects numeric operands, 'item' is 'date'`

A valid usage where `$items` is declared as `array` of `integer`:

```json
{ "var": "items", "type": "array", "items": "integer" }
{ "var": "total", "type": "integer", "=": 0 }
```

```json
{
  "forEach": "$items",
  "as": "item",
  "do": [
    { "$total": { "+": ["$total", "$item"] } }
  ]
}
```

#### while

Repeats the `do` block while the condition is `true`. The condition must resolve to `boolean` — passing any other type is a compile-time error.

```json
{
  "while": { "<": ["$count", 10] },
  "do": [
    { "$count": { "++": "$count" } }
  ]
}
```

---

### Loop Control

**`break`** — exits the nearest enclosing `forEach` or `while` immediately. **`continue`** — skips to the next iteration of the nearest enclosing loop. Both are blocks with a literal `true` value; using either outside a loop `do` block is a compile-time error.

```json
{
  "forEach": "$records",
  "as": "rec",
  "do": [
    { "if": { "isNull": "$rec" },        "then": [ { "continue": true } ] },
    { "if": { ">": ["$processed", 100] }, "then": [ { "break": true } ] },
    { "$processed": { "++": "$processed" } }
  ]
}
```

**`max_iterations`** — optional `while` field bounding the number of iterations. Exceeding it is a runtime error (`MAX_ITERATIONS_EXCEEDED`). Engines may additionally enforce an implementation-defined global cap to guarantee termination of hostile or buggy rules.

```json
{
  "while": { "<": ["$count", "$target"] },
  "max_iterations": 10000,
  "do": [ { "$count": { "++": "$count" } } ]
}
```

---

### Variable Scope Rules

Variables declared inside `then`, `else`, or `do` blocks are local to that block. Variables declared in the top-level `logic` block are accessible from all nested blocks.

```json
{
  "if": "$isAdmin",
  "then": [
    { "var": "level", "type": "integer", "=": 10 }
  ],
  "else": [
    { "var": "level", "type": "integer", "=": 1 }
  ]
}
```

`level` in `then` and `level` in `else` are separate variables in separate scopes.

---

## Data Sources

Data Sources bring external data into a rule. A Data Source Block fetches and names the data; Data Source Literals extract typed values from it.

### Data Source Block

A Data Source Block is an **inbound, read-only** construct. It retrieves data from an external resource, caches it under a named identifier, and makes it available for extraction via Data Source Literals. The data is fetched once and reused for all literals that reference it within the same rule execution.

The external access is configured via the `access` field, which specifies the transport type (`http`, `db`, `file`, etc.) and the parameters needed to fetch the data. See [External Access Types](#external-access-types) for details.

A Data Source Block is strictly read-only. It must not modify any external state. Outbound operations (sending data, triggering hooks, writing to a database) are handled by Action Blocks, which are a separate construct that uses the same underlying access types in write mode. See [Action Blocks](#action-blocks).

In this example, we retrieve a JSON document via an HTTP GET request and name it "patient". Check the [Data Source Literal Assignment](#data-source-literal-assignment) section to see how to extract values from it. Multiple Data Source Literals can reference the same source — for instance, one to extract the patient's gender and another for their date of birth — without triggering additional requests.

```json
{
  "source": "patient",
  "type": "JSON",
  "access": {
    "type": "http",
    "url": "https://my-fhir-server/Patient/1234",
    "method": "GET"
  }
}
```

---

### jsonpath — Single Path

`jsonpath` (and `xpath`) take a **single path string**, not an array. A path identifies one expected piece of data with one meaning; "fallback" across paths makes no semantic sense — if the rule needs the patient's date of birth, that lives at one path, and no other path is a substitute for it. Sources with genuinely divergent layouts are different sources and should be handled with explicit logic (extract, `isNull` check, extract again) or separate rules, where the difference is visible instead of hidden in an extraction list.

```json
{
  "$sex": {
    "source": "@patient",
    "extract": {
      "jsonpath": "$.gender"
    },
    "aggregate": "first",
    "transform": "noop"
  }
}
```

An array value for `jsonpath` or `xpath` is a compile-time error.

---

### XML Sources and XPath Extraction

Data Sources of `type: "XML"` are queried with `xpath` instead of `jsonpath`. The `extract` object takes a single `xpath` expression string — same single-path rule as `jsonpath`. `aggregate` and `transform` apply unchanged.

```json
{
  "source": "cda_doc",
  "type": "XML",
  "access": {
    "type": "http",
    "url": "https://ehr.example.com/documents/$doc_id",
    "method": "GET",
    "headers": { "Accept": "application/xml" }
  }
}
```

```json
{
  "var": "gender",
  "type": "string",
  "=": {
    "source": "@cda_doc",
    "extract": {
      "xpath": "//patient/administrativeGenderCode/@code"
    },
    "aggregate": "first",
    "transform": "toLower"
  }
}
```

Using `jsonpath` against an XML source (or `xpath` against a JSON source) is a compile-time error. The reference implementation also parses HTML documents into a DOM queryable with `xpath`; an `HTML` source type is planned (see [Future Features](#future-features)).

---

### Data Source Literal — `aggregate` and `transform` Values

The tables below are the complete v1 enumerations of native `aggregate` and `transform` values.

**`aggregate`** — controls how to reduce multiple extraction results. An aggregate is a **many-to-one function**: it takes the array of extraction matches and returns a single value (except `all`, which returns the array itself). Each native aggregate is defined over certain input types (e.g. `sum`, `min`, `max`, `avg` require numeric matches):

| Value | Meaning |
|---|---|
| `first` | Use the first match |
| `last` | Use the last match |
| `all` | Return all matches as an `array` |
| `count` | Return the number of matches as `integer` |
| `sum` | Sum all numeric matches |
| `min` | Minimum of numeric matches |
| `max` | Maximum of numeric matches |
| `avg` | Arithmetic mean of numeric matches, as `decimal` |

**Custom aggregates via procedures.** The native list is extensible without leaving the formalism: `aggregate` also accepts a `call` to a procedure or rule defined in this spec, as long as the callee's contract is many-to-one — exactly one `input` of type `array` and a scalar `output`. The extraction matches are passed as the array argument.

```json
{
  "var": "spread",
  "type": "decimal",
  "=": {
    "source": "@readings",
    "extract": { "jsonpath": "$.readings[*].value" },
    "aggregate": { "call": "range_spread" },
    "transform": "noop"
  }
}
```

Where `range_spread` is a procedure with `input: [ { "var": "values", "type": "array", "items": "decimal" } ]` and `output: { "type": "decimal" }`. The compile-time contract check is the same as any `call`.

**`transform`** — post-extraction value conversion:

| Value | Meaning |
|---|---|
| `noop` | No transformation, use value as-is |
| `toString` | Convert to `string` |
| `toInt` | Parse as `integer` |
| `toDecimal` | Parse as `decimal` |
| `toBoolean` | Parse as `boolean` |
| `trim` | Remove leading/trailing whitespace |
| `toLower` | Convert to lowercase |
| `toUpper` | Convert to uppercase |
| `toDate` | Parse as `date` (ISO 8601 `yyyy-MM-dd`) |
| `toDatetime` | Parse as `datetime` (ISO 8601 with timezone) |

Example using non-default options:

```json
{
  "$totalScore": {
    "source": "@results",
    "extract": { "jsonpath": "$.scores[*]" },
    "aggregate": "sum",
    "transform": "noop"
  }
}
```

---

## Action Blocks

Action Blocks are the **outbound, write** counterpart to Data Source Blocks. They use the same [External Access Types](#external-access-types) (`http`, `db`, `file`) but in write mode: sending notifications, invoking webhooks, creating or modifying remote resources, writing audit records, etc.

The key distinction from Data Source Blocks:
- **Data Source Block** — reads external data into the rule (inbound). Must not modify state.
- **Action Block** — pushes data out from the rule (outbound). Does not return extractable data, only an optional status result.

v1 includes all three action types — HTTP, DB, and FILE (local/FTP/SFTP/S3); the ETL and integration use cases require outbound writes to all three transports.

### HTTP Action

HTTP Actions use methods that modify state (`POST`, `PUT`, `PATCH`, `DELETE`). Use cases include: invoking a webhook, sending a notification, creating or updating a remote resource, triggering an integration.

HTTP Actions accept the same `auth`, `headers`, `params`, in-URL variable substitution, `timeout`, and `retry` fields as the [HTTP Access Type](#http-access-type) — the transport configuration is shared; only the direction differs.

```json
{
  "action": "http",
  "method": "POST",
  "url": "https://api.example.com/notifications",
  "headers": {
    "Content-Type": "application/json",
    "Authorization": "$authToken"
  },
  "body": "$payload",
  "result": "$httpResponse"
}
```

```json
{
  "action": "http",
  "method": "DELETE",
  "url": "https://api.example.com/sessions/$sessionId",
  "result": "$httpResponse"
}
```

### DB Action

```json
{
  "action": "db",
  "operation": "insert",
  "connection": "main",
  "table": "audit_log",
  "values": {
    "rule_id": "$ruleId",
    "outcome": "$result"
  },
  "result": "$insertedId"
}
```

### FILE Action

FILE Actions write data to the local file system or to a remote server (`ftp`, `sftp`, `s3` — the same `remote` object used by the FILE access type), and dispose of files that have been read. Supported output formats: `json`, `csv`.

| Field | Required | Description |
|---|---|---|
| `action` | yes | `"file"`. |
| `mode` | yes | `write` (create or replace), `append` (add to existing content), `move` (relocate an existing file), or `delete` (remove an existing file). `append` is not supported for `s3` — using it is a compile-time error. |
| `path` | yes (local) | Target file path, or the file to move or delete. A string with in-path `$variable` substitution, or any Argument yielding a string — a rule fed by a [Scheduled Trigger](#scheduled-trigger) typically passes `{"get": ["$file_info", "path"]}`. Mutually exclusive with `remote`. |
| `target` | yes (`move`) | Destination folder, or destination file path when the file is renamed as it moves. Same forms as `path`. Only valid with `mode: "move"`. |
| `remote` | yes (remote) | Remote connection object — same fields as the FILE access type, including the `s3` protocol. Mutually exclusive with `path`. |
| `format` | no | `json` or `csv`. Inferred from file extension if omitted. Not used by `move` and `delete`. |
| `content` | yes (`write`, `append`) | The value to write: any Argument. Objects and arrays are serialized according to `format`; strings are written as-is. Not valid for `move` and `delete`. |
| `csv_options` | no | Same as the FILE access type: `delimiter`, `has_header`. When writing an array of objects with `has_header: true`, the object keys become the header row. |
| `result` | no | Result binding. See [Action Result Binding](#action-result-binding). |

Write semantics:

- **Missing parent directories are created** for local targets. A path is a file path; writing to a directory is an error.
- **Content serialization** follows `format`: for `json`, the value is serialized as a JSON document; for `csv`, the value must be an array of objects, and every row is emitted in the key order of the first object (missing keys produce empty cells). A `string` content value is written verbatim in either format, so a rule can produce its own text payload.
- **CSV headers on append** are written only when the target file does not exist or is empty. Appending to a file that already has content never repeats the header, so a single `append` action can both create and extend a CSV file.
- **`mode` and `format` accept only the listed values**; any other value is a compile-time error.
- **`bytes_written`** counts the bytes this action wrote, not the resulting file size (they differ for `append`).
- **`move` and `delete`** operate on an existing file and are the disposal counterpart of a read — typically the last step of a rule fed by a [Scheduled Trigger](#scheduled-trigger). Missing source file: `ACTION_FAILED`. `move` creates the destination folder if needed; when `target` names an existing folder the file keeps its name, otherwise `target` is the new file path.

```json
{
  "action": "file",
  "mode": "write",
  "path": "/data/out/report_$run_date.json",
  "format": "json",
  "content": "$records",
  "result": "$writeResult"
}
```

```json
{
  "action": "file",
  "mode": "append",
  "path": "/data/out/audit.csv",
  "format": "csv",
  "content": {
    "array": [
      { "object": { "run": "$run_date", "records": { "size": ["$records"] } } }
    ]
  },
  "csv_options": { "delimiter": ",", "has_header": true }
}
```

### Action Result Binding

Every Action Block accepts an optional `result` field naming a variable (with the `$` reference prefix) that receives the action's outcome. The variable is implicitly declared as `object` at that point and is visible in the enclosing scope. Its shape depends on the action type:

| Action | Result fields |
|---|---|
| `http` | `status` (integer), `headers` (object), `body` (object or string) |
| `db` | `affected_rows` (integer), `generated_id` (when the driver reports one) |
| `file` | `path` (string), plus `bytes_written` (integer) for `write`/`append`, `target` (string) for `move`, `deleted` (boolean) for `delete` |

A failed action produces a structured error (`ACTION_FAILED`) and stops execution — see [Error Handling](#error-handling). The `result` variable is only assigned on success.

---

## Triggers — Message Intake

A rule may declare a top-level `trigger` section. The **engine** owns the intake lifecycle: it opens the socket or HTTP endpoint, or runs the schedule, and invokes the rule once per received message. Rule logic remains pure request/response — there are no listening or waiting constructs inside `logic`.

Two families of trigger exist, differing only in what produces the message:

- **listeners** (`http_listener`, `tcp_listener`, `udp_listener`) — the message arrives from a client.
- **schedules** (`scheduled`) — the engine fires on a `cron` or `interval` and, optionally, reads a `source` whose items become the messages.

The received message is bound to a declared input named by `bind`. All *other* inputs of a triggered rule must declare a `default` (or be `optional`, which lets the engine bind `null`), since there is no caller to supply them — a triggered rule with an unbound, non-default, non-optional input is a compile-time error. A document may declare at most one `trigger`, and only at the top level: a local procedure declaring one is a compile-time error. A triggered rule can still be invoked normally (directly or via `call`); the trigger is additive.

The `bind` input must be declared with the type the `format` produces — `object` for `json`, `string` for `text`, `array` for `csv` and for batch intake — and the `meta` input must be declared as `object`. Both are compile-time checks, along with the existence of the named inputs.

| Field | Required | Description |
|---|---|---|
| `type` | yes | `http_listener`, `tcp_listener`, `udp_listener`, or `scheduled`. |
| `port` | yes (listeners) | Port to listen on. |
| `format` | no | How to parse the message before binding: `json` (default), `text`, or `csv` (schedules only). `json` binds an `object`; `text` binds a `string`; `csv` binds an `array`. |
| `bind` | yes | Name of the declared input that receives each message. |
| `meta` | no | Name of a declared `object` input that receives intake metadata (transport metadata for listeners, file metadata for schedules). |
| `deployment` | no | When the engine opens the endpoint or starts the schedule: `on_load` (default) or `manual`. See [Rule Lifecycle and Execution Model](#rule-lifecycle-and-execution-model). |
| `stop_after_failures` | no | Consecutive failed sessions after which the engine stops the rule. Omitted: the rule keeps running whatever happens. See [Failure Policy](#failure-policy). |

The `meta` object carries `remote_address` (string) plus, for HTTP, `headers` and `params` — both objects of string values, with repeated values joined by commas.

**`http_listener`** additionally accepts `path` (URL path to serve, default `/`) and `method` (default `POST`).

**Connection handling.** A listener hands out server resources — a worker and a socket — to whoever connects, so both are bounded:

- A **fixed pool of workers** serves requests. When all of them are busy, a request waits a bounded time and is then refused with **503** rather than queued indefinitely or served by an unbounded number of new workers. Overload becomes a visible answer instead of a slow collapse.
- A request that outlives the **maximum request duration** is answered **504** and its connection is closed; the session it started expires by the normal [finish deadline](#session-state-machine).
- **Keep-alive** is allowed, so a client can send several requests over one connection, but bounded: an idle timeout, and a maximum number of requests per connection, after which the server closes it. Keep-alive saves a handshake per request; the limits stop one client from holding a resource indefinitely.

Pool size, the wait before refusing, the request deadline, and the keep-alive limits are engine configuration, not part of the rule.

Response semantics:

| Situation | Status | Body |
|---|---|---|
| Rule returned normally | 200 | The return value: `string` results are written verbatim as `text/plain`, anything else serialized as JSON |
| Message could not be parsed per `format` | 400 | Error object (`MESSAGE_PARSE_ERROR`) |
| Request path is not the served `path` | 404 | Error object (`NOT_FOUND`) |
| Request method is not the served `method` | 405 | Error object (`METHOD_NOT_ALLOWED`), with an `Allow` header |
| Rule execution produced a structured error | 500 | The error object, carrying the error's own code |
| Every worker is busy | 503 | Error object (`SERVER_BUSY`), connection closed |
| The rule outlived the request deadline | 504 | Error object (`REQUEST_TIMEOUT`), connection closed |

Error bodies use the shape defined in [Error Handling](#error-handling).

```json
{
  "name": "Observation Intake",
  "trigger": {
    "type": "http_listener",
    "port": 8080,
    "path": "/intake/observation",
    "method": "POST",
    "format": "json",
    "bind": "message",
    "meta": "request_info"
  },
  "input": [
    { "var": "message",      "type": "object" },
    { "var": "request_info", "type": "object", "default": {} }
  ],
  "output": { "type": "string" },
  "logic": [ ... ]
}
```

**`tcp_listener`** additionally accepts `framing`: `line` (newline-delimited messages, default) or `length_prefix` (4-byte big-endian length header). Each frame is one message, parsed per `format`.

**`udp_listener`**: each datagram is one message.

```json
{
  "trigger": {
    "type": "tcp_listener",
    "port": 6000,
    "framing": "line",
    "format": "text",
    "bind": "raw_line"
  }
}
```

For TCP and UDP triggers the rule's return value is discarded by default; delivery of responses over the socket is out of scope for v1.

### Scheduled Trigger

**`scheduled`** fires on a schedule instead of on an incoming connection. It has two uses:

- **timer** — no `source`: the rule simply runs on schedule, reading whatever it needs through its own Data Source Blocks.
- **poller** — with a `source`: the engine reads the source on each tick and turns what it finds into messages, one rule execution per message. This is the file-reader connector pattern: watch a folder, process the files that appear, then clean them up.

| Field | Required | Description |
|---|---|---|
| `cron` | one of | Cron expression, six fields with seconds precision: `second minute hour day-of-month month day-of-week`. Supports `*`, `*/n`, ranges (`8-17`), and lists (`1,15`). |
| `interval` | one of | Seconds between ticks, as a shorthand for simple polling. Exactly one of `cron` and `interval` is required. |
| `source` | no | What to read on each tick. Omit for a plain timer. |

**`source` fields:**

| Field | Required | Description |
|---|---|---|
| `access` | yes | An [External Access Type](#external-access-types) configuration — the same object a Data Source Block uses, including its selection fields (`filter`, `filter_regex`, `exclude`, `exclude_regex`, `recursive`, `min_age`). `file` in v1; `db` and remote file protocols follow. |
| `processing` | no | `individual` (default) — one message, and one execution, per item found; or `batch` — one message carrying all items found on this tick. |
| `sort` | no | Order in which items are taken: `modified` (default, oldest first) or `name`. |
| `max_files` | no | Maximum items consumed per tick. The rest wait for the next one. |
| `concurrency` | no | How many items of one tick are processed in parallel, each in its own session. Default `1` (sequential). Only valid with `individual` processing — a batch tick is a single session by definition. |
| `on_error` | no | What the engine does with an item whose execution failed: `{ "action": "none" }` (default), `{ "action": "delete" }`, or `{ "action": "move", "target": "<folder>" }`. See below. |

The reader itself never modifies its source: a Data Source Block must not change state, and the polled `access` object obeys the same rule. **Cleaning up after a successful read is an explicit [FILE Action](#file-action)** in the rule's `logic` — `move` or `delete`, using the path the trigger reports in `meta`. That keeps consumption visible in the rule rather than hidden in the intake configuration.

```json
{
  "name": "Lab Feed Intake",
  "trigger": {
    "type": "scheduled",
    "cron": "0 */5 * * * *",
    "format": "text",
    "bind": "message",
    "meta": "file_info",
    "source": {
      "access": { "type": "file", "path": "/data/in", "filter": "*.hl7", "min_age": 30 },
      "processing": "individual",
      "sort": "modified",
      "max_files": 100,
      "on_error": { "action": "move", "target": "/data/error" }
    }
  },
  "input": [
    { "var": "message",   "type": "string" },
    { "var": "file_info", "type": "object", "default": {} }
  ],
  "output": { "type": "string" },
  "logic": [
    { "call": "ingest-observation", "args": { "raw": "$message" } },
    { "action": "file", "mode": "move",
      "path": { "get": ["$file_info", "path"] }, "target": "/data/done" },
    { "return": "ok" }
  ]
}
```

**Message and metadata shape:**

| `processing` | `bind` receives | `meta` receives |
|---|---|---|
| `individual` | the item's content, parsed per `format` | `{ name, path, relative_path, size, modified }` for the item |
| `batch` | an `array` of `{ name, path, relative_path, size, modified, content }` | `{ count, poll_time }` |

`relative_path` is the item's path relative to the configured folder — the file name itself for a flat scan, and the subfolder path when `recursive` is set, so a rule can mirror the input structure on output.

**Because execution stops at the first error and a rule cannot catch its own failure**, the success-path cleanup action in `logic` does not run when the rule fails. `on_error` covers that case at the engine level, so a file that always fails is not re-read on every tick forever. With the default `none` the item is left where it is and will be picked up again.

**Throughput and fairness:** items of one tick run in parallel up to `concurrency`, each in its own session, and the tick is not finished until all of them are. The default `sort` is `modified` — oldest first — precisely so that a producer creating files faster than the rule consumes them cannot starve the files already waiting; combined with `max_files`, each tick drains the oldest backlog first.

**Overlap:** one run at a time per rule. A tick that arrives while the previous run is still processing is skipped and logged; ticks are not queued. Items being processed are claimed for the duration of the run, so the same item is never handed to two executions.

**Age guard:** `min_age` on the `file` access type (see [FILE Access Type](#file-access-type)) makes the reader ignore files modified less than N seconds ago — the standard protection against reading a file another process is still writing.

Scheduled triggers are compile-checked like the rest: `processing`, `sort`, `max_files`, `concurrency` and `on_error` require a `source`; `on_error` with `move` requires a `target`; `concurrency` above 1 is invalid with `batch`; declaring both or neither of `cron` and `interval` is an error.

### Failure Policy

A rule whose every run fails keeps failing on every message or every tick, producing the same error over and over. `stop_after_failures` puts a brake on that:

- The engine counts **consecutive failed sessions** per rule. A session that completes resets the count to zero.
- When the count reaches the declared number, the engine **stops the rule**: the listener is closed or the schedule stopped, a `RULE_STOPPED` event is logged, and a notification is fired.
- The rule stays **loaded**, so it can be inspected; it is simply not deployed. Restarting is an explicit admin deploy, which clears the count — the rule does not resurrect itself while the underlying problem is still there.

The policy applies to trigger-driven rules, which are the ones the engine keeps running on its own. On-demand rules have no deployment to stop: their failures are reported to the caller of each session.

---

## Rule Lifecycle and Execution Model

A rule is **loaded** into the engine before it can run: the document is parsed, compile-checked and registered under its `id`. A loaded rule is a template — declarative logic that is not executing, waiting to be executed. Loading never runs the logic.

How a loaded rule runs is decided by its **entry point**. A rule that declares a `trigger` is listener-driven; a rule without one is executed on demand. The two models differ in who starts the execution and in how the session is created.

### On-Demand Execution

A rule without a trigger is executed by an external request, in four phases. Each phase is a separate call, tied together by a **session id** issued in phase 1:

| Phase | What it does | Resulting state |
|---|---|---|
| 1. Create session | The engine takes an instance of the loaded rule for this execution and returns the session id | `added` |
| 2. Initialize | The inputs are supplied and checked against the `input` contract (skipped when the rule declares no inputs) | `initialized` |
| 3. Execute | The initialized session runs its logic | `started`, then `finished` |
| 4. Get outcome | The result, or the structured error, is read back with the session id | `archived` |

Splitting initialization from execution means contract violations (`MISSING_REQUIRED_INPUT`, `NULL_INPUT`, type mismatches) are reported before any logic runs. Sessions are independent: each holds its own instance of the rule, so concurrent sessions of the same rule never share state.

Every phase can also fail or time out; the complete set of states and transitions is the [Session State Machine](#session-state-machine).

### Session State Machine

A session moves through seven states. Six transitions carry it forward; every phase can also fail (`errored`) or fail to happen in time (`expired`). The diagram below is also kept as a standalone source at [`docs/diagrams/session-state-machine.mmd`](docs/diagrams/session-state-machine.mmd), for rendering outside this document.

```mermaid
stateDiagram-v2
    direction TB

    [*] --> errored : add error
    [*] --> added : add to execution context

    added --> initialized : init
    added --> errored : init error
    added --> expired : init timeout

    initialized --> started : execute
    initialized --> errored : start error
    initialized --> expired : start timeout

    state executing {
        direction LR
        started --> finished : execution completes
    }

    started --> errored : execution error
    started --> expired : finish timeout

    finished --> archived : get result
    finished --> errored : result error
    finished --> expired : result timeout

    archived --> [*]
    errored --> [*]
    expired --> [*]
```

| State | Meaning |
|---|---|
| `added` | The rule instance is in the execution context. This is **runtime**, not deployment: one session per invocation. |
| `initialized` | The inputs were bound and satisfy the contract. |
| `started` | The logic is running. Held until the run finishes or fails. |
| `finished` | The run completed. The result is waiting to be retrieved. |
| `archived` | The result was retrieved, and the session left the execution context. |
| `errored` | A phase failed: add, init, start, execution or result retrieval. |
| `expired` | A phase did not happen in time: init, execute, finish or result retrieval. |

`started` and `finished` together form the macro state **executing**, which is what a monitoring view shows as a rule in flight. `archived`, `errored` and `expired` are terminal, and each takes the session out of the execution context — for `errored` and `expired`, when the outcome is read or when the engine reaps it. The session's history stays in the log regardless.

**Timeouts.** Each non-terminal state has a deadline; missing it moves the session to `expired` with a `SESSION_EXPIRED` error naming the phase.

| Deadline | Applies while the session is | Guards against |
|---|---|---|
| init | `added` | A caller that creates a session and never supplies inputs |
| start | `initialized` | An initialized session that is never executed |
| finish | `started` | A run that never terminates |
| result | `finished` | A result nobody collects, holding the session open |

The values are engine configuration, and an implementation may let a rule shorten the finish deadline for itself. A deadline may be disabled, in which case that phase never expires.

**Cancellation.** A deadline that only changes a session's state leaves the work itself running: the session says `expired` while a thread keeps grinding on a result nobody will collect. Ending that work is **cooperative** — no runtime can safely stop a thread from outside — so the engine asks, and the logic ends itself:

- the session carries a cancellation flag, raised by the finish deadline, by a listener whose request deadline passed, or by an operator;
- **every block is a checkpoint**: the logic stops at the next one with `EXECUTION_CANCELLED`, which travels the ordinary error path, so the session ends and the thread is released;
- a thread interrupt is honoured the same way, since an interrupt means whoever owns the thread wants it back.

The bound is therefore "one block", not "immediately": a single operation already inside a blocking call ends when *its* own deadline fires — which is why every external access has one. Cancelling a session that has already ended changes nothing.

**Errors.** An `add` error happens before a session exists — an unknown rule, or a rule that cannot be instantiated — so it is logged against the *rule* with no session id, and reported to the caller. Every other error path belongs to a session and is recorded as a transition on it.

**Trigger-driven sessions walk the same machine.** The phases are not skipped, they simply happen back to back: the arriving message adds, initializes and starts the session, and delivering the outcome — the HTTP response, or the completed handling of a polled item — archives it. The start and result deadlines do not apply, since no external caller is involved; the finish deadline does.

### Trigger-Driven Execution

A rule whose entry point is a trigger is not executed on demand: the engine keeps its port open, or runs its schedule, and runs the rule once per received message. **When** the endpoint opens or the schedule starts is declared by the trigger's `deployment` field:

- `on_load` (default) — the engine opens the endpoint as soon as the rule is loaded.
- `manual` — the endpoint stays closed until an engine admin deploys the rule explicitly. Undeploying closes it again; unloading the rule undeploys it first.

For a trigger-driven rule the phases collapse: the session is **created by the arriving message**, which also supplies the bound input, so the session id is generated at execution time (it exists for the log). There is no separate initialize phase, and **completion is the response itself** — for `http_listener`, sending the HTTP response — rather than a later request for the results.

For a [Scheduled Trigger](#scheduled-trigger) the same holds, with the tick as the source of messages: `processing: "individual"` creates **one session per item** found, `processing: "batch"` **one session per tick**, and completion is the end of the run — including the disposal action the rule performs on the item it consumed. A timer schedule (no `source`) creates one session per tick.

Listeners serve clients concurrently: the HTTP and TCP listeners accept connections and handle each in its own thread, so multiple messages are processed in parallel, each in its own isolated session. UDP has no connection to establish; datagrams are received and processed fire-and-forget. Schedules are the exception: one run at a time per rule, ticks that overlap a running poll are skipped and logged, and consumed items are claimed for the duration of the run.

### Logging and Audit

Every rule carries a log of its lifecycle, reviewable after the fact:

- rule level events: loaded, unloaded, deployed, undeployed;
- **every state transition of every session** — each entry carries the session id, the rule, the states moved between, a timestamp, and the reason;
- every error, whether it failed a session or was rejected before one existed (an unparsable message, an unknown path);
- for schedules: each tick, the items it consumed, skipped ticks, and every `on_error` disposal;
- rules stopped by the [Failure Policy](#failure-policy).

The requirement is **complete traceability**: any execution of any loaded rule — on demand, from a listener, or from a schedule — can be replayed from its log alone, from `added` to its terminal state. Trigger-driven sessions are logged exactly like on-demand ones, so a served request or a processed file stays auditable after its session leaves the execution context.

That log is the interface a management view is built on: listing the sessions of a rule, showing what is executing right now, and drilling into one session's transitions. Implementations should therefore expose it as queryable data — by rule, by session, by state, by time — and not only as a text stream.

**Memory is a hand-off buffer, not the archive.** Holding history in RAM is bounded by definition, and a busy rule would evict a quiet one's history long before anyone reads it. An implementation buffers events and hands them to durable storage on whichever comes first:

- the **session ends** — its story is complete at that point;
- the **batch fills** — stores are far cheaper to write in batches than row by row;
- the **flush interval elapses** — otherwise a rule that runs three times an hour keeps its lines in memory for hours, and loses them on a crash;
- the event is an **error** — the lines most needed after a failure are exactly the ones a crash would lose, so they go out immediately.

**When the archive is unavailable, processing continues.** A batch that cannot be written is spilled to local storage and replayed once the archive recovers. A logging outage must never become a processing outage, and must never silently lose the audit trail — the two failure modes an engine must not choose between.

The buffer doubles as a read cache, so a rule's recent history stays queryable while the archive is down.

**The archive is pluggable, and for now it is a file.** The reference implementation ships a local archive of JSON lines — one event per line, rotated by size with a bounded number of older files kept — because it is the simplest thing that genuinely survives a restart and needs no database to exist yet. The spill file uses the same format, so replaying a spill is an ordinary write. A relational or time-series store (ClickHouse and the like) is another implementation behind the same seam, reading the same records; nothing else in the engine changes when it arrives.

### Notifications

Reading the log after the fact is not enough for a failure that needs attention now, so the engine also **pushes** to notification channels, as it records them: every session that reaches `errored` or `expired`, every error that never reached a session, and every rule stopped by the failure policy.

- Channels are **engine configuration**, not part of the rule document — the same rule then behaves identically in every environment while alerts are routed per deployment.
- The engine provides an HTTP **webhook** channel, which posts the error object defined in [Error Handling](#error-handling) plus the rule key, session id and timestamp, and an **SMTP** channel for email. Implementations may add more.
- Notifications are delivered **off the execution thread**: a slow or unreachable channel never delays or fails a rule, it is logged and skipped.

The [Failure Policy](#failure-policy) is what keeps this from becoming a flood: a rule that is broken rather than intermittently failing is stopped, so it alerts once instead of on every tick.

---

## Procedures and Rule Composition

Criterion uses a **unified model**: a rule *is* a procedure. Any rule with an `id` (or `name`, for local procedures), an `input` contract, an `output` declaration, and `logic` can be invoked from another rule. There is no separate procedure formalism.

### The `call` Expression

`call` invokes another rule and yields its return value. It is a new Argument kind (alongside Literal, Value Reference, Return Literal, and Data Source Literal), so it can appear anywhere an Argument is accepted: assignments, dec-assigns, function inputs, conditions, and Return Blocks.

| Field | Required | Description |
|---|---|---|
| `call` | yes | Target identifier. Resolved first against the document's local `procedures` (by `name`), then against the engine's rule registry (by `id`). |
| `args` | no | Map of argument name → Argument. Must satisfy the callee's `input` contract. |

```json
{
  "var": "bmi",
  "type": "decimal",
  "=": {
    "call": "bmi-calculator",
    "args": { "weight_kg": "$weight", "height_m": "$height" }
  }
}
```

Compile-time validation:

- The target must exist (local procedure or registry). Unknown target: `ERROR: unknown call target 'x'`.
- Every required input of the callee must appear in `args`; each arg's type must match the callee's declared input type.
- The callee must declare `output`; the `call` expression's type is the callee's `output.type`.
- Call cycles (direct or indirect recursion) are a compile-time error in v1: `ERROR: call cycle detected: a → b → a`.

As a standalone block, `call` accepts an optional `result` binding (same convention as Action Blocks) when the caller wants the value without an explicit dec-assign, or no binding at all when the callee is invoked for its actions only:

```json
{ "call": "audit-writer", "args": { "rule_id": "$ruleId", "outcome": "$outcome" } }
```

### Local Procedures

A document may declare private helpers in a top-level `procedures` array. Each entry is rule-shaped: `name` (required, unique in the document), `input`, `output` (required), `logic`. Local procedures are callable only from the same document — they are not registered, not versioned, and not part of the document's public contract.

```json
{
  "name": "Order Total With Tax",
  "input": [ { "var": "subtotal", "type": "decimal" } ],
  "output": { "type": "decimal" },
  "procedures": [
    {
      "name": "apply_tax",
      "input": [ { "var": "amount", "type": "decimal" } ],
      "output": { "type": "decimal" },
      "logic": [
        { "return": { "*": ["$amount", 1.21] } }
      ]
    }
  ],
  "logic": [
    { "return": { "call": "apply_tax", "args": { "amount": "$subtotal" } } }
  ]
}
```

An error returned by a callee propagates to the caller and stops execution (`CALL_FAILED`, with the callee's error nested under `cause`), exactly as a failed data source does — see [Error Handling](#error-handling).

---

## Object and Array Construction

Mapping and transformation require building new values, not only extracting them. Because a bare JSON object is interpreted as a function call, construction uses explicit constructor keys. Both constructors accept any Argument (literals, `$references`, function results, Data Source Literals, `call` expressions) and nest freely.

**`object`** — builds a new `object` from a key → Argument map:

```json
{
  "var": "summary",
  "type": "object",
  "=": {
    "object": {
      "id": "$patient_id",
      "bmi": { "/": ["$weight", { "*": ["$height", "$height"] }] },
      "reviewed": false,
      "tags": { "array": ["intake", "$source_system"] }
    }
  }
}
```

**`array`** — builds a new `array` from an ordered list of Arguments. All elements must resolve to the same type (arrays are homogeneous); a mixed-type constructor is a compile-time error.

```json
{
  "var": "coords",
  "type": "array",
  "items": "decimal",
  "=": { "array": ["$lat", "$lon"] }
}
```

---

## Functions

Functions can receive 0..N input parameters, which will be a type of [Argument](#arguments) and will return a Literal Argument. In general, the result of a Function will be assigned to a Variable or used as input for another Function.


### Logic

Logic functions are boolean functions (return true or false), and have boolean [Arguments](#arguments) as input.

#### And

The result is `true` if both input [Arguments](#arguments) are `true`, otherwise the result will be `false`. In this example, we show the `and` function being called using boolean Literal Arguments `true` and `false`, though any of the inputs can be any type of Argument (Literal, Variable Reference, Return Literal or Data Source Literal).

```json
{
  "&&": [true, false]
}
```

#### Or

Returns `true` if at least one of the two input Arguments is `true`, otherwise returns `false`.

```json
{
  "||": [true, false]
}
```

#### Not

Returns `true` if the input Argument is `false`, and `false` if the input Argument is `true`. Takes exactly one boolean Argument.

```json
{
  "!": true
}
```

#### Xor

Returns `true` if exactly one of the two input Arguments is `true`. If both are `true` or both are `false`, returns `false`.

```json
{
  "xor": [true, false]
}
```




### Comparison

All comparison functions return `boolean`. Comparison operators are overloaded: they work on any type that has an order relationship, as long as both operands are compatible. Compatibility is checked at rule compilation time — a type mismatch is a compile-time error, not a runtime error.

**Comparable type pairs:**

| Left type | Right type | Notes |
|---|---|---|
| `integer` | `integer` | exact match |
| `decimal` | `decimal` | exact match |
| `integer` | `decimal` | numeric widening — allowed |
| `string` | `string` | lexicographic order |
| `date` | `date` | chronological order |
| `datetime` | `datetime` | chronological order |

Any other combination (e.g. `string` vs `integer`, `date` vs `decimal`) is a compile-time type mismatch error.

When `integer` and `decimal` are compared, the `integer` is widened to `decimal` for the comparison. The original variable is not mutated.

Examples of valid and invalid usage:

```json
{ "var": "score",  "type": "integer" }
{ "var": "cutoff", "type": "decimal" }
{ "var": "label",  "type": "string"  }
```

```json
{ "<": ["$score", 50] }
```
Valid — `integer` compared to `integer` literal.

```json
{ "<": ["$score", "$cutoff"] }
```
Valid — `integer` vs `decimal`, numeric widening applies.

```json
{ "<": ["$score", "$label"] }
```
`ERROR: type mismatch — '<' cannot compare 'integer' and 'string'`

#### Lower Than

This function will return `true` if the value represented by the first Argument is lower than the value represented by the second Argument, otherwise it will return `false`.

```json
{
  "<": [1, 2]
}
```

#### Greater Than

Returns `true` if the value of the first Argument is greater than the value of the second Argument, otherwise returns `false`.

```json
{
  ">": [1, 2]
}
```

#### Equals To

Returns `true` if both Arguments represent the same value. Both Arguments must be of the same type.

```json
{
  "==": [1, 2]
}
```

#### Not Equals To / Different Than

Returns `true` if the Arguments have different values or are of different types, otherwise returns `false`.

```json
{
  "!=": [1, 2]
}
```

#### Lower Or Equals

Returns `true` if the value of the first Argument is lower than or equal to the value of the second Argument, otherwise returns `false`.

```json
{
  "<=": [1, 2]
}
```

#### Greater Or Equals

Returns `true` if the value of the first Argument is greater than or equal to the value of the second Argument, otherwise returns `false`.

```json
{
  ">=": [1, 2]
}
```




### Arithmetic

Arithmetic functions operate on numeric Arguments (`integer` and `decimal`). When both inputs are `integer` the result is `integer`, except for Division which always returns `decimal`. If either input is `decimal`, the result is `decimal`.

> **Precision note:** Numbers with a decimal point are represented as the native `decimal` type of the host platform (e.g. `BigDecimal` in Java, `Decimal` in Python), not as IEEE 754 floating-point. This guarantees exact decimal arithmetic and avoids precision loss.

#### Increment

Increments the value "in place" and returns it. If the input Argument is a Variable Reference, it will increment the value of that variable.

```json
{
  "++": "$myNumber"
}
```


#### Decrement

Decrements the value "in place" and returns it. If the input Argument is a Variable Reference, it will decrement the value of that variable.

```json
{
  "--": "$myNumber"
}
```

#### Addition

Returns the sum of two numeric Arguments.

```json
{
  "+": [1, 2]
}
```

#### Subtraction

Returns the result of subtracting the second Argument from the first.

```json
{
  "-": [1, 2]
}
```

#### Division

Returns the result of dividing the first Argument by the second. Always returns `decimal`. The second Argument must not be zero.

```json
{
  "/": [1, 2]
}
```

#### Multiplication

Returns the product of two numeric Arguments.

```json
{
  "*": [1, 2]
}
```
#### Modulus

Returns the remainder of dividing the first Argument by the second. Both Arguments must be `integer`.

```json
{
  "%": [1, 2]
}
```


### Strings

String functions operate on `string` Arguments. Unless otherwise noted, they return a `string`.

#### Concat

Returns a new string by joining two or more string Arguments together.

```json
{
  "concat": ["$firstName", " ", "$lastName"]
}
```

#### Length

Returns the number of characters in a string as an `integer`.

```json
{
  "length": "$description"
}
```

#### Trim

Returns the string with leading and trailing whitespace removed.

```json
{
  "trim": "$rawInput"
}
```

#### ToUpper

Returns the string with all characters converted to uppercase.

```json
{
  "toUpper": "$code"
}
```

#### ToLower

Returns the string with all characters converted to lowercase.

```json
{
  "toLower": "$email"
}
```

#### Contains

Returns `true` if the first string Argument contains the second string Argument as a substring, otherwise returns `false`.

```json
{
  "contains": ["$body", "error"]
}
```

#### StartsWith

Returns `true` if the first string Argument starts with the second string Argument, otherwise returns `false`.

```json
{
  "startsWith": ["$url", "https"]
}
```

#### EndsWith

Returns `true` if the first string Argument ends with the second string Argument, otherwise returns `false`.

```json
{
  "endsWith": ["$filename", ".json"]
}
```

#### Substring

Returns a portion of the string starting at the index given by the second Argument and ending before the index given by the third Argument. Indices are zero-based.

```json
{
  "substring": ["$text", 0, 5]
}
```

#### Replace

Returns a new string with all occurrences of the second Argument replaced by the third Argument.

```json
{
  "replace": ["$template", "{name}", "$userName"]
}
```

---

### Collection Functions

Collection functions never mutate their inputs — they return new values.

| Function | Signature | Returns |
|---|---|---|
| `size` | `[array]` or `[object]` | `integer` — element count / key count |
| `get` | `[array, index]` or `[object, key]` | the element / value (see typing note) |
| `set` | `[array, index, value]` or `[object, key, value]` | new array / object with the entry replaced or added |
| `merge` | `[object, object]` | new object; keys from the second override the first |
| `keys` | `[object]` | `array` of `string` |
| `has` | `[object, key]` | `boolean` |
| `in` | `[value, array]` | `boolean` — membership test |
| `indexOf` | `[array, value]` | `integer` — first index, `-1` if absent |
| `append` | `[array, value]` | new array with the value added at the end |
| `slice` | `[array, start, end]` | new array, zero-based, end-exclusive |
| `sort` | `[array]` or `[array, "asc"\|"desc"]` | new sorted array (element type must be comparable) |
| `distinct` | `[array]` | new array with duplicates removed, first occurrence order |
| `join` | `[array, separator]` | `string` |
| `split` | `[string, separator]` | `array` of `string` (separator is a literal, not a pattern) |

`concat` is overloaded: with array inputs it concatenates arrays; with string inputs it concatenates strings.

**Typing note on `get`:** for arrays, the result type is the array's `items` type, checked at compile time. For `object` (schema-less), the result type cannot be known statically; the value is checked against the target variable's declared type at execution time — the same exception to compile-time-only checking that applies to Data Source extraction.

```json
{ "var": "first_tag", "type": "string",  "=": { "get": ["$tags", 0] } },
{ "var": "enriched",  "type": "object",  "=": { "merge": ["$record", { "object": { "processed": true } }] } },
{ "var": "csv_line",  "type": "string",  "=": { "join": ["$fields", ","] } },
{ "var": "parts",     "type": "array",   "items": "string", "=": { "split": ["$csv_line", ","] } }
```

---

### Date and Time Functions

| Function | Signature | Returns |
|---|---|---|
| `now` | `[]` | `datetime` — current instant, UTC, from the engine clock |
| `today` | `[]` | `date` — current date, UTC |
| `parseDate` | `[string, pattern]` | `date` |
| `parseDatetime` | `[string, pattern]` | `datetime` |
| `formatDate` | `[date\|datetime, pattern]` | `string` |
| `dateAdd` | `[date\|datetime, amount, unit]` | same type as first argument |
| `dateDiff` | `[a, b, unit]` | `integer` — `a` minus `b`, truncated toward zero |
| `yearsAgo` | `[date, years]` | `boolean` — `true` if the date is at least N years before today |

`unit` is one of: `"years"`, `"months"`, `"days"`, `"hours"`, `"minutes"`, `"seconds"` (time units valid only for `datetime`). `pattern` uses Unicode date field symbols (`yyyy`, `MM`, `dd`, `HH`, `mm`, `ss`). A failed parse is a runtime error.

`yearsAgo` originates in the reference implementation and is adopted as specified; it is the idiomatic age check:

```json
{ "if": { "yearsAgo": ["$birth_date", 18] }, "then": [ { "return": "ADULT" } ], "else": [ { "return": "MINOR" } ] }
```

```json
{ "var": "cutoff",   "type": "datetime", "=": { "dateAdd": [{ "now": [] }, -30, "days"] } },
{ "var": "age_days", "type": "integer",  "=": { "dateDiff": [{ "today": [] }, "$birth_date", "days"] } },
{ "var": "label",    "type": "string",   "=": { "formatDate": ["$created_at", "yyyy-MM-dd"] } }
```

---

### Regular Expression Functions

| Function | Signature | Returns |
|---|---|---|
| `matches` | `[string, pattern]` or `[string, pattern, flags]` | `boolean` — `true` if the pattern matches anywhere in the string; use `^`/`$` anchors for full-string matching |
| `regexExtract` | `[string, pattern]`, `[string, pattern, group]` or `[string, pattern, group, flags]` | `string` — first match; with a `group` index, that capture group. No match yields `null` (see Null Handling) |
| `regexReplace` | `[string, pattern, replacement]` or `[string, pattern, replacement, flags]` | `string` — all occurrences replaced; `$1`…`$n` in the replacement refer to capture groups |

```json
{ "if": { "matches": ["$email", "^[^@]+@[^@]+$"] }, "then": [ ... ] },
{ "var": "area_code", "type": "string", "=": { "regexExtract": ["$phone", "\\((\\d{3})\\)", 1] } },
{ "var": "clean",     "type": "string", "=": { "regexReplace": ["$text", "\\s+", " "] } },
{ "if": { "matches": ["$code", "^abc$", "i"] }, "then": [ ... ] }
```

Patterns follow the [Criterion Regex Profiles](#criterion-regex-profiles). These three functions accept the **core** profile.

`flags` is an optional string of single-letter flags, in any order:

| Flag | Meaning |
|---|---|
| `i` | Case-insensitive, using Unicode simple case folding |
| `m` | Multiline: `^` and `$` also match at line boundaries |
| `s` | Dot matches line terminators as well |

No other flag is valid. JavaScript's `g` and `y` have no equivalent: they are matcher state in that language, while here the behaviour is fixed per function — `matches` searches, `regexExtract` takes the first match, `regexReplace` replaces every occurrence.

---

### Criterion Regex Profiles

Every regex in a Criterion document is written in **ECMAScript regular expression syntax** (ECMA-262). ECMAScript is the reference flavour because it is small, precisely specified, and the one most rule authors already know.

Engines differ, though, and a rule is a portable artifact: the same pattern must select the same files and validate the same values everywhere. So the spec does not say "ECMAScript, roughly" — it defines **profiles**, and each place a pattern can appear declares which profile applies. A pattern outside its profile is a **compile-time error**, never a silently different match.

| Profile | Where it applies | What it allows |
|---|---|---|
| **simple** | File selection (`filter_regex`, `exclude_regex`) and any other pattern matched against a name or identifier | Literals, character classes, quantifiers (greedy and lazy), alternation, groups (capturing and non-capturing), anchors `^ $ \b \B`, escapes. **No lookaround, no backreferences.** |
| **core** | `matches`, `regexExtract`, `regexReplace` | Everything in **simple**, plus lookahead `(?=…)` / `(?!…)`, fixed-length lookbehind `(?<=…)` / `(?<!…)`, named groups `(?<name>…)` with `\k<name>`, and backreferences `\1`…`\9`. |
| **extended** | Nothing in v1 — reserved | Variable-length lookbehind and Unicode property escapes `\p{…}`. An engine that cannot support these must reject them; a future spec version may promote them into **core**. |

**Why simple exists.** File names come from outside the system, and a scheduled reader processes them unattended. The simple profile is the subset a finite-automaton engine can execute, which buys two things: file selection is portable to automaton-based engines (Go's `regexp`, Rust's `regex`) with no backtracking library, and on those engines a hostile name cannot cause catastrophic backtracking at all.

Note what this does **not** say. On a backtracking engine — Java, .NET, PCRE, Python — a simple-profile pattern can still backtrack exponentially: `^(.*a){20}$` uses nothing but quantifiers and groups. The profile bounds *what can be expressed*, not what a given engine costs to run it. Implementations built on a backtracking engine must therefore apply the execution guard below to **every** profile.

**Fixed semantics.** These points differ between engines and are therefore pinned by the spec, whatever the host engine's defaults are:

| Element | Criterion semantics |
|---|---|
| `\d` | `[0-9]` exactly. Never locale- or Unicode-extended. |
| `\w` | `[A-Za-z0-9_]` exactly. |
| `\s` | ECMAScript's set exactly: `U+0009`, `U+000A`, `U+000B`, `U+000C`, `U+000D`, `U+0020`, `U+00A0`, `U+1680`, `U+2000`–`U+200A`, `U+2028`, `U+2029`, `U+202F`, `U+205F`, `U+3000`, `U+FEFF`. |
| `^` / `$` | Start and end **of the whole input**. With `m`, also at line boundaries. `$` never matches before a trailing line terminator unless `m` is set. |
| `.` | Any character except `U+000A`, `U+000D`, `U+2028`, `U+2029`. With `s`, any character. |
| `i` | Unicode simple case folding. |
| `[]` / `[^]` | Empty class matches nothing; negated empty class matches any character. |
| Unknown escapes | An escape that is not defined by ECMA-262 (`\-`, `\ `, …) is a compile-time error, not a literal. |
| Backreference to a group that did not participate | **Does not match.** This is the one deliberate divergence from ECMA-262, where such a backreference matches the empty string. Java, Python, PCRE and .NET all fail the match instead, and emulating the ECMAScript behaviour requires conditional constructs most engines do not have — so the spec pins the majority semantics rather than making every implementer emulate an outlier. |
| Matching mode | Functions **search** for a match; file selection fields must match the **whole name**. Anchors in a selection pattern are therefore redundant but allowed. |

**Execution guard.** Patterns come from rule authors, and inputs may come from outside. An implementation must bound pattern execution (by steps, or by time) and raise `REGEX_LIMIT_EXCEEDED` when the bound is hit, in the same spirit as `max_iterations` on `while`. The bound is implementation-defined and should be configurable.

The guard applies to every profile on a backtracking engine. Only an automaton-based engine satisfies it for free, and only for the patterns it can execute — which is exactly the **simple** profile.

#### Notes for Implementers

ECMAScript is the *contract*, not necessarily the host's regex library. Most platforms have an engine strictly more powerful than ECMAScript, so the work is a **validating translation**: reject what falls outside the profile, and rewrite the handful of constructs whose meaning differs. Writing a regex engine from scratch is never the right answer.

| Platform | Native engine | What to watch |
|---|---|---|
| **JavaScript / TypeScript** | ECMAScript | The reference — but not a free pass. Validate the profile, refuse `g`/`y` and inline flags, and note the one divergence above: a backreference to a non-participating group must be made to fail rather than match empty. |
| **Java** | `java.util.regex` | Superset. Rewrite `$`→`\z` and `^`→`\A` without `m`; expand `\s` to the explicit ECMAScript class; force `UNICODE_CASE` with `i` and keep `UNICODE_CHARACTER_CLASS` off; `.` also excludes ``, so rewrite it; `[]`/`[^]` are syntax errors and must be rewritten; unknown escapes throw; lookbehind is bounded only; a backreference to a non-participating group fails instead of matching empty; `\u{…}` must become `\x{…}`. |
| **.NET** | `System.Text.RegularExpressions` | Superset, and `RegexOptions.ECMAScript` exists — but it only covers `\d\w\s` semantics and is incompatible with several other options, so it is a partial help, not a solution. `\d`/`\w` are Unicode by default; `$` matches before a trailing newline (use `\z`); variable-length lookbehind is supported (allow only if the profile does). |
| **PHP** | PCRE2 | Superset. `$` matches before a final newline unless the `D` modifier is set; set `u` for UTF-8 subjects or non-ASCII names break; `\d`/`\w` are ASCII by default (good) but change under `u` with `UCP`; lookbehind is bounded; `pcre.backtrack_limit` gives the execution guard for free. |
| **Python** | `re` | Named groups use `(?P<name>…)`, so `(?<name>…)` must be rewritten; `\d`/`\w` are Unicode on `str` — pass `re.ASCII`; `$` matches before a trailing newline (use `\Z`); no variable-length lookbehind. The third-party `regex` module lifts several of these limits. |
| **Go** | `regexp` (RE2) | **No lookaround, no backreferences** — the **core** profile cannot be translated. Use it directly for **simple** (a natural fit, linear time), and add `regexp2` for the functions, or reject core patterns explicitly. Otherwise close: `$` is end of text unless `(?m)`, `\d\w\s` are ASCII. |
| **Rust** | `regex` crate | Same RE2 family and the same limitation; `fancy-regex` provides lookaround and backreferences when the core profile is needed. |
| **C++** | `std::regex` (ECMAScript grammar) | Deceptive: the default grammar *is* ECMA-262 based, but at an ES3 level — no named groups, no lookbehind, no Unicode handling, and notoriously slow with no execution guard. Prefer PCRE2, RE2 or CTRE and treat translation as for the other platforms. |
| **Ruby** | Onigmo | `^`/`$` are **line** anchors by default — always rewrite to `\A`/`\z`. Named groups match ECMAScript syntax. |

Implementations must publish which profiles they support and must fail loudly — never silently approximate. The repository's regex conformance cases (`conformance/regex/`) are the check: an implementation is conformant when it agrees with every case, including the ones that must be rejected.

---

### Type Conversion Functions

The Data Source Literal `transform` values are also available as ordinary functions, usable in any expression: `toString`, `toInt`, `toDecimal`, `toBoolean`, `toDate`, `toDatetime`. Each takes one Argument and returns the converted value. A conversion that cannot be performed (e.g. `toInt` of `"abc"`) is a runtime error — no silent fallback (see Type Coercion Rules).

```json
{ "var": "port_num", "type": "integer", "=": { "toInt": "$port_string" } }
```

---

## External Access Types

Access types define the transport mechanism used by both Data Source Blocks (read) and Action Blocks (write). They are not tied to either concept — the same `http` access type that performs a GET for a Data Source can perform a POST in an Action Block.

Defined access types:

| Type | Description |
|---|---|
| `http` | HTTP/HTTPS request. Method determines direction: `GET` for data sources, `POST`/`PUT`/`DELETE` for actions. |
| `db` | Database access. Query type determines direction: `SELECT` for data sources, `INSERT`/`UPDATE`/`DELETE` for actions. |
| `file` | File system access. Read for data sources, write for actions. |

### HTTP Access Type

The `http` access type supports authentication, custom headers, query parameters, in-URL variable substitution, and request bodies.

| Field | Required | Description |
|---|---|---|
| `url` | yes | Target URL. May contain `$variable` references resolved at execution time. |
| `method` | yes | HTTP method: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`. |
| `auth` | no | Authentication configuration. See [HTTP Authentication](#http-authentication) below. |
| `headers` | no | Map of header names to values. Values may be literal strings or `$variable` references. |
| `params` | no | Map of URL query parameter names to values. Values may be literal strings or `$variable` references. Appended as `?key=value&...` to the URL. |
| `body` | no | Request body. Valid for `POST`, `PUT`, `PATCH`. May be a literal object or a `$variable` reference. |

#### In-URL Variable Substitution

`$variable` references embedded in the `url` string are resolved to their current rule variable values before the request is sent. This enables dynamic endpoint paths without string concatenation.

```json
{
  "source": "patient",
  "type": "JSON",
  "access": {
    "type": "http",
    "url": "https://my-fhir-server/Patient/$patient_id",
    "method": "GET"
  }
}
```

If `$patient_id` is `"12345"` at execution time, the resolved URL is `https://my-fhir-server/Patient/12345`. A `$variable` reference in the URL that does not match a declared rule variable is a compile-time error.

#### HTTP Authentication

The `auth` field selects an authentication strategy. Three strategies are defined:

**`basic`** — sends Base64-encoded `username:password` as an `Authorization: Basic ...` header:

```json
"auth": {
  "type": "basic",
  "username": "$apiUser",
  "password": "$apiPass"
}
```

**`bearer`** — sends a token as `Authorization: Bearer <token>`:

```json
"auth": {
  "type": "bearer",
  "token": "$authToken"
}
```

**`api_key`** — injects a key/value pair into a header or query parameter:

```json
"auth": {
  "type": "api_key",
  "name": "X-API-Key",
  "value": "$apiKey",
  "in": "header"
}
```

```json
"auth": {
  "type": "api_key",
  "name": "api_key",
  "value": "$apiKey",
  "in": "query"
}
```

The `in` field accepts `"header"` or `"query"`. All credential fields (`username`, `password`, `token`, `value`) accept `$variable` references.

#### HTTP Examples

**GET with bearer auth, custom headers, and in-URL variable:**

```json
{
  "source": "patient",
  "type": "JSON",
  "access": {
    "type": "http",
    "url": "https://my-fhir-server/Patient/$patient_id",
    "method": "GET",
    "auth": {
      "type": "bearer",
      "token": "$authToken"
    },
    "headers": {
      "Accept": "application/fhir+json",
      "X-Tenant-Id": "$tenantId"
    }
  }
}
```

**GET with query parameters:**

```json
{
  "source": "encounters",
  "type": "JSON",
  "access": {
    "type": "http",
    "url": "https://my-fhir-server/Encounter",
    "method": "GET",
    "auth": {
      "type": "bearer",
      "token": "$authToken"
    },
    "params": {
      "patient": "$patient_id",
      "date": "$encounter_date",
      "_count": "100"
    }
  }
}
```

**POST with body and bearer auth:**

```json
{
  "source": "analysis_result",
  "type": "JSON",
  "access": {
    "type": "http",
    "url": "https://api.example.com/analyze",
    "method": "POST",
    "auth": {
      "type": "bearer",
      "token": "$serviceToken"
    },
    "headers": {
      "Content-Type": "application/json"
    },
    "body": {
      "patient_id": "$patientId",
      "criteria": "$criteria"
    }
  }
}
```

**GET with basic auth:**

```json
{
  "source": "lab_results",
  "type": "JSON",
  "access": {
    "type": "http",
    "url": "https://lab-api.example.com/results/$patient_id",
    "method": "GET",
    "auth": {
      "type": "basic",
      "username": "$labUser",
      "password": "$labPass"
    },
    "headers": {
      "Accept": "application/json"
    }
  }
}
```

**GET with API key in query:**

```json
{
  "source": "drug_interactions",
  "type": "JSON",
  "access": {
    "type": "http",
    "url": "https://drug-api.example.com/interactions",
    "method": "GET",
    "auth": {
      "type": "api_key",
      "name": "api_key",
      "value": "$drugApiKey",
      "in": "query"
    },
    "params": {
      "drug1": "$medication_a",
      "drug2": "$medication_b"
    }
  }
}
```

---

### FILE Access Type

The `file` access type reads data from a local file system path or a remote file server (FTP/SFTP). Supported formats: `JSON`, `CSV`, `XLSX`. The source may be a single file, the files of a directory, or a whole directory tree.

| Field | Required | Description |
|---|---|---|
| `path` | yes (local) | Absolute path to a file or directory. Mutually exclusive with `remote`. |
| `remote` | yes (FTP/SFTP) | Remote connection object. Mutually exclusive with `path`. |
| `recursive` | no | `true` walks the subdirectories of a directory `path`. Ignored for a single-file path. |
| `filter` | no | Include glob, or list of globs, matched against the file name (e.g. `"*.csv"` or `["*.hl7", "*.txt"]`). |
| `filter_regex` | no | Include regex matched against the whole file name, **simple** profile (see [Criterion Regex Profiles](#criterion-regex-profiles)). Mutually exclusive with `filter`. |
| `exclude` | no | Exclude glob, or list of globs, applied after the include match. |
| `exclude_regex` | no | Exclude regex matched against the whole file name, **simple** profile. Applied after the include match. Mutually exclusive with `exclude`. |
| `case_sensitive` | no | `true` (default) or `false`. Applies to every name match — globs and regexes, include and exclude — so a case-insensitive selection does not need doubled patterns (`*.json` plus `*.JSON`). |
| `format` | no | Format hint: `json`, `csv`, `xlsx`. Inferred from file extension if omitted. |
| `csv_options` | no | CSV-specific options object. Supported fields: `delimiter` (string), `has_header` (boolean). |
| `min_age` | no | Minimum age in seconds, measured from the file's last modification. Files younger than this are ignored — the guard against reading a file another process is still writing. Applies to single files and to directory listings. |

**Selection** is three independent dimensions, not one list of alternatives:

1. **What is scanned** — `path` (a file, or a directory) plus `recursive`.
2. **Which names are included** — `filter` *or* `filter_regex`; omitting both takes every file.
3. **Which names are excluded** — `exclude` *or* `exclude_regex`; applied after the include match.

Only those two pairs are exclusive choices. `recursive` composes with either include form and either exclude form, and both exclusions apply to a single-file `path` as well. Globs follow the platform glob syntax, where `*` also matches a leading dot — exclude `".*"` to skip hidden files.

Regexes here are restricted to the **simple** profile, and are matched against the **whole** file name. The restriction is deliberate: names arrive from outside the system and are matched unattended on every tick, so the patterns allowed are those a finite-automaton engine can execute — no lookaround, no backreferences. A pattern outside the profile is rejected at compile time. On engines that match by backtracking, the execution guard still applies here.

A file must satisfy the include match, survive the exclusions, and pass `min_age` to be read.

```json
{
  "type": "file",
  "path": "/data/in",
  "recursive": true,
  "filter": ["*.hl7", "*.txt"],
  "exclude": ["*.part", ".*"],
  "min_age": 30
}
```

**Remote connection object fields** (FTP/SFTP):

| Field | Required | Description |
|---|---|---|
| `protocol` | yes | `ftp` or `sftp`. |
| `host` | yes | Remote host. Accepts `$variable`. |
| `port` | no | Port. Defaults: FTP = 21, SFTP = 22. |
| `path` | yes | Path to a file or directory on the remote host. Accepts `$variable` and in-path variable substitution. |
| `credentials` | no | Object with `username` and `password`, both accepting `$variable`. |
| `filter` | no | Glob pattern for directory listings (e.g. `"feed_*.csv"`). |

**Supported formats:**

| Format | Notes |
|---|---|
| `json` | Single document or array of documents. |
| `csv` | Each row becomes an object. Named fields require `has_header: true`. |
| `xlsx` | First sheet is read by default. |

#### FILE Examples

**Single local JSON file:**

```json
{
  "source": "config",
  "type": "JSON",
  "access": {
    "type": "file",
    "path": "/etc/rules/config.json"
  }
}
```

**All CSV files in a local directory:**

```json
{
  "source": "monthly_reports",
  "type": "array",
  "access": {
    "type": "file",
    "path": "/data/reports/",
    "filter": "*.csv",
    "format": "csv",
    "csv_options": {
      "delimiter": ",",
      "has_header": true
    }
  }
}
```

**Single XLSX file:**

```json
{
  "source": "reference_table",
  "type": "array",
  "access": {
    "type": "file",
    "path": "/data/reference/codes.xlsx",
    "format": "xlsx"
  }
}
```

**Remote SFTP — single file with in-path variable:**

```json
{
  "source": "patient_export",
  "type": "JSON",
  "access": {
    "type": "file",
    "remote": {
      "protocol": "sftp",
      "host": "$sftpHost",
      "port": 22,
      "path": "/exports/patients/$patientId.json",
      "credentials": {
        "username": "$sftpUser",
        "password": "$sftpPass"
      }
    }
  }
}
```

**Remote FTP — all CSV files in a folder:**

```json
{
  "source": "daily_feeds",
  "type": "array",
  "access": {
    "type": "file",
    "remote": {
      "protocol": "ftp",
      "host": "$ftpHost",
      "path": "/incoming/feeds/",
      "credentials": {
        "username": "$ftpUser",
        "password": "$ftpPass"
      },
      "filter": "feed_*.csv"
    },
    "format": "csv",
    "csv_options": {
      "delimiter": ";",
      "has_header": true
    }
  }
}
```

### DB Access Type

The `db` access type executes a SQL query against a relational database. The connection can be referenced by a pre-configured name (from the engine's connection registry) or specified inline with full credentials.

| Field | Required | Description |
|---|---|---|
| `connection` | yes | Named connection reference (string) or inline connection object. |
| `query` | yes | SQL query. Positional placeholders (`$1`, `$2`, ...) are replaced by values in `params` in order. |
| `params` | no | Ordered list of `$variable` references or literals bound to query placeholders. |

**Inline connection object fields:**

| Field | Required | Description |
|---|---|---|
| `driver` | yes | Database driver: `postgresql`, `mysql`, `mssql`, `oracle`, `sqlite`. |
| `host` | yes | Database host. Accepts `$variable`. |
| `port` | no | Database port. Defaults to driver default if omitted. |
| `database` | yes | Database or schema name. Accepts `$variable`. |
| `credentials` | no | Object with `username` and `password`, both accepting `$variable`. |
| `options` | no | Driver-specific key/value options (e.g. `encrypt`, `connection_timeout`). |

#### DB Examples

**Named connection reference:**

```json
{
  "source": "patient_record",
  "type": "object",
  "access": {
    "type": "db",
    "connection": "main",
    "query": "SELECT id, name, birth_date FROM patients WHERE id = $1",
    "params": ["$patientId"]
  }
}
```

**Inline connection with credentials:**

```json
{
  "source": "patient_record",
  "type": "object",
  "access": {
    "type": "db",
    "connection": {
      "driver": "postgresql",
      "host": "$dbHost",
      "port": 5432,
      "database": "patients",
      "credentials": {
        "username": "$dbUser",
        "password": "$dbPass"
      }
    },
    "query": "SELECT id, name, birth_date FROM patients WHERE id = $1",
    "params": ["$patientId"]
  }
}
```

**Multi-parameter query:**

```json
{
  "source": "recent_encounters",
  "type": "array",
  "access": {
    "type": "db",
    "connection": "clinical_db",
    "query": "SELECT * FROM encounters WHERE patient_id = $1 AND date >= $2 ORDER BY date DESC LIMIT 10",
    "params": ["$patientId", "$cutoffDate"]
  }
}
```

**Inline connection with driver options:**

```json
{
  "source": "audit_summary",
  "type": "object",
  "access": {
    "type": "db",
    "connection": {
      "driver": "mssql",
      "host": "$reportingHost",
      "database": "audit",
      "credentials": {
        "username": "$auditUser",
        "password": "$auditPass"
      },
      "options": {
        "encrypt": true,
        "connection_timeout": 30
      }
    },
    "query": "SELECT COUNT(*) AS total FROM events WHERE rule_id = $1",
    "params": ["$ruleId"]
  }
}
```

---

### S3 Object Storage

`s3` is a third `remote` protocol of the FILE access type (and FILE Action), covering S3 and S3-compatible object stores.

| Field | Required | Description |
|---|---|---|
| `protocol` | yes | `"s3"`. |
| `bucket` | yes | Bucket name. Accepts `$variable`. |
| `region` | no | Region (e.g. `us-east-1`). May be required by the store; accepts `$variable`. |
| `endpoint` | no | Custom endpoint URL for S3-compatible stores (MinIO, Ceph, …). |
| `path` | yes | Object key, or key prefix when targeting multiple objects. Accepts in-path `$variable` substitution. |
| `filter` | no | Glob applied to keys under the prefix (e.g. `"*.json"`). |
| `credentials` | no | Object with `access_key_id` and `secret_access_key` (accept `$variable` or `secret` references). When omitted, the engine's ambient credentials (instance profile, environment) are used. |

```json
{
  "source": "exports",
  "type": "array",
  "access": {
    "type": "file",
    "remote": {
      "protocol": "s3",
      "bucket": "acme-data-lake",
      "region": "us-east-1",
      "path": "exports/patients/",
      "filter": "*.json",
      "credentials": {
        "access_key_id": { "secret": "s3_key_id" },
        "secret_access_key": { "secret": "s3_key_secret" }
      }
    },
    "format": "json"
  }
}
```

`mode: "append"` is not supported for `s3` in FILE Actions (objects are immutable); it is a compile-time error.

---

### Secret References

Credentials do not belong in rule inputs or literals. Wherever an access configuration accepts a credential value (`username`, `password`, `token`, api-key `value`, S3 keys), a **secret reference** may be used instead of a literal or `$variable`:

```json
"auth": {
  "type": "bearer",
  "token": { "secret": "fhir_api_token" }
}
```

The engine resolves the name against its secret store (environment, vault, configuration — implementation-defined) at execution time. Resolved secret values never appear in logs, error messages, or results. An unknown secret name is a runtime error (`SECRET_NOT_FOUND`); engines should validate referenced secret names at deployment time when possible.

Secret references are valid **only** inside access configurations (Data Sources, Actions, triggers). Using `{ "secret": ... }` in general expressions is a compile-time error — secrets cannot leak into the rule's data flow.

---

### Timeout and Retry

Every access configuration (Data Source or Action, any type) accepts two optional resilience fields:

| Field | Description |
|---|---|
| `timeout` | Seconds to wait for the operation before failing — for HTTP, both to connect and to receive the response. Integer. An engine default applies when omitted; there is never *no* deadline, because a peer that accepts a connection and never answers would otherwise hold the execution thread forever. |

For databases the deadline covers **connecting** and **running the statement**, and it is the engine's responsibility to enforce it whether or not the driver helps:

- where the driver supports a statement timeout, the engine sets it;
- where it does not, or ignores it, the engine **cancels the statement** itself once the deadline passes, and **closes its connection** when cancelling is not possible — closing is the only remaining way to release the thread and the server-side cursor.

Either way the failure is reported as `DB_TIMEOUT`, never as a call that silently never returns.
| `retry` | Retry policy object: `max_attempts` (integer, total attempts including the first), `backoff` (`none`, `fixed`, `exponential`), `initial_delay` (seconds before the first retry). |

Retries apply only to transport-level failures and, for HTTP, to `5xx` responses. Client errors (`4xx`), authentication failures, and parse errors are not retried. When attempts are exhausted, the operation fails with the structured error it would have produced without a retry policy.

```json
{
  "source": "patient",
  "type": "JSON",
  "access": {
    "type": "http",
    "url": "https://my-fhir-server/Patient/$patient_id",
    "method": "GET",
    "timeout": 10,
    "retry": {
      "max_attempts": 3,
      "backoff": "exponential",
      "initial_delay": 1
    }
  }
}
```

---

### Access Type Libraries

There is no "custom/extension access type" concept and no reserved namespace. Access types work like procedures: there are **native** ones (`http`, `db`, `file`) and there are **library** ones — declared in the same Criterion syntax, not in engine SDK code. Type names are plain strings; a library access type may become native in a later spec version without rules changing shape.

#### Concept

A library access type is a named, parameterized access definition that expands to a native (or other library) access configuration. It encapsulates a specialization — a FHIR client is HTTP with FHIR defaults baked in — while staying inside the formalism:

```json
{
  "access_type": "fhir",
  "params": [
    { "var": "server",   "type": "string" },
    { "var": "resource", "type": "string" },
    { "var": "res_id",   "type": "string" },
    { "var": "token",    "type": "string" }
  ],
  "access": {
    "type": "http",
    "url": "$server/$resource/$res_id",
    "method": "GET",
    "auth": { "type": "bearer", "token": "$token" },
    "headers": { "Accept": "application/fhir+json" }
  }
}
```

Using it in a rule is indistinguishable from using a native type — the fields of the `access` object are the library type's declared `params`:

```json
{
  "source": "patient",
  "type": "JSON",
  "access": {
    "type": "fhir",
    "server": "$fhirBaseUrl",
    "resource": "Patient",
    "res_id": "$patient_id",
    "token": "$authToken"
  }
}
```

At compilation the engine resolves the name — native types first, then library definitions — and expands the library access into its underlying native configuration, checking the supplied fields against the declared `params` exactly as `call` arguments are checked against a procedure's `input`. Everything downstream (variable resolution, secrets, `timeout`/`retry`, caching, error handling) applies to the expanded native access unchanged.

#### Libraries and Export

Mirroring local `procedures`, a document may also declare private access types in a top-level `access_types` array (same definition shape), usable only within that document.

Library definitions (access types, and reusable procedures alike) live in libraries that editors let rule authors select from. When a rule is exported for an engine to execute, **all its dependencies are bundled with it** — including every library definition it references. A rule package is therefore self-contained: the engine needs no out-of-band plugin installation to run it.

Because library types expand to native configurations, compile-time validation is always available — there is no schema-less deferred-validation case.

---

## Criterion Data Types

Every variable and function result in Criterion has one of the following types. The type determines what values a variable can hold and what operations are valid on it.

| Type | Description | JSON literal example |
|---|---|---|
| `boolean` | A truth value | `true` or `false` |
| `integer` | A whole number, positive or negative | `42`, `-7` |
| `decimal` | A number with a decimal part, represented with exact precision | `3.14`, `-0.5` |
| `string` | A sequence of characters | `"hello"` |
| `date` | A calendar date, encoded as an ISO 8601 string | `"2024-01-15"` |
| `datetime` | A date and time with timezone, encoded as ISO 8601 | `"2024-01-15T10:30:00Z"` |
| `array` | An ordered collection of values of the same type | `[1, 2, 3]` |
| `object` | An untyped key-value map | `{"key": "value"}` |

Declaration examples:

```json
{ "var": "active",     "type": "boolean"  }
{ "var": "age",        "type": "integer"  }
{ "var": "ratio",      "type": "decimal"  }
{ "var": "name",       "type": "string"   }
{ "var": "dob",        "type": "date"     }
{ "var": "created_at", "type": "datetime" }
{ "var": "scores",     "type": "array",   "items": "integer" }
{ "var": "payload",    "type": "object"   }
```

Arrays require an `items` field that specifies the type of each element. The `object` type is schema-less and can hold any key-value structure.

---

## Type System

Criterion is strongly typed. Every variable, every function input, and every block condition has a declared or inferred type. **All type checking is performed at rule compilation time.** A rule that contains a type mismatch anywhere in its logic must be rejected before execution begins — it must never be partially executed and then fail at runtime due to a type error.

The type requirements for each construct are:

| Construct | Type requirement |
|---|---|
| `if` condition | `boolean` |
| `while` condition | `boolean` |
| `&&`, `\|\|`, `!`, `xor` inputs | `boolean` |
| `<`, `>`, `==`, `!=`, `<=`, `>=` inputs | same type, or numeric-compatible (`integer` and `decimal`) |
| `+`, `-`, `*`, `/`, `%`, `++`, `--` inputs | `integer` or `decimal` |
| `%`, `++`, `--` inputs | `integer` only |
| String function inputs | `string` |
| `forEach` target | `array`; `as` binding inherits the `items` type |
| `return` value | must match the `output` type declared on the rule, if present |

When a variable reference is used as input to any of these constructs, the compiler resolves its declared type and checks it against the requirement. A mismatch is reported as a compile-time error identifying the construct, the expected type, and the actual type.

**Example — `if` condition must be `boolean`:**

```json
{ "var": "score", "type": "integer" }
```

```json
{
  "if": "$score",
  "then": [{ "return": true }]
}
```

`ERROR: type mismatch — 'if' condition must be 'boolean', got 'integer'`

**Example — logical operator inputs must be `boolean`:**

```json
{ "var": "age",    "type": "integer" }
{ "var": "active", "type": "boolean" }
```

```json
{ "&&": ["$age", "$active"] }
```

`ERROR: type mismatch — '&&' expects 'boolean' operands, got 'integer' for first operand`

**Example — arithmetic inputs must be numeric:**

```json
{ "var": "name", "type": "string" }
```

```json
{ "+": ["$name", 1] }
```

`ERROR: type mismatch — '+' expects numeric operands, got 'string'`

---

### Type Coercion Rules

**Permissive widening.** Lossless conversions are applied implicitly; lossy conversions are never implicit — they require an explicit conversion function or extraction `transform`.

Implicit (lossless) conversions:

| From | To | Where |
|---|---|---|
| `integer` | `decimal` | assignments, function arguments, comparisons, mixed arithmetic |
| `boolean`, `integer`, `decimal`, `date`, `datetime` | `string` | `concat` arguments only — each value is converted as by `toString` |

Everything outside this table is a type mismatch. Lossy conversions (`decimal`→`integer`, `string`→number, `datetime`→`date`, …) must be written explicitly (`toInt`, `toDecimal`, `formatDate`, …). When the offending types are statically known the mismatch is a compile-time error; when the value originates from dynamic data (extraction, object `get`) it surfaces as a runtime `CONVERSION_ERROR`.

```json
{ "var": "ratio", "type": "decimal", "=": "$count" }
```
Valid — `$count` is `integer`, widened on assignment.

```json
{ "concat": ["total: ", "$count"] }
```
Valid — `$count` converted to string inside `concat`.

```json
{ "var": "age", "type": "integer", "=": 3.14 }
```
`ERROR: type mismatch — cannot assign 'decimal' to 'integer' (no implicit narrowing; use toInt)` — never silently truncated to `3`.

---

### Null / Missing Value Handling

Criterion has a **native `null` value**. It is assignable to any variable regardless of declared type, and any function, procedure, or rule may produce it as a result.

**Producers of `null`:**

- The JSON literal `null` in an assignment or dec-assign: `{ "$x": null }`.
- An extraction (Data Source Literal) with no match — unless a `default` is specified.
- `regexExtract` with no match.
- `get` on a missing object key (use `has` to pre-check).
- A `call` whose callee returns `null`.

**Operating on `null`:** `isNull` is the only construct that accepts a possibly-null value; it returns `true`/`false` and is the canonical test. Every other operation — arithmetic, comparison (including `==`), logic, string and collection functions — produces a runtime error (`NULL_VALUE`) when an operand is `null`. Testing null via `{ "==": ["$x", null] }` is not supported; use `isNull`.

**Inputs are non-nullable by default.** A caller may not pass `null` for a regular input — doing so is rejected with the same structured-error mechanism as a missing required input (`code: "NULL_INPUT"`). For expressiveness, an input may be explicitly marked nullable with the `optional` flag:

```json
{ "var": "middle_name", "type": "string", "optional": true }
```

Semantics of the three input modes:

| Declaration | Caller omits it | Caller passes `null` |
|---|---|---|
| `{ "var": "x", "type": "t" }` | error `MISSING_REQUIRED_INPUT` | error `NULL_INPUT` |
| `{ "var": "x", "type": "t", "default": v }` | value is `v` | error `NULL_INPUT` |
| `{ "var": "x", "type": "t", "optional": true }` | value is `null` | value is `null` |

`optional` and `default` may be combined: omitted → `default`, explicit `null` → `null`. The `optional` flag applies equally to rule inputs and local procedure inputs. Logic receiving an `optional` input is expected to guard it with `isNull` before use.

**`default` field on Data Source Literal:**

```json
{
  "$age": {
    "source": "@patient",
    "extract": { "jsonpath": "$.age" },
    "aggregate": "first",
    "transform": "toInt",
    "default": 0
  }
}
```

**`isNull` function:**

```json
{
  "if": { "isNull": "$age" },
  "then": [{ "return": false }],
  "else": [{ "return": { ">=": ["$age", 18] } }]
}
```

---

## Error Handling

Error handling is an **engine-internal** concern, not a user-facing language feature. There is no `try`/`catch` construct, no error-typed values, and **no construct for inspecting errors** in rule logic — a rule never checks whether something failed. The engine checks for errors and performs its own internal exception handling at every step; when a runtime failure occurs, rule execution **stops**, the failure is logged and notified, and a structured error object is returned to the caller. Implementors handle it at the host level.

`isNull` is not an exception to this: it tests for a missing *value*, which is ordinary data, not for a failure.

Error object shape:

```json
{
  "error": {
    "code": "DATA_SOURCE_UNAVAILABLE",
    "message": "HTTP GET to patient endpoint returned 503",
    "source": "patient"
  }
}
```

Defined error codes (extensible by implementations, which must document additions):

| Code | Produced by |
|---|---|
| `MISSING_REQUIRED_INPUT` | Required input not provided (before execution) |
| `NULL_INPUT` | `null` passed for a non-`optional` input (before execution) |
| `NULL_VALUE` | Operation on a `null` operand |
| `DATA_SOURCE_UNAVAILABLE` | Data source fetch failed (after retries, if configured) |
| `ACTION_FAILED` | Action execution failed (after retries, if configured) |
| `CONVERSION_ERROR` | Failed type conversion (`toInt` of `"abc"`, unparsable date, …) |
| `MAX_ITERATIONS_EXCEEDED` | `while` exceeded its `max_iterations` or the engine's global cap |
| `REGEX_LIMIT_EXCEEDED` | A pattern exceeded the engine's execution guard (see [Criterion Regex Profiles](#criterion-regex-profiles)) |
| `REGEX_INVALID` | A pattern is outside its declared profile, or is not valid ECMAScript syntax (compile time) |
| `SESSION_EXPIRED` | A session did not reach its next phase within the deadline (see [Session State Machine](#session-state-machine)) |
| `EXECUTION_CANCELLED` | The running logic was asked to stop — by a deadline, a listener, or an operator — and ended at its next block |
| `DB_TIMEOUT` | A database connection or statement exceeded its deadline and was cancelled by the engine |
| `SERVER_BUSY` | A listener refused a request because every worker was busy |
| `REQUEST_TIMEOUT` | A listener request outlived the engine's per-request deadline |
| `SECRET_NOT_FOUND` | Unresolvable secret reference |
| `CALL_FAILED` | Callee rule/procedure returned an error (the callee's error is nested under `cause`) |

Resilience belongs in configuration, not control flow: use `retry`/`timeout` on access types for transient failures, extraction `default` for missing data, and validation logic (`isNull`, `matches`, `has`) to skip bad records before performing a failable operation.

---

## Variable Naming Rules

Rules for valid variable names:

- Pattern: `[a-zA-Z_][a-zA-Z0-9_]*`
- Case-sensitive: `myVar` and `MyVar` are distinct variables
- Maximum length: 64 characters
- The `$` prefix is a reference marker, not part of the name itself

Valid: `age`, `patient_id`, `isActive`, `_temp`, `x1`

Invalid: `1count` (starts with digit), `my-var` (hyphen not allowed), `my var` (space not allowed)

---

## Future Features

Recorded for later versions (see `REQUIREMENTS.md` for detail): message broker connectors and trigger libraries (Kafka, AMQP, MQTT), streaming/pagination for large sources, scheduled (cron) triggers, TCP/UDP outbound send, an `HTML` source type over the XPath extractor, custom function libraries, parallel execution, and transactional/idempotency guarantees for actions.
