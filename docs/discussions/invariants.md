# Invariants in Criterion — Design Discussion

Status: **discussion in progress**. Nothing here is spec text yet; `README.md` is unchanged.

Started 2026-12-12.

## Motivation

The driving requirement is a **FHIR profile editor**. The editor will hold a declarative specification of the FHIR R4 model structure, plus constraints that can be applied to each element. Criterion will cover the **declarative invariants** part: boolean conditions that a data instance must satisfy.

The structural side is [Object-Oriented JSON Schema (OOJS)](../../../json-object-schema/spec/oojs-spec.md). OOJS lists cross-property invariants as out of scope (`oojs-spec.md` §1.3). That exclusion was written with Criterion in mind as the place to cover them. The FHIR requirement is broader than cross-property invariants, but includes them.

The intended pipeline is:

1. An application validates and parses a JSON instance with an OOJS schema.
2. For each invariant to test, the application binds the parsed object (the **context**) to a Criterion invariant through the engine's programming API.
3. The engine evaluates the invariant against that context and returns the result.

## Decisions so far

| # | Topic | Decision |
|---|---|---|
| D1 | What an invariant is | A rule-like unit whose result is the evaluation of a boolean condition. `true` means the invariant holds; `false` is a **violation**. |
| D2 | Quantifiers and filters | The language needs expression-level quantifiers and filters. They are core-language additions, useful to rules too, not invariant-only. Proposal under discussion below. |
| D3 | Type system scope | For this use case Criterion only carries the **logic** of the invariant. Structural typing of the data is done by OOJS before Criterion sees it. A native Criterion type system for structs is valuable and will get a note in the spec later, but it is not needed now. |
| D4 | Outcomes | Two outcomes from a proper evaluation: `true` (holds) and `false` (violated). "Could not be evaluated" is not a third result. It is an **error**, using the existing error mechanism. |
| D5 | One invariant per evaluation | An evaluation tests **one** invariant against **one** context. Running many invariants, over many objects, and collecting the results is the calling application's job. So is reporting which invariant failed and on which object. |
| D6 | Context ownership | Criterion does not discover or walk the model at runtime. The host application supplies the context. The engine's programming API must provide a way to bind structured data as the invariant's context. Later, struct types (D3) could let an invariant declare the shape of its context with strong typing, and the application would map its objects onto it. |
| D7 | Result convention | A violation is reported by **returning `false`**, not by raising an error. Errors stay reserved for malfunctions (see F2). The caller decides whether a violation is fatal. |
| D8 | FHIR mapping scope | Only the **expression** part of a FHIR constraint maps to Criterion. The rest of the constraint (`key`, `severity`, `human`, …) stays with the editor and is not part of the invariant document, at least initially. No 1-to-1 mapping of the whole FHIR invariant is required. |

## Reusable existing constructs

| Invariant need | Existing construct | Notes |
|---|---|---|
| Predicate with a contract | Rule with `input` + `output: { "type": "boolean" }` | A boolean rule is already a predicate. |
| Binding the context | A declared input, supplied in phase 2 (Initialize) of [On-Demand Execution](../../README.md#on-demand-execution) | See O2: plain input vs. a dedicated context declaration. |
| The condition | Return Literal expressions: logic, comparison, arithmetic, string, date, regex functions | |
| Shape / presence checks | `isNull`, `has`, `size`, `in`, `distinct`, `matches` | e.g. uniqueness: `size(distinct(x)) == size(x)`. |
| Reusable sub-conditions, derived values | `procedures` + `call` | |
| Navigating the context | `get` on `object` | Type-checked only at runtime, because `object` is schema-less. That is acceptable under D3, since OOJS has already validated the instance. Verbose: see F6. |
| Quantification | `forEach` + `if`/`return`/`break` | Works but imperative and verbose. Superseded by D2. |

## Findings

- **F1: `&&` / `||` evaluation order is unspecified.** The spec does not say whether logical operators short-circuit. Under D4, an operation on `null` is an error (`NULL_VALUE`), so the natural guard `{ "&&": [ { "!": { "isNull": "$x" } }, { ">": ["$x", 0] } ] }` only works if `&&` short-circuits. Invariants over optional properties depend on this. Rules do too, so it needs fixing regardless.
- **F2: Violation vs. error are different kinds of event.** In Criterion an error stops execution, is logged, is **notified**, and counts toward the failure policy (for triggered rules). A violation is a normal finding about the data, not a malfunction. This is the reason for D7.
- **F3: OOJS and Criterion types differ at the boundary.** OOJS `number` is IEEE 754 double *or* arbitrary precision, while Criterion `decimal` is exact. OOJS has a `null` type and type references (named object types); Criterion maps these to `null` and `object`. A binding rule (OOJS value → Criterion value) is needed for the API in D6, whether or not struct types arrive later.
- **F4: The session lifecycle is heavy for bulk validation.** On-demand execution is four calls per evaluation (create, initialize, execute, get outcome), each one logged. Evaluating N invariants over M objects is N×M sessions. The API in D6 may want a lighter evaluate-in-one-call path for pure invariants, or batch evaluation.
- **F5: FHIR invariants are FHIRPath.** In R4, each `ElementDefinition.constraint` carries `key`, `severity` (error | warning), `human` (the message) and `expression` (FHIRPath). FHIRPath is collection-oriented: every value is a collection, navigation flattens (`name.given`), and absent data is the empty collection. If the editor must import the base R4 constraints, or publish StructureDefinitions that other FHIR tools validate, Criterion invariants must translate to and/or from FHIRPath (see O7). The quantifier design should therefore map cleanly onto FHIRPath's `all`, `exists`, `where`, `select`, `count` and `implies`.
- **F6: Navigation is verbose.** Extraction (`jsonpath`) works only on Data Sources (`@name`), not on variables, and there is no dotted path syntax. Reaching `contact.name.given` from a context object takes nested `get` calls plus iteration. FHIR invariants are navigation-heavy, so this will dominate how invariants read (see O8).
- **F7: `||` and `&&` are binary.** FHIR invariants often chain four or five alternatives (`a.exists() or b.exists() or …`). Allowing n-ary `&&` / `||` would avoid deep nesting.
- **F8: Absent arrays.** FHIR JSON omits empty repeating elements rather than writing `[]`, so `get` on a missing array returns `null`, and quantifying over `null` is a `NULL_VALUE` error. Because OOJS knows each property's cardinality, the binding layer (F3) can normalize absent array properties to `[]`. Absent single-valued properties stay `null`.

## Quantifier and filter proposal (D2, under discussion)

### Syntax

Use a multi-key expression object, the same way `forEach` binds `as` and a Data Source Literal combines `source` / `extract` / `aggregate`. The operator key holds the collection, `as` names the element variable, and a body key holds the per-element expression:

```json
{
  "all": { "get": ["$self", "telecom"] },
  "as": "t",
  "satisfies": { "implies": [ { "has": ["$t", "value"] }, { "has": ["$t", "system"] } ] }
}
```

This is "every telecom that has a value also has a system", the Criterion equivalent of FHIRPath `telecom.all(value.exists() implies system.exists())`.

Body key per operator: `satisfies` for quantifiers, `where` for filters, `select` for projection. A single shared key would read ambiguously: `{ "all": …, "where": … }` reads like a filter.

### Operators

| Operator | Body key | Returns | Empty collection | Evaluation | FHIRPath |
|---|---|---|---|---|---|
| `all` | `satisfies` | `boolean` | `true` | stops at first `false` | `all(criteria)` |
| `any` | `satisfies` | `boolean` | `false` | stops at first `true` | `exists(criteria)` |
| `count` | `where` | `integer` | `0` | every element | `where(criteria).count()` |
| `filter` | `where` | `array` of the item type | `[]` | every element | `where(criteria)` |
| `map` | `select` | `array` of the body's type | `[]` | every element | `select(projection)` (but see flattening) |
| `implies` | — (binary, `[a, b]`) | `boolean` | — | `b` not evaluated when `a` is `false` | `implies` |

No new operator is needed for "unique by key": `size(distinct(map(…)))` compared with `size(…)` covers FHIRPath `isDistinct()`.

### Semantics

- **Typing.** The collection must be an `array`. The `as` variable takes the array's `items` type, as in `forEach`. `satisfies` and `where` bodies must be `boolean`. When the collection comes from an untyped `object` (`get`), these checks happen at runtime, as with any `get` result.
- **Scope.** The `as` variable is visible only inside the body. Outer variables (the context, other inputs, enclosing `as` variables) are visible, which nested quantifiers need. *Proposed:* reusing a name already in scope is a compile-time error, so bodies never silently shadow.
- **Order and errors.** Elements are visited in array order. `all` and `any` stop at the first decisive element, so an error in a later element is raised only if that element is reached. The same short-circuit rule applies to `&&`, `||` and `implies` (closes F1).
- **Null.** A `null` collection is a `NULL_VALUE` error, consistent with the rest of the language. F8's normalization keeps that from firing on absent FHIR arrays.
- **Termination and purity.** Bounded by the collection size, and side-effect free: no `max_iterations` needed.

### Open points in the proposal

- **Flattening.** FHIRPath `select` and path navigation flatten nested collections. Criterion arrays are homogeneous, so `map` over a list of names selecting `given` yields an array of arrays. Options: a separate `flatMap` operator, a `flatten` collection function, or navigation sugar that flattens (O8).
- **Naming.** Generic names (`all`, `any`, `filter`, `map`, `count`) or FHIRPath names (`all`, `exists`, `where`, `select`)? The proposal uses generic names because Criterion is general-purpose, with FHIRPath as a documented mapping. Note that `all` is already an `aggregate` value; the two never appear in the same position, so there is no ambiguity.
- **`none`.** Leave it out (`!any`) unless FHIR translation shows it is common.

## Open questions

- **O2: How the context is declared.** Is it a plain input (e.g. `{ "var": "self", "type": "object" }`), or a dedicated construct (e.g. a top-level `context`) that the API binds? FHIR constraints can also refer to the enclosing resource (`%resource`, `%rootResource`), which favours plain inputs: a second input binds the resource.
- **O3: What makes an invariant a distinct top-level type**, rather than a boolean rule by convention? Candidates: a `kind` discriminator; enforced purity (no actions, no trigger, no external data sources, perhaps no `while`); `output` implied to be `boolean`; an expression-only `assert` instead of a `logic` Block List. (FHIR's constraint metadata — `key`, `severity`, `human` — is out of scope per D8.)
- **O4: May invariants read external data** (data sources), or only the context? FHIR's `resolve()` (following references) is a case to consider.
- **O5: The quantifier and filter set.** See the proposal above.
- **O6: How the OOJS side references invariants.** OOJS ignores unknown members only at document level (`oojs-spec.md` §4.1). Attaching invariants to a type definition would need an OOJS extension point.
- **O7: FHIRPath interoperability.** Narrowed by D8 to expressions only. Still open: which direction expressions travel (FHIRPath → Criterion, Criterion → FHIRPath, or both), and how much of FHIRPath's expression language Criterion must cover. Proposed default: Criterion covers what profile invariants need, and arbitrary FHIRPath round-tripping is not a requirement. Also to verify: how FHIR validators treat a constraint that evaluates to an empty collection, since Criterion has no empty result (D4).
- **O8: Navigation sugar.** Should there be a concise path form, such as dotted references (`$self.contact.name`) or `jsonpath` extraction over variables, and should it flatten like FHIRPath?

## Session log

### 2026-12-12

- Listed the spec's top-level sections. Gaps noted along the way: no rule for unknown top-level keys, `logic` never stated as required, no format for library or package documents, and README examples missing the required `id`/`version`.
- Agreed that an invariant is a boolean rule-like unit, and made decisions D1–D8.
- Drafted the quantifier and filter proposal: `all`, `any`, `count`, `filter`, `map`, `implies`, with short-circuit evaluation.
- Context: the requirement comes from a FHIR profile editor. Only the FHIRPath expression maps to Criterion (D8).

**Next session, start here:**

1. Confirm the operator names: generic (`all`, `any`, `count`, `filter`, `map`) with a documented FHIRPath mapping, which is the recommendation, or FHIRPath's names.
2. Design navigation sugar (O8) together with flattening: dotted references vs. `jsonpath` over variables, and whether paths flatten. This decides whether `map` needs a `flatMap`/`flatten` companion.
3. Then O2 (how the context is declared) and O3 (what makes an invariant a distinct top-level type).
