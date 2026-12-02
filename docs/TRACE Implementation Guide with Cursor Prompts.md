# TRACE Implementation Guide with Cursor Prompts

Dec 2, 2026 · @IQBAL's Shaheen

## 1. Working with Cursor: ground rules

Cursor writes code quickly but will not protect the experiment. The design decisions below are yours; Cursor implements them in small, tested pieces.

**Put these in the repo first**

- Save the SDD and the benchmark specification as `docs/SDD.md` and `docs/TSVD_spec.md`, and attach the relevant section with `@` in every prompt.
- Create `.cursor/rules/trace.mdc` with the rules below, so they apply to every prompt.

```text
Project: TRACE (two-stream log parsing comparison). Python 3.11, type hints, dataclasses or Pydantic, pytest, ruff.
1. trace_lab/stream1 and trace_lab/stream2 must never import each other. Both may import only trace_lab/shared. Use absolute imports only.
2. trace_lab/shared is stateless: pure functions and data classes, no globals or caches.
3. Timestamp parsing, field mapping and format detection are NOT shared. Each stream owns its own.
4. Stream code must never read datasets/tsvd/ground_truth or truth_manifest.json.
5. Never invent a field value. Use null plus a field_status entry.
6. Never drop a record silently: every input record becomes an event or a ParseFailure.
7. Original input files are read-only. Never modify them.
8. Add no new dependency without asking. Standard library first.
9. Every module ships with pytest tests. Run the tests after each change.
10. Do not change interfaces defined in docs/SDD.md. If a change is needed, stop and ask.
11. Keep changes inside the task scope. Do not refactor unrelated files.
```

**How to prompt**

1. One task per prompt: one module and its tests. Each prompt below is sized that way.
2. Ask for tests first on parsers, using golden input and expected output files you reviewed.
3. Read every diff. Run `pytest` and `ruff` yourself before you commit.
4. Commit after each green task, and tag each finished step (`g0`, `g1`, and so on).
5. If Cursor changes a test to make it pass, reject the change and fix the code.

**Decisions that stay with you**

Mapping weights and thresholds, ground-truth rules, the stream-separation boundary, the metric definitions, and what counts as a correct mapping. If Cursor proposes changing any of them, treat it as a design change and update the SDD first.

**Typical Cursor failure modes**

- Creating a helper that both streams import, which breaks rule R3 (the separation test catches this).
- Reading ground truth in stream code to make a test pass.
- Catching exceptions and returning an empty list, which hides records (the silent omission test catches this).
- Adding libraries, or generating large files in one go that disagree with each other.

## 2. Repository structure and setup

**Name the Python package `trace_lab`, not `trace`.** A package called `trace` shadows a standard-library module. The CLI command can still be `trace`. Wherever the SDD writes `trace/`, read `trace_lab/`.

```text
TRACE/
  pyproject.toml
  README.md
  .cursor/rules/trace.mdc
  docs/                      SDD.md, TSVD_spec.md
  trace_lab/
    cli.py
    shared/                  models.py, canonical.py, inputs.py, db.py, report.py
      analysis/              detect.py, correlate.py, reconstruct.py, analysis_config.yaml
    stream1/                 config.yaml, select.py, normalize.py, pipeline.py
      parsers/               auth_regex.py, json_fixed.py, ndjson_fixed.py, csv_fixed.py
    stream2/                 inspect.py, identify.py, fingerprint.py, registry.py,
                             normalize.py, pipeline.py
      parsers/               base.py, auth_syslog.py, json_generic.py, ndjson_generic.py, csv_generic.py
      schemas/               auth_app_v1.yaml
      adapt/                 suggest.py, validate.py, policy.py, synonyms.yaml
    evaluation/              ground_truth.py, align.py, metrics.py, compare.py, report.py
  tools/dataset_generator/   base.py, variations/, truth.py, manifest.py, __main__.py
  datasets/tsvd/             (generated; see benchmark spec section 4)
  runs/                      (git-ignored output)
  tests/
    shared/  stream1/  stream2/  evaluation/  generator/  separation/  integration/
```

**Setup steps**

1. Install Python 3.11 or newer, Git and Cursor. Create the repository and a virtual environment.
2. Create `pyproject.toml` with the dependencies `typer`, `pyyaml` and `psutil`, and dev dependencies `pytest`, `ruff` and `pytest-cov`. Everything else is the standard library: `re`, `json`, `csv`, `sqlite3`, `hashlib`, `datetime`, `difflib`.
3. Install with `pip install -e ".[dev]"`.
4. Add `runs/` and `datasets/tsvd/` to `.gitignore`; the generator can recreate the datasets from the committed config and seeds.
5. Save the two spec documents under `docs/` and add the Cursor rules file.

**Separation test to add on day one**

Place this in `tests/separation/test_boundaries.py`. It needs absolute imports, so require them in the Cursor rules.

```python
import ast
import pathlib

ROOT = pathlib.Path("trace_lab")


def imported_modules(path):
    tree = ast.parse(path.read_text(encoding="utf-8"))
    for node in ast.walk(tree):
        if isinstance(node, ast.Import):
            for alias in node.names:
                yield alias.name
        elif isinstance(node, ast.ImportFrom) and node.module:
            yield node.module


def test_streams_do_not_import_each_other():
    for stream, other in (("stream1", "stream2"), ("stream2", "stream1")):
        for f in (ROOT / stream).rglob("*.py"):
            bad = [m for m in imported_modules(f) if m.startswith(f"trace_lab.{other}")]
            assert not bad, f"{f} imports {bad}"


def test_processing_code_never_touches_ground_truth():
    for part in ("stream1", "stream2", "shared"):
        for f in (ROOT / part).rglob("*.py"):
            text = f.read_text(encoding="utf-8")
            assert "ground_truth" not in text and "truth_manifest" not in text, f
```

## 3. Build order

Build in this order. Each step ends with something that runs and has tests, and a Git tag. Do not start a step before the previous one is green. Size is relative effort: S is a day or two, M about a week, L about two weeks at part-time pace.

| Step | Goal | Main tasks | Done when | Size |
| --- | --- | --- | --- | --- |
| G0 | Foundation | Repo, tooling, shared models, canonical schema, input registration with SHA-256, SQLite schema, CLI skeleton, separation tests | `trace register` hashes files; separation tests run and pass | S |
| G1 | Benchmark generator, phase 1 | Base dataset generator, originals in NDJSON, JSON array and CSV, variations SV01 to SV06, truth writer, manifests, partitions | Same seed gives identical hashes; generator validator passes on all three partitions | M |
| G2 | Stream 1 | Fixed config, parser selection, four parsers, normalize, validate, store events and failures | SV01 on dev: every record is an event or a failure; golden tests pass | M |
| G3 | Shared analysis | DET-01 to DET-03, correlation, reconstruction, analysis config, per-stream report | Rule tests with boundary cases pass; Stream 1 produces findings and incidents | M |
| G4 | Evaluation v1 | Ground-truth loader, alignment, extraction metrics, comparison report | Metrics match hand-computed examples; first report on Stream 1 alone. **First demonstrable version** | M |
| G5 | Stream 2 foundation | Base parser interface, registry, inspector, source identification, fingerprints, four plugins, selection explanations, unknown-input fallback | Parser selection accuracy measured on dev; unknown files reported as unsupported, never guessed | L |
| G6 | Stream 2 adaptation | Mapping suggester, validator, review policy, mappings tables, review commands, normalize with mappings | SV02-A mappings found on dev; SV02-C flagged ambiguous; thresholds tuned on validation | L |
| G7 | Remaining variations and metrics | Variations SV07 to SV15 and combinations, both streams extended, mapping, detection, reconstruction and performance metrics, conditions A to D | All 15 categories run end to end on dev and validation | L |
| G8 | Freeze, test run and write-up | Freeze tag, run test partition, comparison report, error analysis, README, limitations, demo recording | Report states measured results apart from interpretation; all acceptance criteria met | M |

**Stretch goals, in this order, only after G8**

1. One public sample (for example LogHub OpenSSH) for format and extraction checks.
2. Zeek logs as an additional plugin in both streams.
3. A thin FastAPI wrapper and a simple web page for the reports.
4. Isolation Forest on each stream's events.
5. LLM-written summaries grounded in event IDs, in a separate module that never approves mappings.
6. Relationship graph and interactive timeline.
7. Suricata and EVTX plugins, which also show the registry's extensibility.

**Gates between steps**

- After G4 you can already show a working pipeline, ground truth and a metrics report. Stop and review the benchmark rules here, because mistakes in ground truth are cheapest to fix now.
- After G6, freeze the mapping method. Later steps add inputs, not new ideas.
- Before G8, nothing is tuned on the test partition.

## 4. Cursor prompts by step

Paste one prompt at a time, with the named sections attached using `@`. Each ends with the same closing instruction, shown once here and implied in every prompt below:

```text
Closing instruction (add to every prompt): Follow .cursor/rules/trace.mdc. Write the tests first or alongside. Run pytest and ruff, fix failures, then summarize the files you changed. Do not touch other files.
```

**G0: Foundation**

```text
G0-1 Models and canonical schema
@docs/SDD.md section 6
Create trace_lab/shared/models.py with dataclasses RawRecord, CanonicalEvent, ParseFailure, Finding, Correlation, Incident, Provenance, and an enum FailureCode with the codes in SDD 6.2. Create trace_lab/shared/canonical.py holding the canonical schema (fields, types, required rules per event_type) and validate_event(event) that returns a list of problems. Tests in tests/shared/.
```

```text
G0-2 Input registration
@docs/SDD.md sections 3, 9.1
Create trace_lab/shared/inputs.py: register_inputs(src_dir, run_dir) copies files into runs/<run>/inputs, makes them read-only, and writes inputs_manifest.json with file_id (f0001, f0002, ...), relative path, size and sha256. verify_inputs(run_dir) recomputes hashes and raises if any file changed. Add the CLI command `trace register` with Typer in trace_lab/cli.py. Tests: a modified file is detected.
```

```text
G0-3 Databases
@docs/SDD.md section 7
Create trace_lab/shared/db.py: create_stream_db(path, stream_id) runs the DDL for the stream tables from SDD 7 with CHECK (stream_id = <n>) on every table that has the column, plus the extra Stream 2 tables when stream_id is 2. Add insert helpers for events, parse_failures, findings, correlations, incidents and timings, and open_readonly(path) using sqlite3 URI mode=ro. Tests: inserting a record for the wrong stream is rejected; a read-only connection cannot write.
```

```text
G0-4 Separation tests
Create tests/separation/test_boundaries.py exactly as given in docs/Implementation guide section 2 (copy the code I paste below). Make it pass on the empty skeleton and make sure it runs in CI with pytest.
[paste the test code from section 2]
```

**G1: Benchmark generator, phase 1**

```text
G1-1 Base dataset generator
@docs/TSVD_spec.md sections 2.1 to 2.4
In tools/dataset_generator/base.py implement generate_base(seed, base_id, n_events=1000) returning (source_records, base_truth). Source records use the auth_app_v1 fields ts, user, src_ip, action, host, rec_id. Include the scenarios in section 2.3: benign activity, brute force (>=5 failures, one IP, 10 minutes), success after failures (>=3), password spraying (>=4 users), privileged follow-up (sudo within 30 minutes), and near-miss cases just under each threshold. base_truth has the expected canonical event per rec_id and scenario labels, plus incidents.json content. Use only random.Random(seed). Entities (users, IP ranges, hosts, time window) must be disjoint between base_ids. Tests: same seed gives identical output; each scenario meets its threshold; near-misses stay below it.
```

```text
G1-2 Variations SV01 to SV06
@docs/TSVD_spec.md section 3, rows SV01 to SV06
Create tools/dataset_generator/variations/ with one module per variation. Each exposes apply(records, fmt, rng, params) and returns the rendered file text plus a per-record outcome (expected status, expected field status, expected mapping, mapping class). Implement the exact rules in the table, including rename pools P1 and P2 loaded from tools/dataset_generator/generator_config.yaml (I will supply the pool contents). Support fmt in {ndjson, json_array, csv}. Tests: determinism by seed, original records unchanged, outcomes consistent with the output (for example SV06 records really lack the field).
```

```text
G1-3 Truth, manifests and partitions
@docs/TSVD_spec.md sections 4 and 5
Implement truth.py and manifest.py: write opaque file names (f0001.ndjson), *.records.jsonl, *.file.json, incidents.json, inputs_manifest.json (stream-safe) and truth_manifest.json (evaluation only). Partition by base dataset: 4 development, 3 validation, 5 test; pool P2 only in test. Add `python -m tools.dataset_generator build --config generator_config.yaml --out datasets/tsvd` and a `validate` command that checks every locator exists, counts match and no truth line is missing. Tests: file names never reveal the variation; truth paths never appear in inputs_manifest.json.
```

**G2: Stream 1**

```text
G2-1 Stream 1 config and selection
@docs/SDD.md sections 4 and 6
Create trace_lab/stream1/config.yaml (the fixed table: file extension, parser, expected fields, timestamp format for auth_app_v1, with alias_table: none) and trace_lab/stream1/select.py that picks a parser from this table by extension plus a fixed first-line check. Unknown extension returns a ParseFailure with UNSUPPORTED_FORMAT for the file. No Stream 2 code. Tests with sample files.
```

```text
G2-2 Stream 1 parsers
@docs/SDD.md sections 4, 6.2, 6.3
Create trace_lab/stream1/parsers/ with auth_regex.py, json_fixed.py, ndjson_fixed.py and csv_fixed.py. They read exactly the fields in config.yaml (CSV by column position) and yield RawRecord or ParseFailure per record, with locator rules from TSVD spec 4.3. Never raise on a bad record: emit MALFORMED. Never drop a record. Golden tests: for each parser, a valid file, a file with a malformed line, a file with a missing field, and the expected output that I will review.
```

```text
G2-3 Stream 1 normalize, validate, pipeline
@docs/SDD.md sections 4, 6, 9.3
Create normalize.py (fixed timestamp formats only, map action values to event_type, keep timestamp_original, set field_status) and pipeline.py: run select, parse, normalize, canonical validation, store events and failures in stream1.db, record timings and job status (completed, partial, failed). Add `trace run stream1 --run r1 --partition dev`. Check that input hashes are verified before and after. Test: for every input record exactly one event or one failure exists.
```

**G3: Shared analysis**

```text
G3-1 Detection rules
@docs/SDD.md section 8.1
Create trace_lab/shared/analysis/detect.py with DET-01, DET-02 and DET-03 as pure functions: run_detection(events, config) -> list[Finding]. Read thresholds from analysis_config.yaml. Skip events missing timestamp, username or source_ip where the rule needs them and return the skipped count in a diagnostics object. Each Finding stores rule_id, rule_version, severity, supporting event_ids and an explanation. No database access inside this module. Tests: exactly-at-threshold, one-below-threshold, window edge, and missing-field cases.
```

```text
G3-2 Correlation and reconstruction
@docs/SDD.md sections 8.2 and 8.3
Create correlate.py and reconstruct.py as pure functions. Correlation strengths: strong (same username, source_ip and host within 600 s) and weak (same source_ip in the window). Time proximity alone never creates a link. Reconstruct incidents: failure burst, then success, then optional sudo by the same user and host within 1800 s; sort by timestamp then event_id; record link_type observed or inferred, stages_present and excluded_events. Tests with small hand-built event lists.
```

```text
G3-3 Wire into Stream 1 and report
@docs/SDD.md sections 8 and 9.2
Call the shared analysis from trace_lab/stream1/pipeline.py using only Stream 1 events, store findings, correlations and incidents in stream1.db, and add trace_lab/shared/report.py that renders one stream's results to Markdown: counts, failures by reason code, findings with evidence event IDs, incidents, a time-sorted event table. Add `trace report stream1`. Test: findings reference only event_ids that exist in the same database.
```

**G4: Evaluation v1**

```text
G4-1 Ground truth and alignment
@docs/TSVD_spec.md sections 4 and 6.1
Create trace_lab/evaluation/ground_truth.py (load records.jsonl, file.json, incidents.json for a partition) and align.py: for each ground-truth (file_id, locator) look up the stream output through its raw_record_reference and assign one outcome: matched, missed, silent_omission, correct_failure, fabricated_event, spurious. Open stream databases read-only only. Tests with tiny hand-made databases, one case per outcome, plus duplicate events at one key.
```

```text
G4-2 Extraction metrics
@docs/TSVD_spec.md section 6.3
Create trace_lab/evaluation/metrics.py with record coverage, field extraction accuracy, exact-event accuracy, event precision, fabricated-event rate, silent omission rate, invalid-record detection and failure-code accuracy, each returning value, numerator and denominator. Tests use small examples whose answers I computed by hand (I will supply them). Do not compute any composite score.
```

```text
G4-3 Comparison report
@docs/TSVD_spec.md sections 6 and 7
Create compare.py and report.py: group metrics by variation category using truth_manifest.json (evaluation may read it), write evaluation.db and a Markdown and HTML report with one table per metric group, measured results first and an empty Interpretation section left for me. Add `trace evaluate --run r1 --partition dev` and `trace report comparison`. Test: both stream databases keep identical hashes after evaluation.
```

**G5: Stream 2 foundation**

```text
G5-1 Parser interface and registry
@docs/SDD.md sections 4, 5, 6.3
Create trace_lab/stream2/parsers/base.py with the BaseParser protocol (parser_id, version, supported_formats, detect, schema, parse) and registry.py that loads parser plugins and their schema YAML files, selects a parser from format, source and schema compatibility (threshold 0.70), and returns a reason object listing candidates, scores and outcome. A failing plugin must not stop the run. Tests with two fake plugins, including a crashing one.
```

```text
G5-2 Inspect, identify, fingerprint
@docs/SDD.md sections 5.1 steps 1 to 3
Create inspect.py (encoding and format detection from a 200-record sample, never from the file name), identify.py (weighted indicators per source, confidence, ambiguous when the top score is below 0.60 or within 0.15 of the runner-up) and fingerprint.py (full fingerprint from sorted field paths and inferred types, plus a names-ignored shape fingerprint). Tests: a file named wrongly still detects correctly; an ambiguous file reports ambiguity.
```

```text
G5-3 Plugins and pipeline
@docs/SDD.md sections 4, 5 and 9
Implement plugins json_generic, ndjson_generic, csv_generic and auth_syslog with schemas/auth_app_v1.yaml (no adaptation yet; identity mapping for the known schema). Create trace_lab/stream2/pipeline.py and `trace run stream2`, storing parser_selections and schema_fingerprints and the same events and failures tables as Stream 1. Unknown or ambiguous input becomes UNSUPPORTED_FORMAT or AMBIGUOUS_SOURCE for every record. Test: Stream 2 matches Stream 1 on SV01 and fails safely on SV15.
```

**G6: Stream 2 adaptation**

```text
G6-1 Mapping suggestions
@docs/SDD.md section 5.2
Create adapt/suggest.py implementing the score 0.40*name + 0.40*values + 0.10*type + 0.10*context exactly as defined, with a synonyms.yaml I will fill from the development partition. Return for each observed field its ranked canonical candidates and the four component scores. Tests: each term on its own, plus a renamed-field example.
```

```text
G6-2 Validation and review policy
@docs/SDD.md section 5.3
Create adapt/validate.py (type, value-pattern, required-field and source-specific checks) and adapt/policy.py (auto_approved, needs_review, rejected with the exact conditions in the table, review_policy conservative or oracle). Store everything in the mappings and mapping_approvals tables. Add `trace review list|approve|reject`. Tests: rivals within 0.10 give needs_review; one field fitting two canonical fields gives needs_review; a required field with no valid mapping gives MISSING_REQUIRED.
```

```text
G6-3 Normalize with mappings
@docs/SDD.md sections 5 and 6
Create stream2/normalize.py (format-detecting timestamp parser, applies only applied mappings, keeps original field names and values, sets field_status, adds provenance with mapping_ids) and connect it in the pipeline. Add reuse of an approved mapping only when source and full fingerprint match exactly. Tests: SV02-A and SV02-C results on development files.
```

**G7: Remaining variations and metrics**

```text
G7-1 Variations SV07 to SV15 (generator)
@docs/TSVD_spec.md section 3, rows SV07 to SV15
Add one module per variation with the exact rules and expected outcomes, including the six SV14 combinations, assumed_year handling for syslog timestamps, and the SV15 unsupported files. Regenerate the datasets and re-run the generator validator. Tests as in G1-2.
```

```text
G7-2 Extend both streams
Run both streams on the development partition and list every category that fails. For each, extend the relevant code in the correct stream only: Stream 1 gets only what a conventional parser would reasonably have (timestamp formats listed in its config), Stream 2 gets the adaptive logic. Do not copy code between streams. Show me the failures list before editing and wait for my choice on each.
```

```text
G7-3 Remaining metrics and conditions
@docs/TSVD_spec.md sections 1.2, 6.2, 6.4, 6.5
Add the parsing and schema metrics, detection, correlation, reconstruction, traceability and performance metrics. Add run configurations for conditions A (strict), B (static alias table), C (Stream 2 conservative) and D (Stream 2 oracle). Tests for every metric with hand-computed examples.
```

**G8: Freeze, test run and write-up**

```text
G8-1 Freeze and final run
@docs/TSVD_spec.md sections 5 and 7
Add a script scripts/freeze.py that records the git commit, config hashes, dictionary and thresholds into eval_runs, refuses to run the test partition if the working tree is dirty or the freeze tag is missing, and refuses a second test run on the same partition unless --new-partition is given. Then add `trace evaluate --partition test` to run conditions A to D, five timing repetitions, and the bootstrap intervals from TSVD spec 7.2.
```

```text
G8-2 README and report scaffold
Write README.md (what TRACE is, how to install, how to run the full demo in five commands, folder map, limitations) and a results report template that keeps Measured results, Interpretation and Limitations as separate sections. Do not write conclusions; leave them empty.
```

## 5. Checks, timeline and acceptance mapping

**5.1 Checks to run at the end of every step**

- [ ] `pytest` and `ruff` pass, and the separation tests pass.
- [ ] Re-running the same command with the same inputs gives identical output.
- [ ] Input file hashes are unchanged after the run.
- [ ] For every input record there is exactly one event or one failure.
- [ ] No stream package imports the other, and none references ground truth.
- [ ] The step is committed and tagged (`g0` to `g8`), and the SDD or specification is updated if a contract changed.

**5.2 Rough timeline**

These are estimates for planning, not commitments. They assume Cursor writes most boilerplate and that you review every diff. The hours per week are an assumption; replace them with your own.

| Step | Weeks at 10 h per week | Weeks at 20 h per week |
| --- | --- | --- |
| G0 Foundation | 1 | 1 |
| G1 Generator, phase 1 | 2 | 1 |
| G2 Stream 1 | 2 | 1 |
| G3 Shared analysis | 2 | 1 |
| G4 Evaluation v1 (first demonstrable version) | 2 | 1 |
| G5 Stream 2 foundation | 3 | 2 |
| G6 Stream 2 adaptation | 3 | 2 |
| G7 Remaining variations and metrics | 3 | 2 |
| G8 Freeze, test run, write-up | 2 | 1 |
| **Total** | **about 20** | **about 12** |

The first demonstrable version (Stream 1, generator, ground truth and a metrics report) arrives after G4, roughly weeks 8 to 9 at 10 hours per week. If time runs short, stop after G6 plus the SV01 to SV06 categories and write that up; it still answers the research question for the most common variations.

**5.3 Acceptance criteria in the reduced scope**

| SRS criterion | Status | Covered by |
| --- | --- | --- |
| AC-01, AC-02 Upload, originals unchanged | Kept, as CLI registration | G0 |
| AC-03, AC-04 Both streams process the input independently | Kept | G2, G5 |
| AC-05, AC-06, AC-07 Parser selection, schema variations, uncertain mappings | Kept | G5, G6 |
| AC-08 Errors and provenance preserved | Kept | G2, G5, G6 |
| AC-09, AC-12 Findings, correlation, reconstruction per stream | Kept, with shared code | G3 |
| AC-10, AC-11 ML and LLM analysis | Deferred to stretch goals |  |
| AC-13 Timeline and graph | Reduced to a sorted table in the report; graph deferred | G3 |
| AC-14 Separate report per stream | Kept | G3, G5 |
| AC-15 Streams cannot reach each other's outputs | Kept, enforced by tests | G0 onward |
| AC-16, AC-17, AC-18 Common ground truth, metrics, failures reported | Kept | G4, G7, G8 |
| AC-19, AC-20 No silent merging; automated independence tests | Kept | G0 onward |
