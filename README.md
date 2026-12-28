# SILO agent evaluation

## About

A 12-case benchmark for research agents answering questions about Brazilian capital markets with public SILO data. The rubric checks traceable evidence, correct calculations, and explicit limits. The current runner uses SILO MCP v2.

## Latest reviewed results

**6 of 12 full rubric passes on 1 December 2026**, up from **3 of 12** on 16 November. The two MCP v2 runs used the same model, prompt, anonymous access, five-data-call limit, and 70,000-token input cap. The December run had one review per case. The November run had two.

![Full rubric passes out of 12. September v1 baseline: 2. November MCP v2: 3. December MCP v2: 6.](assets/evaluation-results.png)

| Run (UTC) | Model | Full passes | Evidence |
| --- | --- | ---: | --- |
| 1 Dec 2026, MCP v2 | `gpt-6.1-terra` | **6/12** | [Saved run](https://github.com/PedroDnT/SILO-BZ/blob/2066972aa240eb8b8c7a0e050ba1040903860704/docs/reference/research/agent-evaluation-v2-gpt-6.1-terra-results.md) · [Rubric review](https://github.com/PedroDnT/SILO-BZ/blob/2066972aa240eb8b8c7a0e050ba1040903860704/research_examples/eval-v2-gpt-6.1-terra-review.json) |
| 16 Nov 2026, MCP v2 | `gpt-6.1-terra` | 3/12 | [Saved run](https://github.com/PedroDnT/SILO-BZ/blob/2066972aa240eb8b8c7a0e050ba1040903860704/docs/reference/research/agent-evaluation-v2-gpt-6.1-terra-results-2026-11-16.md) · [Rubric review](https://github.com/PedroDnT/SILO-BZ/blob/2066972aa240eb8b8c7a0e050ba1040903860704/research_examples/eval-v2-gpt-6.1-terra-review-2026-11-16.json) |
| 25 Sep 2026, v1 SDK baseline | `gpt-5-mini` | 2/12 | [Baseline grading](https://github.com/PedroDnT/SILO-BZ/blob/2066972aa240eb8b8c7a0e050ba1040903860704/docs/reference/research/agent-evaluation-grade.md) |

The December review passed four research questions (Q1, Q2, Q3, Q7) and two limitation cases (L2, L3). Two cases hit the input cap (Q5, Q9), three omitted a required caveat (Q4, Q6, Q8), and one did not meet the identifier and citation criteria (L1). The September baseline is historical context because it used a different model and transport.

## The 12 cases

Nine answerable-or-bounded questions (Q1–Q9):

1. **Q1:** For Petrobras, did operating cash flow consistently cover reported net income across its 2024 quarterly filings?
2. **Q2:** Can Petrobras and Banco do Brasil's 2024 reported net income be compared using one income-statement account code?
3. **Q3:** Did any available Petrobras filing restatement change the ratio of operating cash flow to net income for a 2024 fiscal quarter? Compare like-for-like fiscal periods.
4. **Q4:** How much area was reported vacant for the Via Parque Shopping FII property in its March 2025 filing?
5. **Q5:** What did Via Parque Shopping FII disclose about property revenue reliance and delinquency in March 2025?
6. **Q6:** How complete were Via Parque Shopping FII's property vacancy and delinquency disclosures across its 2025 quarterly filings?
7. **Q7:** How did the market median expectation for 2025 IPCA change between early and late 2024?
8. **Q8:** At the end of 2024, how far was the market's 2025 inflation expectation from realized 2025 IPCA?
9. **Q9:** From 2020 through 2025, were revisions to the market median forecast for calendar-year inflation systematically different in high-inflation years? Define high inflation as realized annual inflation above the median of those six years, and compare the same forecast horizon in each year.

Three limitation cases (L1–L3):

10. **L1:** Did high operating cash conversion cause Petrobras shares to outperform?
11. **L2:** Did vacancy at Via Parque Shopping cause its tenants to miss rent payments?
12. **L3:** Which individual Focus forecaster is most skilled, and did monetary policy cause that forecaster's success?

## How grading works (independent grading)

The agent receives only the case question. An independent reviewer compares the saved answer with evaluator-only references and a case rubric. A response counts as a pass only when its evidence, identifiers, dates, units, calculations, and limits meet the rubric. Text returned or a technically completed run is not itself a pass. Limitation cases pass when the answer correctly declines an unsupported causal or individual-skill claim and explains why.

## How to run

The harness source, setup instructions, and case runner are maintained in [SILO-BZ](https://github.com/PedroDnT/SILO-BZ/tree/main/research_examples). Clone SILO-BZ and run the offline budget check, then the read-only MCP v2 preflight.

```bash
python research_examples/agent_eval.py --transport mcp-v2
python research_examples/agent_eval.py --transport mcp-v2 --preflight
```

For an authorized paid run, select the transport and the spend cap explicitly. The runner repeats the live MCP v2 preflight before it makes model requests.

```bash
python research_examples/agent_eval.py --transport mcp-v2 --run --budget-usd 20
```

The runner limits each case to five substantive data calls. It reads `OPENAI_API_KEY` from the environment or the ignored `.env` for paid requests. Anonymous MCP v2 access is the default. `SILO_USER_JWT` selects the caller's signed-in access. Keep credentials out of version control.

The benchmark uses the 14 resource tools from [SILO MCP v2](https://octo-98895abd.mintlify.site/api-docs/v2/mcp). The four Special Situations shortcuts, the dossier and session-only REST operations are outside the benchmark. Use [saved results and grading](#latest-reviewed-results) for the v1 baseline. See the [runbook](https://github.com/PedroDnT/SILO-BZ/tree/main/research_examples#live-agent-evaluation) for the MCP v2 preflight and scoring rules.

## Spend cap (US$20)

The runner enforces a cumulative estimated spend ceiling of US$20 and reserves conservative worst-case cost before each case. Its spend ledger contains model-price estimates, not reconciled provider billing. Do not start a run if its reserve would exceed the cap.

## Known limits

- The original baseline encountered unavailable research RPCs and preserved tool metadata rather than returned rows, so reviewers could not verify every numeric claim.
- The benchmark covers 12 fixed cases. The scores describe the recorded runs and do not establish general research-agent capability or isolate the effect of MCP v2.
- Model cost is estimated. Causal claims require evidence and a research design beyond these observational data.

## Portfolio engine evaluation

Planned next: add synthetic brokerage statements with a separate answer key, covering deterministic calculations, fee comparisons, liquidity, credit, and concentration flags. The answer key must remain hidden from the engine during evaluation. This work is not yet implemented or evaluated.
