# Criterion Rule Specification

Criterion is a Generic Rule Engine. This is the public specification of the rule format.

## Introduction

The Criterion Rule Format is expressed in JSON. A rule has two top-level sections: `input` and `logic`.

- **`input`** — the runtime contract. Declares the values the caller must supply when evaluating the rule. A missing required input is an error before execution begins.
- **`logic`** — a sequence of Blocks that defines what the rule does.

A rule may also declare internal variables inside `logic` blocks and fetch data from external sources via Data Source Blocks. These three mechanisms — input contract, internal variables, and data sources — are distinct and serve different purposes.

```json
{
  "name": "Sample Rule",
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


## Input Declarations

Input declarations define the rule's public runtime contract. They appear in the top-level `input` array and are resolved before execution begins — not during logic execution.

| Field | Required | Description |
|---|---|---|
| `var` | yes | Variable name. Available as `$name` throughout the rule. |
| `type` | yes | Data type. See [Criterion Data Types](#criterion-data-types). |
| `default` | no | Value used when the caller does not supply this input. Makes the input optional. Must match the declared `type`. |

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
      "jsonpath": [
        "$.gender"
      ]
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
      "jsonpath": [
        "$.gender"
      ]
    },
    "aggregate": "first",
    "transform": "noop"
  }
}
```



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
      "jsonpath": [
        "$.gender"
      ]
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

### Data Source Block

A Data Source Block is an **inbound, read-only** construct. It retrieves data from an external resource, caches it under a named identifier, and makes it available for extraction via Data Source Literals. The data is fetched once and reused for all literals that reference it within the same rule execution.

The external access is configured via the `access` field, which specifies the transport type (`http`, `db`, `file`, etc.) and the parameters needed to fetch the data. See [External Access Types](#external-access-types) for details.

A Data Source Block is strictly read-only. It must not modify any external state. Outbound operations (sending data, triggering hooks, writing to a database) are handled by Action Blocks, which are a separate construct that uses the same underlying access types in write mode. See [Action Blocks](#action-blocks) in the Candidate Features section.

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

### External Access Types

Access types define the transport mechanism used by both Data Source Blocks (read) and Action Blocks (write). They are not tied to either concept — the same `http` access type that performs a GET for a Data Source can perform a POST in an Action Block.

Defined access types:

| Type | Description |
|---|---|
| `http` | HTTP/HTTPS request. Method determines direction: `GET` for data sources, `POST`/`PUT`/`DELETE` for actions. |
| `db` | Database access. Query type determines direction: `SELECT` for data sources, `INSERT`/`UPDATE`/`DELETE` for actions. |
| `file` | File system access. Read for data sources, write for actions. |

#### HTTP Access Type

The `http` access type supports authentication, custom headers, query parameters, in-URL variable substitution, and request bodies.

| Field | Required | Description |
|---|---|---|
| `url` | yes | Target URL. May contain `$variable` references resolved at execution time. |
| `method` | yes | HTTP method: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`. |
| `auth` | no | Authentication configuration. See [HTTP Authentication](#http-authentication) below. |
| `headers` | no | Map of header names to values. Values may be literal strings or `$variable` references. |
| `params` | no | Map of URL query parameter names to values. Values may be literal strings or `$variable` references. Appended as `?key=value&...` to the URL. |
| `body` | no | Request body. Valid for `POST`, `PUT`, `PATCH`. May be a literal object or a `$variable` reference. |

##### In-URL Variable Substitution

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

##### HTTP Authentication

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

##### HTTP Examples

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

## Candidate Features for v1

The following features are proposed for inclusion in v1 of the specification. Each item includes a description and example. Items marked with an open decision need a choice before the spec can be finalised.

---

### Rule Metadata

Add `id`, `description`, and `version` fields to the top-level rule object to support tooling, registries, and versioning.

**Open decision:** Which fields are required vs optional? Recommendation: `name` required, others optional.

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

### Output Declaration

Add an `output` field to the top-level rule to declare the return type. Gives consumers and implementors a type contract for what the rule returns.

**Open decision:** Required or optional?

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

### Else-If / Chained Conditions

Two options for handling chained conditions without deeply nested if-else blocks.

**Open decision:** Add explicit `elseif` key (Option A), or document nested `if` inside `else` as the canonical pattern (Option B, no new syntax)?

**Option A — `elseif` key:**

```json
{
  "if": { "<": ["$score", 50] },
  "then": [{ "return": "fail" }],
  "elseif": [
    {
      "condition": { "<": ["$score", 70] },
      "then": [{ "return": "pass" }]
    }
  ],
  "else": [{ "return": "distinction" }]
}
```

**Option B — nested `if` inside `else` (no new syntax):**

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

### Action Blocks

Action Blocks are the **outbound, write** counterpart to Data Source Blocks. They use the same [External Access Types](#external-access-types) (`http`, `db`, `file`) but in write mode: sending notifications, invoking webhooks, creating or modifying remote resources, writing audit records, etc.

The key distinction from Data Source Blocks:
- **Data Source Block** — reads external data into the rule (inbound). Must not modify state.
- **Action Block** — pushes data out from the rule (outbound). Does not return extractable data, only an optional status result.

**Open decision:** Scope v1 to HTTP only, or include DB and FILE?

#### HTTP Action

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

#### DB Action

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

#### FILE Action

FILE Actions write data to the local file system or to a remote server (`ftp`, `sftp`, `s3` — the same `remote` object used by the FILE access type). Supported output formats: `json`, `csv`.

| Field | Required | Description |
|---|---|---|
| `action` | yes | `"file"`. |
| `mode` | yes | `write` (create or replace) or `append` (add to existing content). `append` is not supported for `s3` — using it is a compile-time error. |
| `path` | yes (local) | Target file path. Accepts in-path `$variable` substitution. Mutually exclusive with `remote`. |
| `remote` | yes (remote) | Remote connection object — same fields as the FILE access type, including the `s3` protocol. Mutually exclusive with `path`. |
| `format` | no | `json` or `csv`. Inferred from file extension if omitted. |
| `content` | yes | The value to write: any Argument. Objects and arrays are serialized according to `format`; strings are written as-is. |
| `csv_options` | no | Same as the FILE access type: `delimiter`, `has_header`. When writing an array of objects with `has_header: true`, the object keys become the header row. |
| `result` | no | Result binding. See [Action Result Binding](#action-result-binding). |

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

#### Action Result Binding

Every Action Block accepts an optional `result` field naming a variable (with the `$` reference prefix) that receives the action's outcome. The variable is implicitly declared as `object` at that point and is visible in the enclosing scope. Its shape depends on the action type:

| Action | Result fields |
|---|---|
| `http` | `status` (integer), `headers` (object), `body` (object or string) |
| `db` | `affected_rows` (integer), `generated_id` (when the driver reports one) |
| `file` | `path` (string), `bytes_written` (integer) |

A failed action produces a structured error and stops execution (or transfers control to `catch`, if the Try/Catch feature is adopted). The `result` variable is only assigned on success.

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

### Additional Data Source Access Types

Currently only HTTP GET is specified. Proposed additional access types:

#### FILE Access Type

The `file` access type reads data from a local file system path or a remote file server (FTP/SFTP). Supported formats: `JSON`, `CSV`, `XLSX`. The source may be a single file or all files in a directory that match a configurable glob filter.

| Field | Required | Description |
|---|---|---|
| `path` | yes (local) | Absolute path to a file or directory. Mutually exclusive with `remote`. |
| `remote` | yes (FTP/SFTP) | Remote connection object. Mutually exclusive with `path`. |
| `filter` | no | Glob pattern applied to file names when targeting a directory (e.g. `"*.csv"`). Ignored for single-file paths. |
| `format` | no | Format hint: `json`, `csv`, `xlsx`. Inferred from file extension if omitted. |
| `csv_options` | no | CSV-specific options object. Supported fields: `delimiter` (string), `has_header` (boolean). |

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

##### FILE Examples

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

#### DB Access Type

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

##### DB Examples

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

### Data Source Literal — `aggregate` and `transform` Values

The valid values for `aggregate` and `transform` are not yet enumerated.

**`aggregate`** — controls how to reduce multiple extraction results:

| Value | Meaning |
|---|---|
| `first` | Use the first match |
| `last` | Use the last match |
| `all` | Return all matches as an `array` |
| `count` | Return the number of matches as `integer` |
| `sum` | Sum all numeric matches |
| `min` | Minimum of numeric matches |
| `max` | Maximum of numeric matches |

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
    "extract": { "jsonpath": ["$.scores[*]"] },
    "aggregate": "sum",
    "transform": "noop"
  }
}
```

---

### jsonpath — Single vs Multi-Path

Currently `jsonpath` is always an array, but the multi-path semantics (try each path in order, use first non-null) are not defined.

**Open decision:** Support multi-path array (try each path as a fallback), or simplify to a single string?

**Multi-path (try each in order, use first non-null result):**

```json
{
  "$sex": {
    "source": "@patient",
    "extract": {
      "jsonpath": ["$.gender", "$.sex", "$.administrativeGender"]
    },
    "aggregate": "first",
    "transform": "noop"
  }
}
```

**Single-path (plain string, simpler):**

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

---

### Null / Missing Value Handling

Define behaviour when a variable is unassigned or an extraction returns no match.

Proposal: failed extraction returns `null`. Operations on `null` produce a runtime error unless a `default` is specified.

**`default` field on Data Source Literal:**

```json
{
  "$age": {
    "source": "@patient",
    "extract": { "jsonpath": ["$.age"] },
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

### Error Handling

**Open decision:** Rule-level error propagation only (simpler, recommended for v1), or explicit try/catch blocks?

**Option A — error propagation (no new syntax):** Rule execution stops and returns a structured error object to the caller. Implementors handle it at the host level.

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

**Option B — try/catch block:**

```json
{
  "try": [
    {
      "source": "patient",
      "type": "JSON",
      "access": { "type": "http", "url": "https://my-fhir-server/Patient/1234", "method": "GET" }
    },
    { "$sex": { "source": "@patient", "extract": { "jsonpath": ["$.gender"] }, "aggregate": "first", "transform": "noop" } }
  ],
  "catch": [
    { "return": false }
  ]
}
```

---

### Variable Naming Rules

Proposed rules for valid variable names:

- Pattern: `[a-zA-Z_][a-zA-Z0-9_]*`
- Case-sensitive: `myVar` and `MyVar` are distinct variables
- Maximum length: 64 characters
- The `$` prefix is a reference marker, not part of the name itself

Valid: `age`, `patient_id`, `isActive`, `_temp`, `x1`

Invalid: `1count` (starts with digit), `my-var` (hyphen not allowed), `my var` (space not allowed)

---

### Type Coercion Rules

**Open decision:** Strict typing (no implicit coercion) or permissive (automatic widening)?

Recommendation for v1: strict typing. No implicit coercion. Assigning a `decimal` to an `integer` variable is a runtime error. Use explicit `transform` in Data Source Literals or string conversion functions for type changes.

```json
{ "var": "age", "type": "integer", "=": 3.14 }
```

The above must produce a runtime error, not silently truncate to `3`.

---

### Procedures and Rule Composition

Criterion uses a **unified model**: a rule *is* a procedure. Any rule with an `id` (or `name`, for local procedures), an `input` contract, an `output` declaration, and `logic` can be invoked from another rule. There is no separate procedure formalism.

#### The `call` Expression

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

#### Local Procedures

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

An error returned by a callee propagates to the caller and stops execution, exactly as a failed data source does (subject to the Error Handling decision).

---

### Triggers — Live Message Intake

A rule may declare a top-level `trigger` section. The **engine** owns the listener lifecycle: it opens the socket or HTTP endpoint, accepts messages, and invokes the rule once per received message. Rule logic remains pure request/response — there are no listening constructs inside `logic`.

The received message is bound to a declared input named by `bind`. All *other* inputs of a triggered rule must declare a `default`, since there is no caller to supply them — a triggered rule with an unbound, non-default input is a compile-time error. A document may declare at most one `trigger`. A triggered rule can still be invoked normally (directly or via `call`); the trigger is additive.

| Field | Required | Description |
|---|---|---|
| `type` | yes | `http_listener`, `tcp_listener`, or `udp_listener`. |
| `port` | yes | Port to listen on. |
| `format` | no | How to parse the message before binding: `json` (default) or `text`. `json` binds an `object`; `text` binds a `string`. |
| `bind` | yes | Name of the declared input that receives each message. |
| `meta` | no | Name of a declared `object` input that receives transport metadata (remote address; headers and query params for HTTP). |

**`http_listener`** additionally accepts `path` (URL path to serve, default `/`) and `method` (default `POST`). The rule's return value is serialized as the HTTP response body with status 200; a structured error yields status 500 (400 for message parse failures).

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

---

### Object and Array Construction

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
| `matches` | `[string, pattern]` | `boolean` — `true` if the pattern matches anywhere in the string; use `^`/`$` anchors for full-string matching |
| `regexExtract` | `[string, pattern]` or `[string, pattern, group]` | `string` — first match; with a `group` index, that capture group. No match yields `null` (see Null Handling) |
| `regexReplace` | `[string, pattern, replacement]` | `string` — all occurrences replaced; `$1`…`$n` in the replacement refer to capture groups |

```json
{ "if": { "matches": ["$email", "^[^@]+@[^@]+$"] }, "then": [ ... ] },
{ "var": "area_code", "type": "string", "=": { "regexExtract": ["$phone", "\\((\\d{3})\\)", 1] } },
{ "var": "clean",     "type": "string", "=": { "regexReplace": ["$text", "\\s+", " "] } }
```

**Regex flavor (decided):** patterns use **ECMAScript regular expression syntax** (as defined by the ECMA-262 specification): character classes, quantifiers, capture groups, alternation, anchors, lookarounds. Implementations on platforms without a native ECMAScript-compatible engine must emulate this syntax or document deviations explicitly.

---

### Type Conversion Functions

The Data Source Literal `transform` values are also available as ordinary functions, usable in any expression: `toString`, `toInt`, `toDecimal`, `toBoolean`, `toDate`, `toDatetime`. Each takes one Argument and returns the converted value. A conversion that cannot be performed (e.g. `toInt` of `"abc"`) is a runtime error — no silent fallback (see Type Coercion Rules).

```json
{ "var": "port_num", "type": "integer", "=": { "toInt": "$port_string" } }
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

### XML Sources and XPath Extraction

Data Sources of `type: "XML"` are queried with `xpath` instead of `jsonpath`. The `extract` object accepts an `xpath` array with the same multi-path fallback semantics: each expression is tried in order and the first non-empty result is used. `aggregate` and `transform` apply unchanged.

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
      "xpath": ["//patient/administrativeGenderCode/@code", "//patient/gender/text()"]
    },
    "aggregate": "first",
    "transform": "toLower"
  }
}
```

Using `jsonpath` against an XML source (or `xpath` against a JSON source) is a compile-time error. The reference implementation also parses HTML documents into a DOM queryable with `xpath`; an `HTML` source type is a candidate follow-up.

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
| `timeout` | Seconds to wait for the operation before failing. Integer. Engine default applies when omitted. |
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

### Custom / Extensible Access Types

> **Status: Discussion only.** Not a hard requirement for v1. The intent is to explore whether the access type system should be open to user-defined extensions and what the implementation contract would look like.

Criterion's built-in access types (`http`, `db`, `file`) cover common integration patterns. Real-world deployments often need domain-specific transports: FHIR-specific clients with built-in capability negotiation and SMART on FHIR auth, proprietary EHR connectors, or other specialized protocols. Rather than extending the core spec for every integration, the access type system could be made extensible: users define a custom type name in the rule, then provide a corresponding implementation in code.

Note that some custom types are thin wrappers over a built-in type — for example, a `fhir` access type is essentially HTTP with FHIR-specific defaults and SMART on FHIR authentication baked in. Extensibility is still useful in these cases because it encapsulates the specialization and keeps rules concise.

#### Concept

A custom access type is identified by a user-defined name. The rule engine resolves that name to a registered implementation at startup. The `access` object is passed as-is to the implementation — the engine does not interpret its fields beyond variable resolution.

```json
{
  "source": "patient",
  "type": "JSON",
  "access": {
    "type": "fhir",
    "server": "$fhirBaseUrl",
    "resource": "Patient",
    "id": "$patient_id",
    "auth": {
      "type": "smart",
      "client_id": "$clientId",
      "client_secret": "$clientSecret",
      "token_url": "$tokenUrl"
    }
  }
}
```

#### Implementation Contract

An implementor extends a base class or implements an interface provided by the engine SDK. The contract covers two operations, one per direction:

| Method | Direction | Used by |
|---|---|---|
| `fetch(accessConfig, resolvedVars)` | inbound | Data Source Block |
| `send(accessConfig, resolvedVars, payload)` | outbound | Action Block |

The engine handles variable resolution (substituting `$variable` references in `accessConfig` before calling the implementation), result caching, and error propagation. The implementation handles only the transport and returns a raw value or throws a typed error.

#### Discovery and Registration

Two registration strategies are common:

1. **Explicit registration** — the engine configuration maps custom type names to implementation classes. Simple and predictable.
2. **Service discovery** — the engine scans a plugin directory or classpath for implementations that declare their type name via metadata (e.g. Java SPI, Python package entry points). Enables drop-in deployment without modifying engine configuration.

#### Type Naming

**Open question:** Should custom type names live in a reserved namespace to avoid collisions with future built-in types, or use plain strings registered at startup?

- **Option A — plain name** (`"type": "fhir"`): simpler to write, but a future built-in named `fhir` would conflict.
- **Option B — namespaced** (`"type": "ext:fhir"`): unambiguous, slightly more verbose.

#### Compile-Time Validation

If the engine has access to a schema for the custom type's `access` object at compile time (e.g. a JSON Schema), it can validate the rule at compile time, matching the behaviour of built-in types. Without a schema, validation is deferred to execution time and errors surface as runtime failures.
