# Spec Clause Coverage Matrix

Maps every clause of the specification (`../README.md`) to at least one example that exercises it. Paths are relative to `examples/`. Clauses that are engine behaviours (errors) or negative cases have no example by design and are listed in the last section.

## Top-Level Rule Fields

| Clause | Example |
|---|---|
| `name` | all examples |
| `id` (required) | all examples |
| `version` (required) | all examples |
| `description` | all examples |
| `input` — required (no default) | basic/12_required_inputs.json |
| `input` — optional with `default` | basic/13_optional_inputs_with_defaults.json |
| `output` declaration | basic/01_arithmetic.json (and most) |
| `logic` | all examples |

## Basic Operations

| Clause | Example |
|---|---|
| Variable declaration (bare, no value) | basic/17_declare_then_assign.json |
| Assignment — Literal | basic/17_declare_then_assign.json |
| Assignment — Value Reference | basic/17_declare_then_assign.json |
| Assignment — Return Literal | basic/17_declare_then_assign.json, control_flow/07_while.json |
| Assignment — Data Source Literal | data_sources/21_aggregates_and_transforms.json |
| Dec-Assign — Literal | control_flow/06_foreach.json, control_flow/07_while.json |
| Dec-Assign — Value Reference | basic/17_declare_then_assign.json |
| Dec-Assign — Return Literal | basic/09_sum.json, basic/10_sum_with_input.json |
| Dec-Assign — Data Source Literal | data_sources/08_http_get_bearer.json |

## Logic Blocks

| Clause | Example |
|---|---|
| Return — Literal | basic/05_return_literal_true.json, basic/06_return_literal_false.json |
| Return — Value Reference | data_sources/15_file_sftp.json, basic/17_declare_then_assign.json |
| Return — Return Literal | basic/07_less_than.json |
| Return — Data Source Literal | data_sources/22_return_datasource_literal.json |
| Block List | all examples (`logic`, `then`, `else`, `do`) |
| If-Else — with `else` | control_flow/05_if_else.json |
| If — without `else` | basic/14_inputs_vs_internal_vars.json |
| forEach (`as` binding, `do`) | control_flow/06_foreach.json |
| while | control_flow/07_while.json |
| Data Source Block | data_sources/* (all) |

## HTTP Access Type

| Clause | Example |
|---|---|
| `GET` | data_sources/08_http_get_bearer.json |
| `POST` with `body` | data_sources/10_http_post_body.json |
| In-URL variable substitution | data_sources/08_http_get_bearer.json, data_sources/22_return_datasource_literal.json |
| `headers` | data_sources/08_http_get_bearer.json, data_sources/16_http_path_params_headers.json |
| `params` (query parameters) | data_sources/09_http_get_params_api_key.json |
| Auth — `basic` | data_sources/17_http_basic_auth.json |
| Auth — `bearer` | data_sources/08_http_get_bearer.json |
| Auth — `api_key` in `query` | data_sources/09_http_get_params_api_key.json |
| Auth — `api_key` in `header` | data_sources/18_http_api_key_header.json |

## DB Access Type

| Clause | Example |
|---|---|
| Named connection | data_sources/11_db_named_connection.json |
| Inline connection with `credentials` | data_sources/12_db_inline_credentials.json |
| `query` with positional `params` | data_sources/11_db_named_connection.json |
| Inline connection `options` | data_sources/12_db_inline_credentials.json |

## FILE Access Type

| Clause | Example |
|---|---|
| Local single JSON file | data_sources/13_file_local_json.json |
| Local directory + `filter` + `csv_options` | data_sources/14_file_local_csv_folder.json |
| `xlsx` format | data_sources/19_file_xlsx.json |
| Remote `sftp` | data_sources/15_file_sftp.json |
| Remote `ftp` (default port) | data_sources/20_file_ftp_folder.json |
| Remote `credentials` | data_sources/15_file_sftp.json, data_sources/20_file_ftp_folder.json |
| Remote in-path variable substitution | data_sources/20_file_ftp_folder.json |
| Remote directory `filter` | data_sources/15_file_sftp.json, data_sources/20_file_ftp_folder.json |

## Functions

| Clause | Example |
|---|---|
| `&&`, `\|\|`, `!`, `xor` | basic/03_logic.json |
| `<`, `>`, `==`, `!=`, `<=`, `>=` | basic/04_comparison.json |
| `+`, `-`, `*`, `/`, `%`, `++`, `--` | basic/01_arithmetic.json |
| `concat`, `length`, `trim`, `toUpper`, `toLower`, `contains`, `startsWith`, `endsWith`, `substring`, `replace` | basic/02_strings.json |

## Data Types

| Clause | Example |
|---|---|
| `boolean` | basic/03_logic.json |
| `integer` | basic/01_arithmetic.json |
| `decimal` | basic/01_arithmetic.json, basic/04_comparison.json |
| `string` | basic/02_strings.json |
| `date` | basic/11_years_ago.json, real_world/16_clinical_trial_eligibility.json |
| `datetime` | basic/16_datetime_comparison.json |
| `array` with `items` | control_flow/06_foreach.json, data_sources/21_aggregates_and_transforms.json |
| `object` | data_sources/11_db_named_connection.json |

## Data Source Literal

| Clause | Example |
|---|---|
| `jsonpath` — single path string (arrays are a compile error) | data_sources/08_http_get_bearer.json (and most) |
| `aggregate: first` | data_sources/08_http_get_bearer.json |
| `aggregate: last` | data_sources/21_aggregates_and_transforms.json |
| `aggregate: all` | data_sources/21_aggregates_and_transforms.json |
| `aggregate: count` | data_sources/15_file_sftp.json |
| `aggregate: sum` | data_sources/20_file_ftp_folder.json |
| `aggregate: min` | data_sources/21_aggregates_and_transforms.json |
| `aggregate: max` | data_sources/21_aggregates_and_transforms.json |
| `transform: noop` | data_sources/13_file_local_json.json |
| `transform: toString` | data_sources/21_aggregates_and_transforms.json |
| `transform: toInt` | data_sources/08_http_get_bearer.json |
| `transform: toDecimal` | data_sources/10_http_post_body.json, data_sources/20_file_ftp_folder.json |
| `transform: toBoolean` | data_sources/18_http_api_key_header.json |
| `transform: trim` | data_sources/21_aggregates_and_transforms.json |
| `transform: toLower` | data_sources/21_aggregates_and_transforms.json |
| `transform: toUpper` | data_sources/21_aggregates_and_transforms.json |

## Promoted v1 Features (former candidates)

| Clause | Example |
|---|---|
| HTTP Action — `POST` with `result` | features/01_action_http_post.json |
| HTTP Action — `PUT`, `PATCH`, `DELETE` | features/02_action_http_put_delete.json |
| HTTP Action — `auth`, `timeout`, `retry` | real_world/19_integration_trigger_call_action.json |
| DB Action — `insert` | features/03_action_db_insert.json, real_world/17_etl_sftp_csv_to_db.json |
| FILE Action — `write` with `result` | features/16_file_action_write.json |
| FILE Action — `append`, `csv` format, `csv_options` header | features/16_file_action_write.json |
| Action Result Binding (`result` fields) | features/16_file_action_write.json (`bytes_written`) |
| `isNull` | features/04_isnull_extraction_default.json, features/12_regex_functions.json |
| Extraction `default` | features/04_isnull_extraction_default.json |
| `optional` (nullable) input flag | features/04_isnull_extraction_default.json |
| `null` literal assignment | features/23_null_assignment_optional_default.json |
| `optional` combined with `default` | features/23_null_assignment_optional_default.json |
| Widening: `integer`→`decimal` (assignment, arguments, comparison) | features/22_permissive_widening.json |
| Widening: scalars→`string` in `concat` | features/22_permissive_widening.json |
| Switch-Case (`==`, `in` cases, `default`) | features/19_switch_case.json |
| `aggregate: avg` | data_sources/21_aggregates_and_transforms.json |
| Custom aggregate via `call` | features/20_custom_aggregate_call.json |
| Access Type Library (`access_type` definition + use) | features/21_access_type_library.json |
| Variable scope (block-local declarations) | features/03_action_db_insert.json (`then`/`else` assignments), control_flow/05_if_else.json |
| `procedures` array (local helpers) | features/05_procedures_call.json |
| `call` — expression (dec-assign, Return Block) | features/05_procedures_call.json |
| `call` — registry target by `id` | real_world/19_integration_trigger_call_action.json |
| `call` — standalone block | real_world/19_integration_trigger_call_action.json |
| `trigger` — `http_listener` (path, method, `meta`, `deployment`) | features/06_trigger_http_listener.json |
| `trigger` — `tcp_listener` (`framing: line`) | features/07_trigger_tcp_listener.json |
| `trigger` — `udp_listener` | features/08_trigger_udp_listener.json |
| `trigger` — `scheduled` with `cron`, `individual` processing, `sort`, `max_files`, `on_error`, `concurrency` | features/24_scheduled_file_reader.json |
| `trigger` — `scheduled` with `interval`, `batch` processing, `deployment: manual` | features/25_scheduled_batch_and_timer.json |
| `trigger` — `stop_after_failures` (Failure Policy) | features/24_scheduled_file_reader.json, features/26_scheduled_filters.json |
| FILE access `min_age` (age guard) | features/24_scheduled_file_reader.json, features/25_scheduled_batch_and_timer.json |
| FILE access selection — glob list `filter` + `exclude` list | features/24_scheduled_file_reader.json |
| FILE access selection — `recursive` + `filter_regex` + `exclude_regex` | features/26_scheduled_filters.json |
| FILE access selection — `case_sensitive` | features/26_scheduled_filters.json |
| Regex profile — **simple** (file selection) | features/26_scheduled_filters.json, conformance/regex/profiles.json |
| Regex profile — **core** (`matches`, `regexExtract`, `regexReplace`) | features/12_regex_functions.json, conformance/regex/profiles.json |
| Regex `flags` (`i`, `m`, `s`) | conformance/regex/semantics.json |
| Regex pinned semantics (anchors, `\s`, `\d`, `.`, empty classes, escapes) | conformance/regex/semantics.json |
| Scheduled `meta` — `relative_path` of a recursive scan | features/26_scheduled_filters.json |
| FILE Action — `move` (disposal after read, expression `path`) | features/24_scheduled_file_reader.json |
| FILE Action — `delete` (disposal after read) | features/25_scheduled_batch_and_timer.json |
| `object` constructor | features/09_object_array_construction.json |
| `array` constructor | features/09_object_array_construction.json |
| `size`, `get`, `set`, `merge`, `keys`, `has`, `in`, `indexOf`, `append`, `slice`, `sort`, `distinct`, `join`, `split`, array `concat` | features/10_collection_functions.json |
| `now`, `today`, `parseDate`, `parseDatetime`, `formatDate`, `dateAdd`, `dateDiff`, `yearsAgo` | features/11_date_functions.json |
| `matches`, `regexExtract` (group), `regexReplace` | features/12_regex_functions.json |
| Conversion functions (`toInt`, `toDecimal`, `toString`, `toBoolean`, `toDate`, `toDatetime`) | features/13_conversion_functions.json |
| `transform: toDate` | real_world/18_mapping_fhir_to_flat.json |
| `break`, `continue` | features/14_loop_control.json |
| `while` `max_iterations` | features/14_loop_control.json |
| S3 `remote` protocol (bucket, region, prefix, filter) | features/15_s3_source.json |
| XML source + `xpath` extraction (single path) | features/17_xml_xpath.json |
| Secret references (`{ "secret": ... }`) | features/18_secrets_timeout_retry.json, features/15_s3_source.json |
| `timeout` / `retry` on access | features/18_secrets_timeout_retry.json |

## End-to-End Use Case Examples

| Use case | Example |
|---|---|
| ETL (SFTP CSV → transform → DB load) | real_world/17_etl_sftp_csv_to_db.json |
| Mapping (FHIR JSON → flat record) | real_world/18_mapping_fhir_to_flat.json |
| Integration (trigger → call → HTTP action) | real_world/19_integration_trigger_call_action.json |

## Clauses Without Examples (by design)

| Clause | Reason |
|---|---|
| `MISSING_REQUIRED_INPUT` error object | engine runtime behaviour, not rule syntax |
| Compile-time type mismatch errors | negative cases; a rule exhibiting them is invalid by definition |
| Else-If | decided: no elseif — nested if canonical (control_flow/05, cds/*); switch for value dispatch |
| Error handling | decided: engine-internal, no user-facing construct — nothing to exemplify |
| Type coercion — lossy/negative cases | invalid rules by definition; positive widening cases covered by features/22_permissive_widening.json |
| Variable naming rules | constraint on identifiers, exercised implicitly by every example |
| `yearsAgo` (basic/11) | custom function, not yet in spec — flagged in the example's description |
