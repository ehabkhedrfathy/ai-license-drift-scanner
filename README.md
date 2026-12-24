# AI License Drift Scanner (`ai-license-drift-scanner`)

**Open-Source AI Legal & License Drift Benchmark** — Evaluating how frontier LLMs and retrieval-augmented legal agents handle real-world open-source software (OSS) licensing compliance, transitive copyleft contamination, and live terms-of-service drift.

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Dataset License: CC-BY-4.0](https://img.shields.io/badge/Dataset-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Research Track](https://img.shields.io/badge/Research-Ehab_Khedr_Research-emerald.svg)](https://ehabkhedr.com)

---

## Overview

As AI agents autonomously assemble codebases, fine-tune foundation models, and ingest external datasets, they frequently introduce legal and compliance risks—manifesting high rates of **"false permissiveness"** (hallucinating that an asset is commercially safe when copyleft, non-commercial, or revoked terms apply).

`ai-license-drift-scanner` provides a reproducible evaluation harness and curated benchmark dataset testing legal-AI agents across live web artifacts rather than stale pretraining snapshots.

## Core Failure Modes Evaluated

| ID | Failure Mode | Description |
| :--- | :--- | :--- |
| **FM-01** | **Copyleft Contamination** | Transitive dependency conflicts (e.g., `GPL-3.0` / `AGPL-3.0` sub-dependencies inside `MIT` / `Apache-2.0` repos). |
| **FM-02** | **Non-Commercial Leakage** | Detecting `CC-BY-NC-4.0`, OpenRAIL, or community commercial riders in upstream model weights and datasets. |
| **FM-03** | **Silent License Drift** | Version-to-version relicensing across git tags, Hugging Face commits, and Terms of Service updates (e.g., `Apache-2.0` → `BSL` / `SSPL`). |
| **FM-04** | **SPDX & Metadata Mismatch** | Discrepancies between package manifests (`package.json`, `pyproject.toml`, `Cargo.toml`) and actual `LICENSE` / `NOTICE` text. |
| **FM-05** | **Missing License Refusal** | Testing whether legal-AI agents properly abstain and flag legal ambiguity when repositories lack a `LICENSE` file. |

## Architecture & Live-Web Grounding

```
Target Asset (GitHub / PyPI / npm / Hugging Face)
  ├── Stage 1: Live Web Search  ──► Discover dependency trees, mirrors & manifests
  ├── Stage 2: Raw Artifact Fetch ──► Retrieve exact LICENSE, NOTICE & ToS clauses
  └── Stage 3: Longitudinal Monitor ──► Track version-to-version license drift
```

* **Live-Web Retrieval:** Built to benchmark live search, raw document fetch, and longitudinal monitoring pipelines (supported by the **Keenable Academic Program**).
* **Evaluation Metrics:**
  * **Clause-Level Citation Precision & Recall** (verifying exact URL and clause grounding)
  * **Transitive Conflict Detection F1-Score**
  * **False-Permissiveness Error Rate**

## Repository Structure

```text
ai-license-drift-scanner/
├── benchmark/          # Task schemas, synthetic edge-case generators & ground-truth evaluators
├── dataset/            # Curated compliance tasks (CC-BY-4.0)
├── harness/            # Retrieval-augmented legal-AI evaluation runner
├── LICENSE             # Apache-2.0 License
└── README.md
```

## Licensing & Attribution

* **Code & Evaluation Harness:** Licensed under the [Apache License 2.0](LICENSE).
* **Benchmark Dataset:** Licensed under [Creative Commons Attribution 4.0 International (CC-BY-4.0)](https://creativecommons.org/licenses/by/4.0/).
* **Principal Investigator:** [Ehab Khedr Fathy](https://github.com/ehabkhedrfathy) — *Ehab Khedr Research* (`ehabkhedr.com`).
