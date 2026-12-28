# Document Compliance Auditor: case study

An LLM tool that checks 100+ page tender documents and contracts against a list of rules, and shows the quoted passage for each finding. I worked on it as an AI Engineer Intern at H3C (February to August 2026).

![Review page: the highlighted contract clause on the left and the matching violation card with its quote on the right](docs/img/ui_review.png)

*Clicking the quote highlights the clause. One of ten results on a synthetic contract, rerun with a public model after the internship and translated from Chinese.*

- **3.6 to 9.1 minutes** to check 37 rules on a 130 to 169-page document
- **32% lower** time to first token (4.60 s to 3.13 s) by reusing the shared document text
- **Every quote is looked up in the document** without a model call

**Stack:** Python, asyncio, FastAPI, vLLM, server-sent events, PDF.js

**Follow-up project with public code:** [Contract Rule Checker](https://github.com/Yuezhou-Zhao/contract-rule-checker), built independently after the internship with public data and no company code.

> The source code belongs to the company and is not in this repository. This page contains no client documents, internal prompts or full rule text.

## How it works

![Architecture: a document and rules go through a web page and a FastAPI backend, which starts one review per rule. Each review can run an initial audit, a quote check, a challenge and a validator, using a vLLM model server](docs/img/architecture.svg)

**Figure 1.** Each rule gets its own task and sees the full document. Results appear on the page as each rule finishes.

![Example: rule R-008 on termination rights goes through the initial audit, quote check and challenge, and ends as a violation with a quote from Article 3.3](docs/img/per_rule.svg)

**Figure 2.** A real run on a synthetic contract. Standard uses 1 model call per rule, strict 1 to 2, and max 1 to 3.

<details>
<summary>Setup page</summary>

![Setup page with document upload, rule set, review depth and number of parallel tasks](docs/img/ui_setup.png)

</details>

## Design decisions

| Decision | Instead of | Cost |
|---|---|---|
| One task per rule | One prompt with all rules | More model calls |
| Same document text at the start of every prompt | A different prompt layout for each step | The whole document must fit into the context window |
| Plain `asyncio` with a concurrency limit | An agent framework | Retries and limits are our own code |
| Look up quotes with code | Asking a model to check them | It finds the text, but cannot tell if the text supports the finding |
| A person decides when the validator wants to clear a violation | Letting the validator decide | More cases for human review |

The quote lookup tries an exact match, then a close match, then keywords. The keyword step can accept a wrong passage.

![Prompt layout: every call reuses the instructions and full document from the cache. Time to first token falls from 4.60 to 3.13 seconds](docs/img/kv_cache_prefix.svg)

**Figure 3.** Prefix caching. The first call processes the document, and later calls reuse it.

## Problems and fixes

- **Empty answers.** The model sometimes spent its token budget on reasoning and returned nothing. Reasoning is now turned off, and empty or cut-off answers are retried.
- **Broken JSON.** Unescaped quotes inside the text broke parsing. A repair step now fixes them, with unit tests.
- **A gap in the review logic.** The validator could set "violation" even when its own quotes failed the check. These cases now go to human review, with a test.

## Evaluation

**Speed and reliability.** Two tender documents, 37 rules and 3 review depths gave 222 rule checks. All 222 finished without errors.

**Accuracy.** More review steps did not reliably improve accuracy. The test had 8 synthetic contracts with 10 rules each and 26 planted violations. The violations were written by hand, and a script checked that each one was planted correctly.

| Depth | Precision | Recall | Recall including human review |
|---|---|---|---|
| standard | 62% (23 of 37) | 88% (23 of 26) | 96% (25 of 26) |
| strict | 81% (22 of 27) | 85% (22 of 26) | 96% (25 of 26) |
| max | 68% (23 of 34) | 88% (23 of 26) | 96% (25 of 26) |

- **A later rerun with a different model did not reproduce the gain from standard to strict.**
- Part of that gain came from sending cases to human review.
- The sample is small, and two borderline cases are not counted in precision.

**Why was max less precise than strict?** The saved cases suggest one reason. In max, the challenge changed 11 verdicts, and the validator moved 8 of them to "violation": 2 were right and 6 were wrong. Max had 11 false alarms in total and strict had 5. The two depths were separate runs, so chance may also play a part.

**What I take from this.** I would not claim that the challenge step improves accuracy. Next time I would record the model and its settings with every result, and start with a larger test set.

**Tests.** 68 unit tests cover the review steps, JSON repair and quote matching.

## Limits

- The whole document must fit into the model's context window.
- Jobs are kept in memory, so a restart stops a running audit.
- Accuracy on the two real tender documents is not reported here.
- Rules that compare many parts of a document were not tested separately.
