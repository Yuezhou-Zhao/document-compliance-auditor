# Document Compliance Auditor

I built this system during my AI engineering internship at H3C to help reviewers check contracts and tender documents against a set of compliance rules. Each agent evaluates one rule against the full document. Reviewers can open a finding, inspect its supporting passage and resolve disputed decisions.

> **About this case study**  
> New H3C Technologies owns the implementation. This repository documents the design and reports aggregate results from synthetic benchmarks and document audits. The source code and client documents are private.

## Benchmark highlights

| Measure | Result | Evaluation scope |
| --- | --- | --- |
| Time to first token | **32% lower** | Cold vs. warm cache with a 16K-token prefix |
| Violation precision | **81%** | Strict review on eight synthetic contracts |
| Rule checks completed | **222 out of 222** | Two real tender documents, 37 rules and three review depths |

## Demo

![Live audit run](docs/img/demo.gif)

The interface streams each rule’s verdict as it arrives. Selecting a citation highlights its source passage in the PDF.

<details>
<summary>More screenshots: findings, evidence highlighting, executive summary</summary>

**Color-coded verdicts with page-anchored evidence:**
![Findings panel](docs/img/ui_findings.png)

**Clicking a finding highlights the exact clause in the source document:**
![Evidence highlighting](docs/img/ui_highlight.png)

**Setup: rule templates and cost-tiered review depth:**
![Setup](docs/img/ui_setup.png)

**Auto-generated executive summary:**
![Executive summary](docs/img/ui_summary.png)

</details>

## System architecture

![System overview](docs/img/architecture.svg)

I implemented the audit pipeline, FastAPI backend, document viewer and evaluation suite. The parser adds page anchors to the document. A warm-up request caches the shared prompt, then Python’s `asyncio` dispatches one task per rule. A semaphore limits concurrency. Server-sent events update the interface as each task finishes.

| Review mode | Decision process | Model calls per rule |
| --- | --- | --- |
| Standard | Initial audit and source verification | 1 |
| Strict | Adds a challenge for findings that require a second assessment | 1 to 2 |
| Max | Adds independent validation for flagged, low-confidence or reversed decisions | 1 to 3 |

<details>
<summary>Review stages and triggers</summary>

![Per-rule adversarial pipeline](docs/img/per_rule.png)

</details>

### Evidence verification

The verifier first looks for a normalized exact match, then tries fuzzy matching over sliding windows and keyword anchoring. It drops quotes it cannot locate. If a violation loses all supporting evidence, the system routes it to a reviewer. These checks require no additional LLM calls.

Matching a passage establishes where the text appears. A reviewer may still need to decide whether it supports the finding.

### Disputed verdicts

If an independent validator tries to clear a flagged violation, the system requests human review. This prevents a later model decision from silently dismissing a potentially costly compliance issue.

## Inference optimization

Each prompt starts with the same document and instructions. Only the rule changes at the end. This lets vLLM reuse cached document tokens across rule checks.

With prefix caching, time to first token fell from 4.60 to 3.13 seconds, a 32% reduction. The measured cache hit rate reached 98% with a 20K-token prefix.

<details>
<summary>Shared prompt prefix and variable rule suffix</summary>

![KV-cache prefix strategy](docs/img/kv_cache_prefix.svg)

</details>

## Evaluation

### Review quality on synthetic contracts

Eight contracts with ten rules each produced 80 decisions per mode. The benchmark included 26 planted violations.

| Metric | Result |
| --- | ---: |
| Precision in strict mode | 81% |
| Precision in max mode | 68% |
| Planted violations flagged or referred for human review | 25/26 (96%) |

The 96% figure includes cases sent to a reviewer. Counting only explicit violation verdicts gives a stricter measure of recall. On this benchmark, adding independent validation in max mode did not improve precision over strict mode.

### Component tests

The test suite includes 68 unit tests covering the review protocol, JSON repair and evidence matching. Ablation tests examine how disabling evidence verification or independent validation changes the final report.

### Real document audits

Two tender documents (130 and 169 pages) were each audited at all three depths against 37 rules. All 222 checks completed without execution failures. Each audit took 3.6 to 9.1 minutes. These runs measure runtime and execution reliability. The documents lack exhaustive labels for estimating recall.

## Limitations

The full document must fit in the model’s context window. The synthetic benchmark covers eight contracts, and performance on other document types may differ. Planned work includes section-level caching for longer documents, resumable audits and cross-section checks.
