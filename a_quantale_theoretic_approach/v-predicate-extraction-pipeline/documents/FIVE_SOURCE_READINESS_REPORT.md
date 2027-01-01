# Five-Source Ingestion Readiness Report (Issue #116)

- **Contract Version**: `v-predicate/1`
- **Readiness Schema Version**: `readiness-report/1`
- **Parent / Issue Scope**: Issue `#116` (`[Ingestion 5/5] Run the full-scale five-source readiness evaluation`, Parent `#111`)
- **Integration Readiness Verdict**: **READY FOR DOWNSTREAM PATHMAP INTEGRATION** (`mode: full_scale_production`, `integration_ready: true` across identical unbounded five-source `Run 1 == Run 2`)

---

## 1. Executive Summary

This report documents the empirical readiness evaluation of the five canonical knowledge adapters (`wordnet`, `gene_ontology`, `chebi`, `openmath`, `conceptnet`) operating strictly on the storage-neutral canonical handoff (`canonical_records.jsonl`, `V_CASL_Facts.metta`, `V_PropertyWorldKB.metta`, `quality_report.json`, and `run_manifest.json`) prior to PathMap integration (`0` edits to `prototype/pathmap-kb*`).

Both an offline five-source baseline (`mode: fixture_baseline`, `integration_ready: false`) and a complete, identical unbounded five-source live repeat (`Run 1 == Run 2`, `2,483,086` canonical facts per run across all five pinned production snapshots) ran cleanly end-to-end and passed every contract, pinning, determinism, provenance, reference-integrity, and domain/cross-perspective gate:

1. **Concrete Five-Source Snapshot Pinning ([pinned_sources.json](../benchmarks/pinned_sources.json))**: All five sources—including `gene_ontology` (`releases/2026-11-30`) and `chebi` (`chebi/258`, Dec 17 build)—are pinned concretely by upstream `source_uri`, exact `version`, `license`, and 64-character SHA-256 digest (`pin_status: MATCHED`, `pin_mismatch_detected: false` on both Run 1 and Run 2), with zero rolling-release bypasses and zero silent fixture fallback on `download=True`.
2. **Deterministic Full-Scale Repeat (`Run 1 == Run 2`)**: Executing the exact same unbounded five-source configuration (`download=True`, `sources=all`, `wordnet_full_traversal=True`, `limit_per_source=None`, `conceptnet_limit=None`, concrete pins enforced) twice to completion produced **bit-for-bit identical SHA-256 checksums** across all four canonical artifacts (`canonical_records.jsonl`, `V_CASL_Facts.metta`, `V_PropertyWorldKB.metta`, and `quality_report.json`) at `2,483,086` accepted facts per run (`2,625,991,433` bytes total per run).
3. **Full Provenance & Zero Unresolved References**: Both runs passed `audit_snapshot` (`error_count: 0`, `status: PASSED`) with `accepted_facts == 2,483,086`, `rejected_facts == 0`, `duplicates_deduplicated == 1`, `duplicate_conflicts == 0`, `unresolved_references == 0`, `stale_sources_count == 0`, and `missing_or_invalid_records == 0`.
4. **Domain & Cross-Perspective Semantics**: All `13/13` probes in `DEFAULT_FIVE_SOURCE_PROBES` (Mathematics, Biology including `structural_composition->spatial_context`, Chemistry, and Commonsense) passed (`all_passed: true`), alongside `37,903` strict cross-perspective mappings (`4,083` `structural_composition->spatial_context`, `23,758` `behavioral_process->spatial_context`, `10,062` `functional_use->spatial_context`).
5. **CLI Preservation & Full-Data Workflow Readiness**: Ordinary `ingest_cli.py` execution preserves `--output-dir` default `kb/generated`, while `--evaluate-readiness` isolates its default workspace to an ephemeral system temporary directory. Ordinary CI ([ci_cd_pipeline.yml](../../../.github/workflows/ci_cd_pipeline.yml)) stays fast, offline, and synchronized 1-to-1 with local `.git/hooks/pre-push`, while full-data runs live in [full_scale_ingestion_readiness.yml](../../../.github/workflows/full_scale_ingestion_readiness.yml) (`timeout-minutes: 330`, verifying and uploading both `run_1` and `run_2` manifests and quality reports).

---

## 2. Committed Machine-Readable Evidence (`readiness_evidence/`)

All lightweight machine-readable evidence files from the identical full five-source repeat (`readiness-run-1-e9598fca` and `readiness-run-2-e9598fca`, without multi-gigabyte canonical outputs) are published under [`readiness_evidence/`](./readiness_evidence):

| Artifact | Purpose | Link |
| :--- | :--- | :--- |
| **Readiness Report JSON** | Top-level `readiness-report/1` verdict (`mode: full_scale_production`, `integration_ready: true`, scope gates, Run 1/2 determinism SHA-256 table, pins, 13 probes) | [readiness_report.json](./readiness_evidence/readiness_report.json) |
| **Run 1 Manifest** | Complete source lineage (`wordnet`, `gene_ontology`, `chebi`, `openmath`, `conceptnet`), per-source counts, and output file SHA-256s for `readiness-run-1-e9598fca` | [run_1_run_manifest.json](./readiness_evidence/run_1_run_manifest.json) |
| **Run 2 Manifest** | Complete source lineage, per-source counts, and matching output file SHA-256s for `readiness-run-2-e9598fca` | [run_2_run_manifest.json](./readiness_evidence/run_2_run_manifest.json) |
| **Run 1 Quality Report** | `quality-report/1` audit summary, provenance coverage, perspective distribution, cross-perspective pairs, truth-value bounds, and bounded predicate-head counts for Run 1 | [run_1_quality_report.json](./readiness_evidence/run_1_quality_report.json) |
| **Run 2 Quality Report** | `quality-report/1` report for Run 2 (bit-for-bit SHA-256 identical to Run 1) | [run_2_quality_report.json](./readiness_evidence/run_2_quality_report.json) |

---

## 3. Concrete Pinned Source Snapshots ([pinned_sources.json](../benchmarks/pinned_sources.json))

### 3.1 Production Snapshot Pins (Enforced Across Both Run 1 & Run 2)

| Source | Concrete Version | License | Archive Bytes | Accepted Facts | Pinned Production SHA-256 (`status: MATCHED`) |
| :--- | :--- | :--- | ---: | ---: | :--- |
| `wordnet` | `3.0` | `WordNet-3.0` | `10,775,600` | `689,435` | `cbda5ea6eef7f36a97a43d4a75f85e07fccbb4f23657d27b4ccbc93e2646ab59` |
| `gene_ontology` | `releases/2026-11-30` | `CC-BY-4.0` | `36,452,764` | `148,965` | `5fcf9436e68ab1e3056a7e023b35da11c07f982f33cfd2c9c8ed60dd338e576b` |
| `chebi` | `chebi/258` | `CC-BY-4.0` | `55,513,750` | `1,285,894` | `ee66a5e6d0ea3b183a477e062e7de7d6f598e1cc2848751385f956af739a9024` |
| `openmath` | `2.0` | `OpenMath-2.0` | `16,459` | `80` | `ca83cbb31291be094651a78122a302db38e0c37f9c1b93cd174ef3581f11357b` |
| `conceptnet` | `5.7.0` | `CC-BY-SA-4.0` | `497,963,447` | `358,712` | `accd65fe94038584295574ddc26e1500c1919c8c4532bf771811cafd0948af7e` |

### 3.2 Bundled Offline Fixture Pins

| Source | Fixture Path | Fixture Version | Byte Size | Accepted Facts | Verified Fixture SHA-256 |
| :--- | :--- | :--- | ---: | ---: | :--- |
| `wordnet` | `fixtures/wordnet_sub.json` | `3.0` | `1,302` | `94` | `8061bde953b3f189bdac2c09c29754ed546f90bb984d4c14cf47425af4c1a30c` |
| `gene_ontology` | `fixtures/bioenergetics_sub_go.obo` | `releases/2026-11-01` | `2,266` | `20` | `1468518799d4bf81ee4f94de13a4ec82d0df1ee2d3b1732dd6c1bc8aee69784a` |
| `chebi` | `fixtures/phenol_sub_chebi.obo` | `releases/2026-11-01` | `2,029` | `43` | `f8c39b6dc3ed872f2c15909128a778b3c8f39e34ef59418ec1757047508fb89b` |
| `openmath` | `fixtures/group_theory_sub_openmath.ocd` | `2.0` | `4,071` | `58` | `950c3499c89de315681316977dac71da2d2662224c743b61e4a8d280be268e1e` |
| `conceptnet` | `fixtures/conceptnet_sub.json` | `5.7.0` | `2,671` | `15` | `0dc24334d2e936f779272309e5f99bd29f8c0b231cb37333d041d0b28def718a` |

---

## 4. Full Unbounded Five-Source Repeat & Baseline Telemetry

### 4.1 Identical Full Unbounded Five-Source Repeat (`Run 1 == Run 2`, `2,483,086` Facts/Run)

Executed end-to-end via `ingest_cli.py --evaluate-readiness --sources all --download --full-wordnet` (`download=True`, `sources=all`, `wordnet_full_traversal=True`, `limit_per_source=None`, `conceptnet_limit=None`, concrete pins enforced, all `13` probes evaluated; total wall-clock duration across both isolated subprocess runs + both `audit_snapshot` passes + `13` domain probes: **`38m11s`**, vs up to `~3.2 hours` observed prior to lazy-JSON / warm-cache IO):

| Metric | Run 1 (`readiness-run-1-e9598fca`) | Run 2 (`readiness-run-2-e9598fca`) | Determinism / Audit Status |
| :--- | ---: | ---: | :--- |
| **Classification (`mode` / `integration_ready`)** | `full_scale_production` / `true` | `full_scale_production` / `true` | **PASSED** (`pin_mismatch_detected: false`) |
| **Ingest Elapsed Time** | `667.2803s` (`11.12 min`) | `619.6441s` (`10.33 min`) | Total end-to-end w/ both audits & probes: `38m11s` |
| **Peak RSS (`VmHWM`)** | `471,156 KiB` (`460.11 MiB`) | `471,668 KiB` (`460.61 MiB`) | Bounded $O(1)$ working set (`< 475 MiB`) |
| **`wordnet` (`3.0` full)** | `689,436` raw -> `689,435` JSONL (`83,491` CASL / `605,944` PW) | `689,436` raw -> `689,435` JSONL (`83,491` CASL / `605,944` PW) | Identical (`1` duplicate deduplicated) |
| **`gene_ontology` (`releases/2026-11-30`)** | `148,965` raw -> `148,965` JSONL (`73,159` CASL / `75,806` PW) | `148,965` raw -> `148,965` JSONL (`73,159` CASL / `75,806` PW) | Identical |
| **`chebi` (`chebi/258`)** | `1,285,894` raw -> `1,285,894` JSONL (`410,062` CASL / `875,832` PW) | `1,285,894` raw -> `1,285,894` JSONL (`410,062` CASL / `875,832` PW) | Identical |
| **`openmath` (`2.0`)** | `80` raw -> `80` JSONL (`15` CASL / `65` PW) | `80` raw -> `80` JSONL (`15` CASL / `65` PW) | Identical |
| **`conceptnet` (`5.7.0` full unbounded)** | `358,712` raw -> `358,712` JSONL (`350,279` CASL / `8,433` PW) | `358,712` raw -> `358,712` JSONL (`350,279` CASL / `8,433` PW) | Identical |
| **Total Canonical Facts** | **`2,483,086`** (`917,006` CASL / `1,566,080` PW) | **`2,483,086`** (`917,006` CASL / `1,566,080` PW) | **`0` rejected / `0` conflicts / `0` unresolved** |
| **`canonical_records.jsonl` (`1,480,162,676` B)** | `0d994ab4e66147e9dd9249d7c9f6fe34f3748ce0be9979835f3dfc67f948e375` | `0d994ab4e66147e9dd9249d7c9f6fe34f3748ce0be9979835f3dfc67f948e375` | **EXACT SHA-256 MATCH** |
| **`V_CASL_Facts.metta` (`404,981,005` B)** | `c43bf0a2046e104060260ad80363fd317ae1de197f55780099ee0ed357aeb9e2` | `c43bf0a2046e104060260ad80363fd317ae1de197f55780099ee0ed357aeb9e2` | **EXACT SHA-256 MATCH** |
| **`V_PropertyWorldKB.metta` (`740,832,446` B)** | `43ee8dcbd7548300db430a9f851e9e897654cb09b67c44089563e762d87645ba` | `43ee8dcbd7548300db430a9f851e9e897654cb09b67c44089563e762d87645ba` | **EXACT SHA-256 MATCH** |
| **`quality_report.json` (`8,233` B)** | `be223ec303758226fe7055c58df4f4d1224df4a364bbec512441a821bff948e5` | `be223ec303758226fe7055c58df4f4d1224df4a364bbec512441a821bff948e5` | **EXACT SHA-256 MATCH** |
| **`run_manifest.json` (`7,073` B)** | Published (`PASSED`, `error_count: 0`) | Published (`PASSED`, `error_count: 0`) | Committed in `readiness_evidence/` |
| **Total Output Size** | `2,625,991,433` B (`~2.45 GiB`) | `2,625,991,433` B (`~2.45 GiB`) | Exact byte match across all 5 files |
| **Audit & Domain Probes (`13/13`)** | `audit_snapshot`: `PASSED`; `13/13` probes passed | `audit_snapshot`: `PASSED`; `13/13` probes passed | Complete verification |

### 4.2 Offline Five-Source Readiness Baseline (`download=False`)

Executed via `ingest_cli.py --evaluate-readiness --sources all`:
- **Classification**: `status: PASSED`, `mode: fixture_baseline`, **`integration_ready: false`** (strictly non-ready because `download=False` and `wordnet_full_traversal=False`).
- **Metrics**: `0.2347s` (Run 1) / `0.2279s` (Run 2), Peak RSS `27,172 KiB` / `27,264 KiB` (`~26.6 MiB`), `230` facts (`94` WN + `20` GO + `43` ChEBI + `58` OM + `15` CN; `74` CASL / `156` PW), `232,543` output bytes, `13/13` probes passed, `7` cross-perspective pairs.

---

## 5. Representative Domain & Cross-Perspective Probes (`13/13` Passed)

Measured directly on the `2,483,086`-fact full unbounded five-source canonical output ([readiness_report.json](./readiness_evidence/readiness_report.json)) alongside the `230`-fact offline baseline:

| Domain | Source | Probe ID | Offline Match Count | Full Live Match Count | Status |
| :--- | :--- | :--- | ---: | ---: | :--- |
| **Mathematics** | `openmath` | `mathematics_openmath_group_operation` | `3` | `1` | **PASS** |
| **Mathematics** | `openmath` | `mathematics_openmath_operation_signature` | `3` | `1` | **PASS** |
| **Mathematics** | `openmath` | `mathematics_openmath_group_predicate` | `2` | `3` | **PASS** |
| **Mathematics** | `openmath` | `mathematics_openmath_group_axiom` | `5` | `5` | **PASS** |
| **Biology** | `gene_ontology` | `biology_go_atp_process` (`GO:0015986`) | `1` | `1` | **PASS** |
| **Biology** | `gene_ontology` | `biology_go_membrane_structural_property` | `1` | `1` | **PASS** |
| **Biology** | `gene_ontology` | `biology_go_cross_perspective_membrane` | `5` | `33,576` | **PASS** |
| **Chemistry** | `chebi` | `chemistry_chebi_phenol_taxonomy` | `1` | `1` | **PASS** |
| **Chemistry** | `chebi` | `chemistry_chebi_phenol_chemical_state` | `1` | `1` | **PASS** |
| **Commonsense** | `wordnet` | `commonsense_wordnet_computer_taxonomic` | `3` | `1` | **PASS** |
| **Commonsense** | `wordnet` | `commonsense_wordnet_computer_meronym` | `4` | `10` | **PASS** |
| **Commonsense** | `wordnet` | `commonsense_wordnet_generated_world_bounded` | `11` | `239,237` | **PASS** |
| **Commonsense** | `conceptnet` | `commonsense_conceptnet_predicate` | `7` | `120,142` | **PASS** |

### Cross-Perspective & Predicate Distribution (`2,483,086`-Fact Snapshot)

Measured in [run_1_quality_report.json](./readiness_evidence/run_1_quality_report.json) (`cross_perspective_count: 37,903` out of `1,061,536` `scoped_property_holds_in` records; `24` distinct predicate heads, `predicate_heads_truncated: false`):
- `behavioral_process->spatial_context`: `23,758`
- `functional_use->spatial_context`: `10,062`
- `structural_composition->spatial_context`: `4,083`
- ConceptNet full unbounded added `120,142` `has_predicate` (`capable_of: 22,677`, `causes: 16,801`, `used_for: 39,790`, `at_location: 27,797`, `part_of: 13,077`), `230,137` `has_sort`, and `8,433` `has_scoped_property` records across `7` perspectives.

---

## 6. Provenance, Reference Integrity & Documented Notes

1. **Provenance & Reference Integrity**: Both Run 1 and Run 2 passed `StreamingQualityValidator` and `audit_snapshot` cleanly (`validation.status: PASSED`, `error_count: 0`, `complete_records == 2,483,086`, `missing_or_invalid_records == 0`, `unresolved_references == 0`, `duplicate_conflicts == 0`, `truth_value_audit` bounds `strength` in `[0.1, 1.0]`, `confidence` in `[0.55, 1.0]`).
2. **PathMap Integration Out of Scope (`Issue #116`)**: Rust/C++ PathMap compilation, FFI queries, and trie benchmarks remain completely isolated under Objective 1 KR 1 (`0` bytes modified under `prototype/pathmap-kb*`).
3. **Full-Data CI Workflow Budget ([full_scale_ingestion_readiness.yml](../../../.github/workflows/full_scale_ingestion_readiness.yml))**: Uses `timeout-minutes: 330` (`5.5` hours, safely within GitHub's `360`-minute job limit) so even cold-start downloads and slower shared CI runner disk I/O (up to the previously observed `~3.2h` upper bound under `4 MB` SQLite `PRAGMA cache_size`) complete reliably, verifies both `run_1` and `run_2` outputs, and uploads `readiness_report.json`, `readiness_report.md`, `run_1_run_manifest.json`, `run_2_run_manifest.json`, `run_1_quality_report.json`, and `run_2_quality_report.json`. Scheduled weekly runs keep `--conceptnet-limit 25000` while manual `workflow_dispatch` supports full unbounded five-source execution.
4. **ConceptNet Lazy-JSON Streaming & WordNet Determinism**: Deferring `json.loads` weight parsing in [conceptnet_adapter.py](../python/ingestion/conceptnet_adapter.py) until after language/empty-URI/relation filters lowered two-run full-scale ingestion time cleanly (`667.28s` Run 1 + `619.64s` Run 2 ingest); [wordnet_adapter.py](../python/ingestion/wordnet_adapter.py) deterministically sorts NLTK `hypernyms`, `part_meronyms`, and `hyponyms` to eliminate `PYTHONHASHSEED` drift.
5. **ChEBI Lite (`chebi_lite.obo`) vs. Full `chebi.obo`**: `chebi_lite.obo` (`55.51 MB`, `1,285,894` facts) omits `relationship:` stanzas (`has_part`, `has_role`) exercised in offline fixtures (`phenol_sub_chebi.obo`) while preserving `is_a` sorts and `chemical_state` worlds.
6. **Concrete Release URLs**: `gene_ontology` and `chebi` pin concrete `version` and `production_sha256` values; when upstream `current.geneontology.org` or `ftp.ebi.ac.uk` publishes a new release, [pinned_sources.json](../benchmarks/pinned_sources.json) must be intentionally bumped and re-verified (`pin_status: MISMATCH` fails closed on unapproved drift).

---

## 7. Final Verdict

With concrete 5-source pins verified (`5/5 MATCHED`), identical unbounded 5-source `Run 1 == Run 2` SHA-256 checksums (`2,483,086` facts/run, `4/4` canonical files identical), `13/13` domain & cross-perspective probes passing (`37,903` cross-perspective pairs), committed machine-readable JSON evidence in [`readiness_evidence/`](./readiness_evidence), `timeout-minutes: 330` + dual-run artifact uploads in CI, strict `full_scale_production` / `integration_ready` gating, and `kb/generated` preserved for ordinary CLI runs, the `v-predicate/1` extraction pipeline is **READY FOR DOWNSTREAM PATHMAP INTEGRATION**.
