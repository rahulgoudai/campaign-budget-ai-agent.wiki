# Campaign Budget AI Agent — Project Wiki

This wiki documents the system architecture, debugging lessons, evaluation setup, and v2 roadmap for **campaign-budget-ai-agent**, built for **HackerRank Orchestrate (December 2026)** (Rank **#254 / 4,459**, Top 6%, **74.3 / 100** overall).

---

## 1. System Architecture

The pipeline uses a **deterministic-first** design so smaller models (**Gemini Flash-Lite** and **Gemma 4**) can process all **500 campaign requests** reliably within Gemini free-tier rate limits (**RPM, TPM, and RPD**).

    500 Campaign Requests
            │
            ├──► creative_tools.py  ──► Local Creative Cache (60 images + 28 videos)
            │
            ├──► evidence_tools.py  ──► Deterministic Python Rules (math, dates, budget caps)
            │
            ▼
    Gemini Flash-Lite Agent (tool-calling loop)
            │
            ▼
    plan_validator.py (29 pytest unit tests) ──► 500 / 500 Valid Outputs (0 fallbacks)
            │
            ▼
    2-Layer Evaluation (Python Layer-1 Checks + Gemma 4 Independent Judge)

### Core Modules
* **`evidence_tools.py`:** Handles unit economics, date cutoffs, and budget caps in plain Python so the LLM never does arithmetic or strict date filtering.
* **`creative_tools.py`:** Analyzes all **88 unique ad creatives** (60 images and 28 videos) once upfront and stores structured notes in a local cache, avoiding repeated vision model calls.
* **`plan_validator.py`:** Validates every generated plan against business rules before saving, backed by **29 `pytest` unit tests**.

---

## 2. Debugging & Calibration Log

| Stage | Sample Allocation F1 | Exact Decision Metrics | Key Finding |
| :--- | :--- | :--- | :--- |
| **Initial Calibration Run** | `0.8018` | — | Manual inspection of failed cases revealed two logic/schema bugs. |
| **Post-Fix Calibration Run** | `0.9811` | `270 / 270` | Fixed historical spend collision and dropped `null` keys in tool calls. |

### Bugs Fixed During Development
1. **Historical spend vs. new budget caps:** Past campaign spend was getting mixed into new budget limits during allocation checks.
2. **Dropped `null` keys in Gemini tool calls:** Structured tool arguments were stripping `null` fields during serialization, causing schema mismatches until normalized in Python.

---

## 3. Official Score Breakdown & Bottleneck Analysis

| Evaluation Component | Score | Notes |
| :--- | :--- | :--- |
| **Chat Transcript** | `9.4 / 10` | Strong iterative debugging and engineering workflow |
| **Code Quality** | `24.3 / 30` | Modular Python tools, local cache, and 29 `pytest` unit tests |
| **AI Interview** | `20.7 / 30` | Technical explanation of architecture and rate-limit trade-offs |
| **Output CSV** | `19.9 / 30` | Main bottleneck from using only non-frontier models on harder cases |
| **Total Score** | **`74.3 / 100`** | **Rank #254 / 4,459 (Top 5.7%)** |

---

## 4. Roadmap (v2 Improvements)

* [ ] **Add a Complexity Router:** Keep `evidence_tools.py`, `plan_validator.py`, and the local creative cache unchanged, and route only the hardest multi-constraint requests to a stronger frontier model while staying within RPM, TPM, and RPD limits.
* [ ] **Expand Edge-Case Test Coverage:** Add targeted `pytest` regression cases for multi-channel budget tie-breakers and borderline creative rule violations.
* [ ] **Automated Error Tagging:** Log disagreement patterns between Layer-1 Python checks (`499 / 500` passed) and the Gemma 4 cross-family judge to catch subtle reasoning drift earlier.
