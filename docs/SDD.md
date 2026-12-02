# TRACE Software Design Document

Dec 2, 2026 · @IQBAL's Shaheen

## 1. Purpose, scope and changes from the SRS

This SDD turns the TRACE SRS into a buildable design for a reduced scope: two independent parsing streams, one shared analysis library, and a benchmark-driven evaluation. The research question is unchanged: does parser-aware adaptive processing improve extraction reliability and downstream reconstruction when schemas vary?

| Area | SRS | This design | Reason |
| --- | --- | --- | --- |
| Parsers | Linux auth/syslog, JSON, NDJSON, CSV, Zeek, Suricata, journald, EVTX, firewall | Linux auth, JSON, NDJSON, CSV; Zeek as a stretch | Schema variation is fully testable with these four |
| Suricata, EVTX | Second release | Dropped; documented as future plugins | High cost, little added research value |
| Storage | PostgreSQL, 22 tables | SQLite, one file per stream plus one evaluation file | Physical stream separation, no server to run |
| Interface | React web app | CLI plus generated HTML and Markdown reports | Removes the largest build cost |
| API | 23 FastAPI endpoints | None in v1; thin FastAPI wrapper optional later | Not needed to answer the research question |
| ML, LLM, graphs | Core features | Extension hooks only, not built in v1 | They do not test parsing |
| Detection rules | 7 | 3 (DET-01, DET-02, DET-03) | Enough to measure downstream impact |
| Downstream code | Duplicated in each stream | One shared library, run on each stream's own events | Parsing stays the only variable |
| Analyst approval | Web UI | Status flags plus a configurable review policy | Measurable without a UI |

**What does not change**

- Stream 1 and Stream 2 never share events, findings, correlations, reconstructions or reports.
- Original files are kept unchanged and hashed; every event traces back to a file and record.
- The TSVD benchmark has a held-out test set and ground truth kept apart from processing.
- Stream 2 is not assumed to be better; wrong mappings and extra cost are measured.

## 2. Architecture overview

TRACE has four parts: the inputs, two independent streams, a stateless shared analysis library, and an evaluation component.

&#91;embedded content: architecture · 2 streams, 1 shared library, 1 evaluation\]

Each stream reads the original files on its own and writes only to its own database. The shared library is called with one stream's events at a time and keeps no state. Evaluation is the only component that opens both databases, and it opens them read-only.

## 3. Stream separation rules and how they are enforced

Separation is enforced by file layout, package boundaries and automated tests, not by a `stream_id` column alone.

| # | Rule | How it is enforced |
| --- | --- | --- |
| R1 | Each stream writes only to its own database file | `runs/<run_id>/stream1.db` and `stream2.db`; a stream runner is given only its own path |
| R2 | Evaluation never modifies stream outputs | Evaluation opens both databases read-only (`mode=ro`); a test compares file hashes before and after |
| R3 | Stream packages never import each other | `trace/stream1` and `trace/stream2` may import only `trace/shared`; checked by an import-boundary test |
| R4 | Shared code is stateless | `trace/shared` holds pure functions and data classes; no module-level caches or globals |
| R5 | Both streams read the same untouched originals | Inputs are SHA-256 hashed before and after each run; any change fails the run |
| R6 | Ground truth is invisible to processing | Only `trace/evaluation` and `tools/dataset_generator` may read `datasets/**/ground_truth`; a test scans the stream packages for that path |
| R7 | A failure in one stream does not stop the other | Each stream runs as its own CLI process and records its own job status |
| R8 | The same input run twice yields separate records | Every run has a `run_id`; event IDs are `S1-<run>-<n>` and `S2-<run>-<n>` |

The shared library may implement detection, correlation and reconstruction once, because those functions receive one stream's events as an argument and return results that the calling stream stores itself. Nothing computed for Stream 1 is ever read by Stream 2.

**Independence tests (from SRS 19.4)**

- Delete `stream1.db`; Stream 2 still runs and produces identical output.
- Run Stream 1 twice; the hash of `stream2.db` does not change.
- Run evaluation; both stream databases remain byte-identical.
- Add a mapping approval in Stream 2; Stream 1 output is unchanged.
- Static check: no import path from `stream1` to `stream2` or the reverse.

## 4. Component design

The system is a Python package named `trace_lab` with a command-line tool named `trace`. The package is not called `trace` because that would shadow a standard-library module; wherever this document writes `trace/`, read `trace_lab/`. Four areas hold the code: shared, stream one, stream two and evaluation. The dataset generator is a separate tool.

**Shared (`trace/shared`) — stateless and neutral**

| Module | Responsibility |
| --- | --- |
| `models.py` | Data classes: `RawRecord`, `CanonicalEvent`, `ParseFailure`, `Finding`, `Correlation`, `Incident`, `Provenance` |
| `canonical.py` | Canonical schema definition and a validator that checks a finished event against it |
| `inputs.py` | Input manifest, SHA-256 hashing, before/after integrity check |
| `analysis/detect.py` | Rules DET-01 to DET-03 as pure functions over a list of events |
| `analysis/correlate.py` | Correlation by username, source IP and time window |
| `analysis/reconstruct.py` | Builds ordered incident sequences from findings and correlations |
| `report.py` | Renders one stream's results to Markdown or HTML |

Timestamp parsing, field mapping and format detection are **not** shared. They are exactly what the experiment compares, so each stream owns its own.

**Stream 1 (`trace/stream1`) — conventional baseline**

| Module | Responsibility |
| --- | --- |
| `config.yaml` | Fixed table: file pattern, parser, expected fields, timestamp format |
| `select.py` | Chooses a parser from the fixed table (extension plus a fixed first-line check) |
| `parsers/auth_regex.py` | Fixed regexes for Linux auth and syslog lines |
| `parsers/json_fixed.py`, `ndjson_fixed.py`, `csv_fixed.py` | Fixed field names and column mapping |
| `normalize.py` | Fixed timestamp formats, maps parsed fields to the canonical event |
| `pipeline.py` | Runs select, parse, normalize, store, then shared analysis |

The baseline has a switch `alias_table: none | static`. With `none`, parsers expect exact field names. With `static`, an engineer-written alias list (for example `user`, `account`) is allowed, which gives a fairer second baseline.

**Stream 2 (`trace/stream2`) — parser-aware**

| Module | Responsibility |
| --- | --- |
| `inspect.py` | Sniffs encoding and format from content; reports unknown or ambiguous |
| `identify.py` | Scores likely log source from structural indicators, with confidence |
| `fingerprint.py` | Computes a schema fingerprint from field names, types and nesting |
| `registry.py` | Loads parser plugins and their schema definitions; selects a parser and records why |
| `parsers/` | Plugins implementing `BaseParser`: `auth_syslog`, `json_generic`, `ndjson_generic`, `csv_generic` |
| `schemas/*.yaml` | Known schema definitions and versions per parser |
| `adapt/suggest.py` | Proposes field mappings with a confidence score |
| `adapt/validate.py` | Checks proposed mappings against types, value patterns and required fields |
| `adapt/policy.py` | Decides `auto_approved`, `needs_review` or `rejected`; applies stored approvals |
| `normalize.py` | Format-detecting timestamp parser; applies approved mappings to the canonical event |
| `pipeline.py` | Runs inspect, identify, select, adapt, normalize, store, then shared analysis |

**Evaluation (`trace/evaluation`)**

| Module | Responsibility |
| --- | --- |
| `ground_truth.py` | Loads expected results for a dataset partition |
| `align.py` | Matches each stream's output records to ground-truth records |
| `metrics.py` | Computes all metrics defined in the benchmark specification |
| `compare.py` | Builds side-by-side tables per variation category |
| `report.py` | Writes the comparative report as Markdown and HTML |

**Dataset generator (`tools/dataset_generator`)** creates variations, manifests and ground truth. It is separate from both streams and from evaluation.

## 5. Stream 2 design: detection, registry and mapping suggestion

Stream 2 suggests mappings with a transparent scoring method (name, values, type, context), not an LLM. This is the research core, so it must be explainable and measurable.

**5.1 Processing steps**

1. **Inspect.** Read a sample (first 200 records or lines). Detect encoding (UTF-8, then fallback, reporting uncertainty) and format: JSON array, NDJSON, CSV, syslog-like text, or unknown. Format uses structure only: field-count consistency for CSV, one JSON object per line for NDJSON, regex hit rate of at least 60 percent for syslog.
2. **Identify source.** Each source signature is a weighted set of indicators (for example `sshd[` with `Failed password`, or fields holding an IP, a username and an outcome). Output ranked candidates with confidence. If the top score is below 0.60, or within 0.15 of the runner-up, the result is `ambiguous`.
3. **Fingerprint.** Build two hashes: a full fingerprint (sorted field paths plus inferred types) and a shape fingerprint (types and nesting only, names ignored). A changed full fingerprint with an unchanged shape fingerprint signals a probable rename.
4. **Select parser.** The registry keeps parsers whose supported format matches and whose schema compatibility is at least 0.70. It stores the reason as JSON: candidates, scores, thresholds, outcome.
5. **Adapt.** For each canonical field the known schema expects but the file lacks, score unmatched observed fields as mapping candidates (5.2).
6. **Validate and apply policy** (5.3), then normalize.
7. **Fallback.** No suitable parser or an ambiguous source means records are stored as `unsupported` with the reason. Stream 2 never guesses.

**5.2 Mapping score**

```latex
score(f, c) = 0.40 \cdot name(f, c) + 0.40 \cdot values(f, c) + 0.10 \cdot type(f, c) + 0.10 \cdot context(f, c)
```

Here `f` is an observed field and `c` a canonical field. Each term is in \[0, 1\].

| Term | How it is computed |
| --- | --- |
| `name` | Split names on snake, camel and dash boundaries and lowercase. Take the best of: synonym-dictionary hit (1.0), token overlap, and normalized string similarity |
| `values` | Test up to 100 sampled values against the canonical field's profile: IP validity for `source_ip`, parseable date for `timestamp`, username pattern for `username`, known outcome vocabulary for `event_type`, 0 to 65535 for ports |
| `type` | 1.0 if the inferred type is allowed for the canonical type, else 0 |
| `context` | Source-specific rules, for example in an auth source `dest` can never map to `source_ip` |

The synonym dictionary is a YAML file built **from the development set only**. Neither the validation nor the test partition may influence it.

**5.3 Validation and review policy**

| Outcome | Condition | Effect in benchmark runs |
| --- | --- | --- |
| `auto_approved` | Score at least 0.85, values term at least 0.90, no rival field within 0.10 | Mapping applied |
| `needs_review` | Score 0.50 to 0.85, or two fields compete for one canonical field, or one field fits two canonical fields | Not applied under `review_policy: conservative`; applied only in an `oracle` ablation run |
| `rejected` | Score below 0.50 or a validator fails | Field stays unmapped |

If a required canonical field has no valid mapping, the record is flagged `missing_required` and is not turned into a canonical event.

Thresholds are tuned on the validation set once, then frozen before the test set is run. Approved mappings are stored with a version and reused only when source and full fingerprint match exactly. The original field name and value are always kept next to the mapped value.

## 6. Canonical event model and data contracts

Both streams produce records in one canonical shape, but each builds its own records with its own code. The shape is a specification, not shared data. The TSVD benchmark uses the same field names, so `host` is used here instead of the SRS's `hostname`.

**6.1 Canonical event fields**

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `event_id` | string | yes | `S1-<run>-<n>` or `S2-<run>-<n>` |
| `timestamp` | ISO 8601 UTC string | yes | Normalized; null if invalid |
| `timestamp_original` | string | yes | Exactly as found in the source |
| `source_type` | enum | yes | `linux_auth`, `json_app`, `csv_app` |
| `event_type` | enum | yes | `login_failure`, `login_success`, `sudo_command`, `connection`, `other` |
| `username` | string | for login and sudo events | Original case kept |
| `source_ip` | string | for login events | IPv4 or IPv6 |
| `host` | string | optional |  |
| `process_name` | string | optional |  |
| `destination_ip`, `source_port`, `destination_port`, `protocol` | various | optional | Used by connection events |
| `raw_record_reference` | object | yes | `{source_file_id, locator}`; locator is line number or record index |
| `field_status` | map | yes | Per field: `present`, `null`, `missing`, `invalid`, `unavailable` |
| `provenance` | object | yes | `parser_id`, `parser_version`, `schema_fingerprint`, `mapping_ids`, `parse_status`, `validation_status`, `processed_at` |

A field that cannot be extracted stays null with a `field_status`. Nothing is ever invented.

**6.2 Failure model**

Every record that is not turned into an event becomes a `ParseFailure` with a reason code: `MALFORMED`, `TRUNCATED`, `MISSING_REQUIRED`, `INVALID_TIMESTAMP`, `INVALID_TYPE`, `UNSUPPORTED_FORMAT`, `AMBIGUOUS_SOURCE`, `UNMAPPED_FIELD`. Silent dropping is a defect, and the silent omission rate is measured by comparing input record counts with events plus failures.

**6.3 Interfaces**

```python
class BaseParser(Protocol):
    parser_id: str
    version: str
    supported_formats: list[str]
    def detect(self, sample: Sample) -> DetectResult: ...
    def schema(self) -> SchemaDefinition: ...
    def parse(self, path: Path) -> Iterator[RawRecord | ParseFailure]: ...

# normalization (one implementation per stream)
def normalize(record: RawRecord, mapping: MappingSet) -> CanonicalEvent | ParseFailure: ...

# shared analysis: pure functions over one stream's events
def run_detection(events: list[CanonicalEvent]) -> list[Finding]: ...
def correlate(events: list[CanonicalEvent], findings: list[Finding]) -> list[Correlation]: ...
def reconstruct(correlations: list[Correlation], findings: list[Finding]) -> list[Incident]: ...
```

Stream 1 passes a fixed mapping built from its config. Stream 2 passes the mapping set produced by its adaptation step. The normalizers differ; the interface does not.

## 7. Storage design

There are three SQLite files per run, under `runs/<run_id>/`: `stream1.db`, `stream2.db` and `evaluation.db`. Both stream databases use the same table definitions, with extra tables for Stream 2. Each carries a `CHECK (stream_id = 1)` or `= 2` constraint, so a record from the wrong stream cannot be inserted. SQLAlchemy models are optional; plain `sqlite3` with a schema file is enough.

**Tables in each stream database**

| Table | Purpose | Key columns |
| --- | --- | --- |
| `run_info` | One row per run | `run_id`, `stream_id`, `status`, `started_at`, `finished_at`, `config_json`, `versions_json` |
| `source_files` | Inputs as seen by this stream | `file_id`, `name`, `size`, `sha256`, `sha256_after`, `format_detected` |
| `events` | Canonical events | Fields from section 6.1, `field_status` and `provenance` as JSON |
| `parse_failures` | Records not turned into events | `file_id`, `locator`, `reason_code`, `detail` |
| `findings` | Detection results | `finding_id`, `rule_id`, `rule_version`, `severity`, `supporting_event_ids`, `explanation` |
| `correlations` | Links between events | `correlation_id`, `method`, `strength` (`strong` or `weak`), `event_ids` |
| `incidents` | Reconstructed sequences | `incident_id`, `summary`, `start_ts`, `end_ts`, `completeness` |
| `incident_events` | Event membership | `incident_id`, `event_id`, `position`, `link_type` (`observed` or `inferred`) |
| `timings` | Per-stage cost | `stage`, `seconds`, `peak_memory_mb`, `records` |

**Extra tables in `stream2.db`**

| Table | Purpose | Key columns |
| --- | --- | --- |
| `parser_selections` | Why a parser was chosen | `file_id`, `candidates_json`, `chosen_parser`, `reason_json`, `confidence` |
| `schema_fingerprints` | Observed schemas | `file_id`, `full_fingerprint`, `shape_fingerprint`, `matched_schema`, `similarity` |
| `mappings` | Proposed and applied mappings | `mapping_id`, `file_id`, `observed_field`, `canonical_field`, `score`, `components_json`, `status`, `applied` |
| `mapping_approvals` | History of decisions | `mapping_id`, `decision`, `decided_by`, `decided_at`, `note` |

**Tables in `evaluation.db`**

| Table | Purpose |
| --- | --- |
| `eval_runs` | Dataset partition, config, software and parser versions, seeds |
| `alignments` | For each ground-truth record and stream: matched event, failure, or nothing |
| `metrics` | `scenario`, `stream`, `metric`, `value`, `numerator`, `denominator` |
| `notes` | Interpretation text kept apart from measured values |

The evaluation database stores results only. It holds no copies of stream events, only references by `event_id`. Ground truth stays in files under `datasets/`, not in any database the streams can open.

## 8. Shared detection, correlation and reconstruction

The analysis code lives once in `trace/shared/analysis`, so a difference in findings between streams can only come from differences in the events they were given. Both streams read the same `analysis_config.yaml`, which fixes thresholds for every run.

**8.1 Detection rules (version 1.0)**

| Rule | Fires when | Default parameters |
| --- | --- | --- |
| DET-01 Repeated failed logins | At least N `login_failure` events from one `source_ip` within a window | N = 5, window = 600 s |
| DET-02 Success after failures | A `login_success` for the same `username` and `source_ip` follows at least M failures within a window | M = 3, window = 600 s |
| DET-03 Many accounts from one IP | One `source_ip` attempts at least K distinct `username` values within a window | K = 4, window = 600 s |

Each finding stores the rule ID and version, severity, supporting `event_id` list and a plain explanation. A finding is a rule match, never a confirmed attack. Events missing a timestamp, username or source IP are skipped by the rules that need them, and the finding run records how many were skipped. This is the mechanism by which weak parsing reduces detection recall.

**8.2 Correlation**

| Strength | Condition | Method name |
| --- | --- | --- |
| `strong` | Same `username`, `source_ip` and `host`, gap between consecutive events at most 600 s | `same_user_ip_host` |
| `weak` | Same `source_ip` only, within the window | `same_ip_window` |

Time proximity alone never creates a correlation. Auth logs have no unique session identifier, so no link is `conclusive`; the strength labels say so. Each correlation lists its events, method and attributes.

**8.3 Reconstruction**

Incidents are built from findings and correlations in this order: a failure burst (DET-01 or DET-03), then a success (DET-02), then optional `sudo_command` events by the same username on the same host within 1800 s. Events are sorted by `timestamp` then `event_id`.

- Each incident lists its events in order with `link_type`: `observed` when the order comes from timestamps of correlated events, `inferred` when a weak correlation bridges a step.
- `stages_present` records which of the three stages were found, so partial reconstructions are reported as partial.
- Events with a null timestamp are excluded from ordering and listed under `excluded_events`.
- Incidents from the two streams are never merged; evaluation compares them separately against ground truth.

## 9. CLI, reports, errors, provenance and testing

**9.1 Command line**

| Command | What it does |
| --- | --- |
| `trace register <dir> --run r1` | Copies inputs into `runs/r1/inputs` read-only and records SHA-256 hashes |
| `trace run stream1 --run r1 --partition dev` | Runs Stream 1 and writes `stream1.db` |
| `trace run stream2 --run r1 --partition dev --review-policy conservative` | Runs Stream 2 and writes `stream2.db` |
| `trace review list`, `approve <id>`, `reject <id>` | Handles `needs_review` mappings in Stream 2 |
| `trace evaluate --run r1 --partition test` | Reads both databases read-only plus ground truth; writes `evaluation.db` |
| `trace report stream1`, `stream2`, `comparison` | Generates Markdown and HTML reports |
| `trace explain <event_id>` | Prints the provenance chain for one event |

The dataset generator runs separately as `python -m tools.dataset_generator`.

**9.2 Reports**

- **Per-stream report:** record counts, failures by reason code, findings with evidence event IDs, incidents, and a time-sorted event table. Stream 2 adds parser selection explanations and a mapping table with scores and status.
- **Comparison report:** every metric from the benchmark specification, by variation category and by partition, with measured results kept apart from interpretation.
- No timeline widget or graph in v1; the sorted table is the timeline.

**9.3 Errors and job status**

Each file is processed inside its own try block. A parser exception is stored as a `ParseFailure` with reason `UNSUPPORTED_FORMAT` or `MALFORMED` and a traceback in `detail`; the run continues. A run ends as `completed`, `partial` (any file failed) or `failed` (nothing processed). A run is never reported as complete when anything was skipped.

**9.4 Provenance**

Every event stores its source file, locator, parser ID and version, schema fingerprint, mapping IDs, parse and validation status. `trace explain` answers: where did this event come from, which parser read it, which mappings changed it, and which findings cite it. Original values remain in `raw_record_reference` and in the stored raw text of each record.

**9.5 Reproducibility**

Each run stores the git commit, package versions, config files, random seeds and file hashes in `run_info`. Re-running with the same inputs and config must give identical events.

**9.6 Testing**

| Suite | Covers | Runs |
| --- | --- | --- |
| Unit: parsers | Golden input and expected output per parser, plus invalid, missing-field and extra-field cases | Every commit |
| Unit: Stream 2 | Format detection, source scoring, fingerprints, mapping scores, policy thresholds | Every commit |
| Unit: analysis | Each rule with a fixed event list, including boundary cases | Every commit |
| Unit: metrics | Hand-computed examples for each metric | Every commit |
| Separation | Import boundaries, read-only evaluation, hash checks, deleted-database case, ground-truth path scan | Every commit |
| Integration | Tiny dataset through register, both streams, evaluate, report | Before each milestone |
| Generator | Same seed gives identical output; originals never modified; ground truth matches variants | Every commit |

## 10. Design decisions and open questions

| ID | Decision | Alternative | Reason |
| --- | --- | --- | --- |
| D1 | Detection, correlation and reconstruction are written once and run on each stream's own events | Separate copies per stream, as in the SRS | Keeps parsing as the only variable; isolation still holds because data never crosses |
| D2 | One SQLite file per stream plus one for evaluation | One PostgreSQL database with `stream_id` | Physical separation, no server, simple read-only evaluation |
| D3 | Mappings come from a transparent scoring method | An LLM proposing mappings | Explainable, repeatable, measurable. An LLM could later rank candidates but never approve them |
| D4 | Stream 1 is strict by default, with an optional static alias table | Strict only | A second, fairer baseline answers the objection that the baseline was built to fail |
| D5 | Timestamp parsing is separate in each stream | A shared parser | Timestamp variation is one of the tested categories |
| D6 | Review policy is `conservative` by default, with an `oracle` ablation | Always apply suggestions | Shows the cost of human review separately from the algorithm |
| D7 | Thresholds are tuned on the validation set, then frozen | Tune on all data | Prevents the test set from influencing Stream 2 |
| D8 | CLI and static reports in v1 | Web UI | Saves the largest block of effort without touching the experiment |

**Open questions**

- [ ] Is this a portfolio project, a final-year thesis or a paper? This sets how much statistical rigor the evaluation needs.
- [ ] Keep D1 (shared analysis code), or duplicate it per stream as the SRS describes?
- [ ] Is Zeek a firm stretch goal or dropped entirely?
- [ ] Which one public dataset enters in phase 3, for example the LogHub OpenSSH logs?
- [ ] What is the fixed deadline, if any, and how many hours per week are available?
