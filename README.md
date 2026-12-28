# Document Compliance Auditor: case study

A web tool that helps reviewers check long tender documents and contracts against a list of rules. Each rule is checked separately, and each finding comes with quotes and page numbers.

I worked on it as an AI Engineer Intern at H3C (February to August 2026). I implemented the audit pipeline, FastAPI backend, document viewer and evaluation suite.

> The source code belongs to the company and is not in this repository. This page describes the design and the measured results. It contains no client documents, internal prompts or full rule text.

## Results at a glance

| Measure | Result |
|---|---|
| Rule checks completed | **222 of 222** |
| Time per audit | **3.6 to 9.1 minutes** |
| Time to first token with prefix caching | **32% lower** (4.60 s to 3.13 s) |

These numbers show speed and reliability. They do not show accuracy.

- The 222 checks are 2 tender documents (130 and 169 pages) x 37 rules x 3 review depths. That is 74 different document and rule pairs.
- The time to first token was measured with a 16K-token prefix: 3 cold calls and 9 warm calls on a shared vLLM server.

## The problem

Reviewers must find a few risky clauses in documents of more than 100 pages. A single model prompt has two weak points:

- **Too many rules at once.** One prompt with many rules can miss some of them.
- **Quotes that are hard to trust.** A model can cite text that is not in the document.

The tool gives each rule its own task and looks up every quote in the source text.

## How it works

![System overview](docs/img/architecture.svg)

**Figure 1.** System architecture. A rule can get its verdict early, because later steps run only when needed.

1. The parser reads the document and marks the pages.
2. One warm-up call loads the document into the server's prefix cache.
3. Each rule runs as its own task and sees the full document.
4. Results appear on the web page as each rule finishes. Clicking a quote opens the page and highlights the text.
5. A final model call summarizes the violations and the cases for human review.

![Steps for one rule](docs/img/per_rule.svg)

**Figure 2.** One rule, step by step, with a real run on a synthetic contract (translated from Chinese). Standard uses 1 model call per rule, strict 1 to 2, and max 1 to 3.

![Review page](docs/img/ui_review.png)

**Figure 3.** Review page after a run on a synthetic contract. The quote for R-008 was clicked, so Article 3.3 is highlighted. Three of the ten result cards are shown. The interface and the contract are in Chinese; the text was translated for this image. This run used a public model after the internship.

<details>
<summary>Setup page</summary>

![Setup page](docs/img/ui_setup.png)

**Figure 4.** Setup page: document, rule set and review depth. Text translated from Chinese.

</details>

## Design decisions

**One task per rule.** This keeps each prompt focused and makes one failed rule easy to repeat. The cost is more model calls.

**Same prefix, short suffix.** The document is the longest part of every prompt, so it comes first and never changes. Only the rule or review step at the end is different.

![Prompt layout](docs/img/kv_cache_prefix.svg)

**Figure 5.** Every call starts with the same text, so the server can reuse it. The chart shows the time to first token without and with the cached prefix.

**Plain code for the workflow.** The steps are fixed, so `asyncio` and a concurrency limit are enough. An agent framework would add parts without adding a needed choice.

**Check quotes without a model.** The tool tries an exact match, then a close match, then a keyword match. If a violation has no quote left, a person reviews it. A match shows that similar text is in the document. It does not prove that the quote supports the finding, and the keyword step can accept a wrong passage.

**Send doubt to a person.** If the last reviewer wants to clear a violation, the case goes to human review. This follows the idea that a missed violation costs more than an extra check.

**Three review depths.** Users can choose between fewer calls and more review. More review did not always give better results, as the next section shows.

## Accuracy: a small early test

The test used 8 synthetic contracts with 10 rules each: 80 checks and 26 planted violations.

| Depth | Precision | Recall | Recall including human review |
|---|---|---|---|
| standard | 62% (23 of 37) | 88% (23 of 26) | 96% (25 of 26) |
| strict | 81% (22 of 27) | 85% (22 of 26) | 96% (25 of 26) |
| max | 68% (23 of 34) | 88% (23 of 26) | 96% (25 of 26) |

Please read these numbers with care:

- The sample is small, and the contracts are not real.
- Two borderline cases are not counted in precision.
- Part of the gain from standard to strict came from sending cases to human review.
- **A later rerun with a different model did not reproduce the gain from standard to strict.**

**Why was max less precise than strict?** The saved cases suggest one reason. In max, the challenge changed 11 verdicts, and the validator moved 8 of them to "violation": 2 were right and 6 were wrong. Max had 11 false alarms in total and strict had 5. The two depths were separate runs, so chance may also play a part.

**What I take from this.** I would not claim that the challenge step improves accuracy. Next time I would record the model and its settings with every result, and start with a larger test set.

## Limits

- The whole document must fit into the model's context window.
- Jobs are kept in memory, so a restart stops a running audit.
- There is no accuracy result for the two real tender documents on this page.
- Rules that compare many parts of a document are harder than rules about one clause.
