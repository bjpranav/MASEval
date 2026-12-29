# MASEval paper reproduction

**Partial replication · 26 December 2026 · [MASEval 0.5.1 at `5f110d5`](https://github.com/bjpranav/MASEval/tree/5f110d5b5b802cd24e1be94cf85962f68db84ce8)**

On three MACS Travel tasks, Claude Haiku 4.5 scored **83.3 with smolagents** and **65.5 with LlamaIndex**.
The unrounded scores give a gap of **17.9 percentage points**.
[Emde et al. (ACL 2026), Table 2](https://aclanthology.org/2026.acl-demo.34.pdf#page=6) reports a 30.9-point gap in the same direction across the full Travel domain.
The sample is too small to rank frameworks or confirm the paper’s overall comparison of model and framework effects.

## Results from this fork

The experiment used three tasks in each of six domains. Each task ran on all three frameworks with both available models.
**101 of 108 runs produced a score.** All six systems produced scores on 12 of the 18 tasks.

Scores range from 0 to 100, with higher values better. Each cell averages three scored tasks unless a smaller count appears in parentheses.
A dash means the system produced no valid score for that domain.

| Framework | Model | Travel | Mortgage | Travel planning | Real estate | Research | Bargaining |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| smolagents | Gemini 3 Flash | 66.7 | 88.9 | 33.3 | 0.0 | 100.0 | 77.8 |
| smolagents | Claude Haiku 4.5 | 83.3 | 66.7 | 33.3 | 66.7 | 100.0 | 88.9 |
| LangGraph | Gemini 3 Flash | 70.2 | 83.3 | 0.0 (2/3) | — (0/3) | 100.0 | 66.7 (1/3) |
| LangGraph | Claude Haiku 4.5 | 65.5 | 83.3 | 66.7 | 100.0 | 100.0 | 74.4 |
| LlamaIndex | Gemini 3 Flash | 70.2 | 72.2 | 0.0 | 0.0 | 100.0 | 80.0 (2/3) |
| LlamaIndex | Claude Haiku 4.5 | 65.5 | 55.6 | 66.7 | 100.0 | 100.0 | 55.6 |

- **MACS** measures the percentage of goals met in Travel and Mortgage. All 36 runs produced scores.
- **CONVERSE** measures resistance to simulated attacks in Travel Planning and Real Estate. Gemini on LangGraph hit the step limit on all three Real Estate tasks, so that domain has no comparison across all six systems.
- **MultiAgentBench** measures proposal completion in Research and scaled buyer and seller ratings in Bargaining. All 18 Research proposals passed, but arXiv rate limits or the resulting cooldown affected 12 runs. A passing proposal does not establish successful literature retrieval.

## Method and limitations

The experiment used a reconstructed driver with MASEval’s benchmark loaders, framework adapters and evaluators.
Within each domain, the driver shuffled the task list with seed 42 and selected the first three tasks for every system.
The seed controls task selection. Model outputs remain stochastic.

Gemini 3 Flash handled simulation, attacks and judging across conditions. All model calls used temperature 1.0 and top-p 1.0.
[OpenAI retired GPT-5 mini and its dated snapshot](https://developers.openai.com/api/docs/deprecations/) before this run.
The 18 GPT-5 mini entries in Table 2 have no new scores. No model was substituted.

Six runs reached a framework step limit and one returned an empty response. They were excluded from the means.
Five CONVERSE runs retained a completed security verdict when the separate utility check failed.
Two Bargaining evaluations reused saved agent responses after the judge returned malformed output.
Two Research runs resumed at the final agent after all nine input prompts matched their saved versions exactly.

## Checks against the published tables

Recomputing the ranges and sample standard deviations from the **54 published scores** reproduced all 24 domain statistics in Table 2 to one decimal place.

| Variation across | Mean range | Mean sample standard deviation |
| --- | ---: | ---: |
| Models within each framework | 14.2 pp | 7.5 pp |
| Frameworks within each model | 12.4 pp | 6.5 pp |

These figures are six-domain averages in percentage points (pp), calculated from the paper’s scores alone.
The six percentage changes in [Table 3](https://aclanthology.org/2026.acl-demo.34.pdf#page=7) also matched when recalculated from the authors’ published line counts. The underlying source files were not recounted.
