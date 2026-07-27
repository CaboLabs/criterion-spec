# Regex Conformance Cases

Machine-readable cases for the [Criterion Regex Profiles](../../README.md#criterion-regex-profiles).
Prose cannot keep implementations in agreement; these files can. An implementation is conformant
when it produces the stated outcome for every case, **including the ones that must be rejected**.

Each file is a JSON array of cases:

```json
{
  "name": "dollar-is-end-of-input",
  "profile": "core",
  "pattern": "^abc$",
  "flags": "",
  "input": "abc\n",
  "expect": "no_match"
}
```

| Field | Meaning |
|---|---|
| `name` | Unique identifier of the case. |
| `profile` | `simple` or `core` — the profile the pattern is compiled under. |
| `pattern` | The ECMAScript pattern, as it would appear in a rule. |
| `flags` | Optional flag string (`i`, `m`, `s`). |
| `input` | Subject string. Absent for `expect: "reject"` cases. |
| `expect` | `match`, `no_match`, `full_match`, `no_full_match`, or `reject`. |
| `groups` | Optional array of expected capture group values for a `match` case; `null` for a group that did not participate. |
| `why` | Why the case exists — usually the engine that would get it wrong. |

`match` / `no_match` use search semantics (as `matches` does). `full_match` / `no_full_match` use
whole-input semantics (as file selection does). `reject` means compiling the pattern under that
profile must fail with `REGEX_INVALID`; the message is not specified, only the failure.

| File | Covers |
|---|---|
| `semantics.json` | The pinned semantics table: anchors, `\s`, `\d`, `\w`, `.`, `i`, empty classes, undefined escapes, code point escapes. |
| `profiles.json` | What each profile accepts and rejects: lookaround, backreferences, property escapes, flags. |
