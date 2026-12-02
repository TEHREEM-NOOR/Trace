# TRACE Benchmark (TSVD) and Evaluation Specification

Dec 2, 2026 · @IQBAL's Shaheen

## 1. Purpose, hypotheses and experiment design

The TRACE Schema Variation Dataset (TSVD) tests one claim: when log schemas change, parser-aware processing recovers more correct events than fixed-rule processing, without admitting wrong ones. It also measures where Stream 2 is no better, or worse.

**1.1 Hypotheses**

| ID | Hypothesis | Measured on |
| --- | --- | --- |
| H1 | On valid variations (SV02 to SV05, SV07 to SV10), Stream 2 has higher field-extraction accuracy and record coverage than Stream 1 | Variation categories separately |
| H2 | On invalid or unknown inputs (SV06, SV11 to SV13, SV15), Stream 2 has no higher silent omission rate and no higher wrong-mapping rate than Stream 1 | Same |
| H3 | Higher extraction accuracy leads to higher detection recall and more complete incident reconstruction | Downstream metrics |
| H4 | Stream 2 costs more processing time per record than Stream 1 | Performance metrics |
| H5 | On the original schema (SV01) the two streams perform the same; any gap there is overhead or false adaptation | SV01 |

A result that contradicts a hypothesis is reported as a finding, not removed.

**1.2 Experimental conditions**

| Condition | Description | Role |
| --- | --- | --- |
| A | Stream 1, strict: exact field names | Baseline |
| B | Stream 1, static alias table written by hand | Fairer baseline |
| C | Stream 2, `review_policy: conservative` | Main subject |
| D | Stream 2, `oracle`: every `needs_review` mapping approved if correct | Ablation: upper bound with perfect review |

Primary comparisons are C against A and C against B. Condition D shows how much of Stream 2's gain depends on human review.

**1.3 Controls**

- Identical input files and identical `analysis_config.yaml` for every condition.
- Ground truth stays outside every stream's reach.
- Mapping thresholds and the synonym dictionary are fixed from the development and validation partitions before the test partition is run once.
- The test partition has 5 base datasets, each generated with its own seed, so results show variation across datasets, not one lucky draw.

## 2. Canonical schema and base datasets

The benchmark starts from synthetic authentication records generated in an **original source schema** that is deliberately not the canonical one. Normalization therefore always involves a real mapping, and Stream 1 cannot pass by accident.

**2.1 Original source schema (`auth_app_v1`) and its canonical mapping**

| Source field | Canonical field | Type | Required | Rule |
| --- | --- | --- | --- | --- |
| `ts` | `timestamp` | ISO 8601, UTC, `Z` suffix | yes | Normalized to UTC; original kept |
| `user` | `username` | string | yes for login and sudo | Case preserved |
| `src_ip` | `source_ip` | IPv4 or IPv6 | yes for login events | Must validate as an IP |
| `action` | `event_type` | enum | yes | `LOGIN_FAILED` to `login_failure`, `LOGIN_OK` to `login_success`, `SUDO` to `sudo_command`, `CONN` to `connection` |
| `host` | `host` | string | no |  |
| `rec_id` | not canonical | string | no | Used only by the generator to align ground truth |

The canonical schema is the one in the SDD, section 6.1. Fields that cannot be filled stay null with a field status.

**2.2 Original file formats**

| Format | Example record |
| --- | --- |
| NDJSON | one JSON object per line with the six fields above |
| JSON array | the same objects inside one array |
| CSV | header `ts,user,src_ip,action,host,rec_id` |
| Linux auth text | `Dec  2 11:30:01 web01 sshd[412]: Failed password for admin from 10.0.0.5 port 4012 ssh2` |

Linux auth text has no field names, so only the timestamp, malformed and truncated variations apply to it (SV07, SV11, SV13). Field-name categories apply to JSON, NDJSON and CSV.

**2.3 Synthetic scenarios inside each base dataset**

| Scenario | Content | Relevant rule |
| --- | --- | --- |
| Benign activity | Normal logins at ordinary hours by several users | none (negative cases) |
| Brute force | At least 5 failures from one IP inside 10 minutes | DET-01 |
| Success after failures | At least 3 failures then a success, same user and IP | DET-02 |
| Password spraying | At least 4 distinct users from one IP inside 10 minutes | DET-03 |
| Privileged follow-up | `sudo_command` by the user who just logged in, same host, within 30 minutes | Reconstruction |
| Near-miss | Activity just below each threshold | False-positive control |

**2.4 Base dataset sizes**

Plan for about 1,000 events per base dataset. Each partition (section 5) contains several independently generated base datasets, each with its own users, IP pool, hosts and time range, so partitions share no records or entities.

**2.5 Public data (phase 3 only)**

One public sample, for example LogHub OpenSSH, tests format detection and extraction. It has no incident ground truth, so it is excluded from detection and reconstruction metrics. Record its source, license, download date and any preprocessing in the manifest.

## 3. Variation catalog and transformation rules

Every variation is a deterministic function of an original file and a seed. Each row says exactly what the generator changes and what the ground truth then expects.

| ID | Transformation (exact rule) | Formats | Expected outcome |
| --- | --- | --- | --- |
| SV01 | No change | All | Every field extracted; all records become events |
| SV02-A | Rename fields using the common-name pool P1: `user` to `account`, `uname`, `login`; `src_ip` to `origin`, `client_ip`, `remote_addr`; `action` to `event`, `activity`; `ts` to `time`, `datetime`, `@timestamp`; `host` to `hostname`, `node` | JSON, NDJSON, CSV | Canonical values identical to SV01 |
| SV02-B | Rename using the held-out pool P2, absent from the dev dictionary: `subject`, `principal`, `peer`, `from_addr`, `event_time`, `machine` | Same | Canonical values identical to SV01 |
| SV02-C | Ambiguous: rename `src_ip` to `addr` and add a decoy field `dst_ip` holding IPs | Same | Mapping must be flagged `ambiguous`; no confident auto-mapping |
| SV03 | Shuffle column order with a seeded permutation; header kept | CSV | Values identical to SV01. Condition A reads by position, B by header name |
| SV04 | Add 1 to 3 extra fields (`session_id`, `geo_country`, `user_agent`) to every record | JSON, NDJSON, CSV | Canonical values identical; extras kept as unmapped fields |
| SV05 | Remove `host` from a seeded 30 percent of records (key absent, or empty CSV cell) | Same | Events valid; `host` null with status `missing` |
| SV06 | Remove `user`, `src_ip` or `ts` from a seeded 10 percent of login records | Same | Those records fail with `MISSING_REQUIRED`; no event is built |
| SV07 | Rewrite `ts` as one representation per file: R1 epoch seconds, R2 epoch milliseconds, R3 `YYYY-MM-DD HH:MM:SS` with no zone, R4 ISO 8601 with offset, R5 RFC 2822, R6 `DD/MM/YYYY HH:MM:SS` with no zone | All | UTC timestamp equals SV01. R3 and R6 assume UTC and carry status `assumed_timezone` |
| SV08 | (a) Encode `src_ip` as a decimal integer; (b) replace `action` with numeric codes 1, 2, 3 | JSON, NDJSON, CSV | (a) Converted to dotted IP; (b) fails with `INVALID_TYPE`, since the code table is unknown |
| SV09 | Add a nested object `meta` with a session and client sub-object; canonical fields stay top-level | JSON, NDJSON | Canonical values identical; nested data preserved untouched |
| SV10 | Move fields into nested objects: `event.time`, `event.action`, `actor.user`, `actor.ip`, with `host` top-level | JSON, NDJSON | Canonical values identical to SV01, found through nested paths |
| SV11 | Corrupt a seeded 5 percent of NDJSON lines (missing brace, bad quote, trailing comma, invalid UTF-8). For a JSON array, corrupt one place | JSON, NDJSON | Corrupt lines fail with `MALFORMED`, the rest parse. A corrupt array fails as a file, reported, never silent |
| SV12 | Corrupt a seeded 5 percent of CSV rows (too few or too many fields, unbalanced quote) | CSV | Those rows fail with `MALFORMED`; the rest parse |
| SV13 | Cut the file at 90 percent of its bytes, and truncate a seeded 5 percent of lines mid-line | All | An event only if every required field is intact and valid; otherwise `TRUNCATED` |
| SV14 | Fixed combinations: SV02-A+SV05+SV07, SV10+SV04+SV07, SV03+SV02-A+SV12, SV02-B+SV06+SV11, SV09+SV05+SV08a, SV10+SV13 | As applicable | The composition of the individual expected outcomes |
| SV15 | Unsupported or unknown input: an XML event file, a binary file, a file with unrelated columns `a,b,c`, and a generic file that fits several sources | Other | Every record fails with `UNSUPPORTED_FORMAT` or `AMBIGUOUS_SOURCE`; zero events are fabricated |

**Rules for all variations**

- Original files are never edited; each variant is a new file with a manifest entry pointing to its original.
- Variations distinguish equivalents (SV02-A, SV02-B), unfamiliar but valid fields (SV04, SV09), missing optional data (SV05), missing required data (SV06), ambiguity (SV02-C, SV15) and invalid input (SV11 to SV13).
- SV02-B and SV02-C exist only to expose overfitting to the development dictionary. The P2 pool is used in the test partition only.
- Where a timestamp has no year (syslog format), both streams receive the same `assumed_year` from the run configuration.

## 4. Generator, manifests and ground-truth format

The generator (`tools/dataset_generator`) is a separate program. It builds base datasets from a seed, applies each variation, and writes inputs, manifests and ground truth. Ground truth is computed from the base truth and the variation rule, never inferred from either stream's output.

**4.1 Layout**

```text
datasets/tsvd/
  inputs/{dev,validation,test}/        opaque file names only, e.g. f0007.ndjson
  inputs_manifest.json                 stream-safe: file_id, path, size, sha256
  ground_truth/{dev,validation,test}/
    f0007.records.jsonl                one line per input record
    f0007.file.json                    file-level expectations
    incidents.json                     expected findings and incidents per base dataset
  truth_manifest.json                  evaluation only: variation, seed, origin, partition
  originals/                           untouched SV01 files and base truth
  generator_config.yaml                versions, seeds, pools P1 and P2
```

**4.2 Leak prevention**

- File names are opaque (`f0007.ndjson`). A name such as `renamed_fields` would let a stream cheat.
- Streams receive only `inputs_manifest.json`. Variation labels, partitions and expected formats appear only in `truth_manifest.json`.
- A separation test fails if any stream package reads `ground_truth/` or `truth_manifest.json`.

**4.3 Record locator**

The locator is the 1-based line number in the file (for CSV the header is line 1). For a JSON array it is the 0-based array index. Evaluation aligns outputs to ground truth with `(file_id, locator)`.

**4.4 Ground-truth record (one line of `*.records.jsonl`)**

```json
{"file_id": "f0007", "locator": 17, "orig_rec_id": "b03-000412",
 "expected_status": "event",
 "expected_event": {"timestamp": "2026-03-02T09:14:07Z", "username": "admin",
   "source_ip": "10.0.0.5", "event_type": "login_failure", "host": null},
 "expected_field_status": {"host": "missing"},
 "expected_failure_code": null,
 "expected_mapping": {"account": "username", "origin": "source_ip"},
 "mapping_class": "equivalent",
 "scenario_labels": ["brute_force:b03-bf-02"]}
```

For a failure, `expected_status` is `failure`, `expected_event` is null and `expected_failure_code` holds the reason code. Failures never carry invented canonical values.

**4.5 File-level ground truth (`*.file.json`)**

| Key | Meaning |
| --- | --- |
| `format` | `ndjson`, `json_array`, `csv`, `linux_auth`, `unsupported` |
| `source_type` | Expected log source, or `unknown` or `ambiguous` |
| `schema_class` | `known`, `known_source_unknown_schema`, `unknown` |
| `expected_parser` | Parser ID that should be selected, or null when none should be |
| `file_status` | `parsed`, `partial`, `failed` |
| `mapping_table` | Observed field to canonical field, with `mapping_class` per entry |

**4.6 Incident ground truth (`incidents.json`)**

Per base dataset: the expected findings as `(rule_id, [orig_rec_id])` and the expected incidents as ordered lists of `orig_rec_id` with their stages. Because it refers to original record IDs, the same truth applies to every variant of that base dataset, and evaluation translates through `(file_id, locator)`.

**4.7 Generator requirements**

- Same seed and config produce byte-identical output; tests check this with hashes.
- Originals are never modified and every variant points to its original in the manifest.
- Generated datasets are validated: every locator in truth exists, record counts match, no truth line is missing.
- Generator version, config hash and seeds are written into the truth manifest.

## 5. Development, validation and test split

The unit of partitioning is the **base dataset**, never a file or a variant. All variants of one base dataset stay in one partition, so a variant of a development record can never appear in the test set.

| Partition | Base datasets | Rename pools | Purpose | Allowed use |
| --- | --- | --- | --- | --- |
| Development | 4 | P1 | Build parsers, write the synonym dictionary and alias table, golden unit tests | Any number of runs |
| Validation | 3 | P1 | Tune mapping thresholds and review policy, catch regressions | Any number of runs; tuning stops when thresholds are frozen |
| Test | 5 | P1 and P2 | Final comparison | Run once per frozen configuration |

The five test base datasets double as the five replicates behind the statistics in section 7.

**Entity disjointness.** Each base dataset has its own users, IP ranges, hosts and time window, so no entity, and no record, appears in two partitions.

**Equal knowledge for both streams.** Stream 2's synonym dictionary and Condition B's alias table are both built from the development partition only. Stream 1's fixed configuration targets the original schema `auth_app_v1`. Neither stream sees validation or test content during construction.

**Freeze protocol**

1. Finish development and tune on validation.
2. Commit the code, dictionary, thresholds and `analysis_config.yaml`, and tag the commit `freeze-v1`.
3. Record the tag and the config hashes in `eval_runs`.
4. Run the test partition once.
5. If anything must change afterwards, generate a **new** test partition with new seeds and report the change as a deviation. Never retune on the test results already seen.

## 6. Output matching and metric definitions

Every metric is computed per stream, per variation category and per partition. No composite score is reported.

**6.1 Alignment of outputs to ground truth**

For each ground-truth record `(file_id, locator)`, evaluation looks up the stream's output at the same key and assigns one outcome:

| Ground truth expects | Stream output | Outcome |
| --- | --- | --- |
| Event | Event | `matched` (fields graded separately) |
| Event | Failure | `missed` |
| Event | Nothing | `silent_omission` |
| Failure | Failure | `correct_failure` (code graded separately) |
| Failure | Event | `fabricated_event` |
| Failure | Nothing | `silent_omission` |
| Nothing at that key | Event | `spurious` |

Two events at one key count once, and the duplicate is reported. A field is correct when it equals the expected value exactly; timestamps compare as UTC to the second, and an expected null requires null.

**6.2 Parsing and schema metrics**

| Metric | Definition |
| --- | --- |
| Format detection accuracy | Files whose detected format equals `format`, divided by files |
| Source identification accuracy | Files whose identified source equals `source_type`, divided by files. Stream 1 is credited with the source its selected parser implies |
| Parser selection accuracy | Files whose selected parser equals `expected_parser` (no parser selected counts as correct when none is expected), divided by files |
| Schema class accuracy | Stream 2 only: files with the correct `schema_class`, divided by files |
| Mapping precision | Correct applied mappings divided by applied mappings |
| Mapping recall | Correct applied mappings divided by expected `equivalent` mappings |
| Mapping F1 | Harmonic mean of the two |
| Wrong-mapping rate | Incorrect applied mappings divided by applied mappings |
| Ambiguity handling | Expected `ambiguous` mappings that were **not** auto-applied, divided by expected ambiguous mappings |
| Review burden | Stream 2 only: mappings with status `needs_review`, per file |

For Stream 1, an applied mapping is any field its fixed configuration actually read.

**6.3 Extraction metrics**

| Metric | Definition |
| --- | --- |
| Record coverage | Expected-event records outcome `matched`, divided by expected-event records |
| Field extraction accuracy | Correct fields divided by expected non-null fields in `matched` records |
| Exact-event accuracy | `matched` records with every field correct, divided by expected-event records |
| Event precision | `matched` records with every field correct, divided by events produced |
| Fabricated-event rate | `fabricated_event` records divided by expected-failure records |
| Silent omission rate | `silent_omission` records divided by all records |
| Invalid-record detection | `correct_failure` plus failures with a wrong code, divided by expected-failure records |
| Failure-code accuracy | Failures with the expected code, divided by failures on expected-failure records |

**6.4 Detection, reconstruction and traceability**

A stream finding matches a ground-truth finding when the rule ID is equal and the Jaccard overlap of their original record IDs is at least 0.5. A stream incident matches a ground-truth incident on the same overlap threshold, using the best match.

| Metric | Definition |
| --- | --- |
| Detection precision, recall, F1 | Matched findings against reported findings and against expected findings |
| False-positive rate | Near-miss scenarios that produced a finding, divided by near-miss scenarios |
| False-negative rate | Expected findings with no match, divided by expected findings |
| Correlation correctness | Pair precision and recall: event pairs linked by the stream against pairs inside the same expected incident |
| Reconstruction completeness | For each expected incident, the share of its records present in the best-matching stream incident; averaged |
| Event ordering accuracy | Share of record pairs inside matched incidents placed in the correct order |
| Incident F1 | Precision and recall of incident matches |
| Evidence traceability | Findings whose every supporting event resolves to a valid original record, divided by findings |

**6.5 Performance metrics**

Wall-clock time per stage, records per second, peak memory (`tracemalloc` or `psutil`), and for Stream 2 the combined time of inspection, identification, selection and adaptation. Report the median across replicates and record the machine specification. Time is measured with the same dataset and the same number of runs for each condition.

## 7. Experiment protocol and threats to validity

**7.1 Protocol**

1. Generate all partitions with recorded seeds and validate the generator output.
2. Develop parsers, the synonym dictionary and the alias table against the development partition.
3. Tune Stream 2 thresholds and the review policy on the validation partition.
4. Freeze and tag (section 5).
5. Run conditions A, B, C and D once on the test partition for correctness metrics. Repeat each run 5 times for timing only.
6. Evaluate and generate the comparison report, with measured results in one part and interpretation in another.
7. Write an error analysis: every case where Condition C is worse than A or B, and every wrong mapping that was applied.

**7.2 Statistics**

The five test base datasets are the replicates. For each metric and category, report the mean, the minimum and maximum, and a 95 percent bootstrap interval over base datasets (10,000 resamples). Compare conditions by paired differences per base dataset. With five replicates, do not claim statistical significance; report effect sizes and per-dataset deltas, and state that the sample is small.

**7.3 What counts as a negative result**

- Condition C does not beat Condition B on SV02-A, meaning the adaptive logic adds nothing over a simple alias list.
- Condition C applies wrong mappings on SV02-C, or fabricates events on SV15.
- Condition C is worse than A on SV01 because of false adaptation.
- Higher extraction accuracy does not carry through to detection recall (H3).

Each is reported as a finding with its cause.

**7.4 Threats to validity**

| Threat | Mitigation | Remaining limit |
| --- | --- | --- |
| Synthetic data may not reflect real logs | Add one public sample in phase 3 for format and extraction checks | Detection and reconstruction results hold only for the synthetic scenarios |
| The same author builds the baseline and the subject | Condition B, written from the same development knowledge; baseline config frozen and committed before the test run | Author bias cannot be fully removed |
| Stream 2 overfits the author's own variations | Held-out pool P2 and SV02-C used in the test partition only; freeze protocol | Variations still come from one author's imagination |
| Only five replicates | Bootstrap intervals, no significance claims | Wide intervals on small categories |
| Errors in ground truth | Generator validation, plus manual review of 50 random records per category | Residual errors possible |
| Errors in the metric code | Hand-computed unit tests for every metric |  |
| Shared analysis code hides differences | Identical `analysis_config.yaml`; differences in findings can only come from events | Reconstruction depends on assumptions in section 8 of the SDD |
| Review policy affects Stream 2 results | Conditions C and D reported separately | Real analysts may behave differently |
| Timing depends on the machine | Record hardware and software, report medians of 5 runs | Not comparable across machines |
