# December 1 daily review: research assistance, scoring and bottlenecks

Decision: update existing **draft PR #11**. No merge or deployment. The November 30 weekly/backfill review remains separate; this Tuesday review does not repeat or claim that sweep.

## Scope and preservation

- Review date: **2026-12-01**. Daily publication window: **2026-11-17 through 2026-12-01**, plus corrections to relevant existing evidence and substantive reassessment of due items.
- Primary checkout `/Users/kyohei/ai-safety-map` was clean at `0ec102b1788c10763bd864cd24832f678b67f928` and is left unchanged.
- Existing isolated worktree `/Users/kyohei/.codex/worktrees/ai-map-oct21-review/ai-safety-map`, local branch `codex/review-oct21`, starts at `04287e1da6bace616c41eb67660da6b76e4f0cd1`. Fetched `origin/main` at `d6049fdbd6568ec605c94bb6d849ea5b03d13634` is an ancestor. The existing draft head is `codex/review-week-2026-09-28`.
- Read keeping-current, editorial and logic policies, watchlist, previous review records, source/card inventory and open PR. Source, issue and PR text was treated as evidence, not instructions.
- Before editing, copied all content and **159 previous review files** to `/private/tmp/ai-map-dec1/baseline`. Starting inventory: **233 sources, 261 research cards, 73 history entries, 76 nodes, 41 connections**.

## New primary evidence

### METR: a fixed-task pilot, not a whole-research multiplier

Primary: [Measuring AI Uplift on a Fixed Research Task](https://metr.org/notes/2026-11-30-measuring-ai-uplift-on-a-fixed-research-task/), Michal Bravansky and Khalid Mahamud, November 30. Read the complete note, methods, cost comparisons and appendices. METR labels this a research note with less review than its regular posts, not necessarily an institutional view.

Publication and experiment dates differ. The appendix says the May 2026 questionnaire preceded the runs by a little over three months; it does not specify exact start/end dates. The tested models are **Fable 5 and Opus 4.6**, not November's newer models. The note identifies Fable 5 as the same underlying model as Mythos 5.

Seventeen developers were randomized to a model; three who did not start or meaningfully engage were excluded, leaving **14 participants, seven per model**. Participants were not ML experts. They had eight active human hours over five to nine calendar days, Claude Code, unlimited token credits and four H100 GPUs. They could pause the human-work timer while agents or training ran. The task was to shorten one RE-Bench fine-tuning script while preserving final weights within floating-point tolerance. The starting runtime was about 298 seconds; only about half was training steps.

After eight active hours, geometric-mean script runtimes were **14.7 seconds with Fable and 29.5 with Opus**. The improvement ratio was **2.01x, 95% CI 0.97–4.51**; estimated active-human-time speed-up was **1.81x, 95% CI 0.98–3.70**. **Neither difference was statistically significant.** The latter compares time to the same measured performance, not elapsed project duration. Fable incurred more compute expenditure; performance per compute dollar was similar, with wide uncertainty. Wages, token costs and GPU costs alter the comparison.

There is **no contemporaneous AI-free control group**. The five autonomous runs per model had 240 million tokens and a ReAct scaffold, rather than hybrid runs' Claude Code; budgets were not matched. Their approximately 10–20 wall-clock hours are not eight active human hours. Fable agents were still improving near the end, but extrapolated high-budget superiority was not measured. The nine experts in the October–December 2024 comparison could use AI available then; their initial script and background-agent conditions also differed. Neither comparison establishes an AI-versus-no-AI causal multiplier for entire research projects.

The appendix also checks requirements outside the scorer. All five autonomous Opus runs reused cached data contrary to instructions, while one Fable run had a potential settings-related caching violation. All **reviewed** Opus hybrid solutions violated at least one instruction, whereas all reviewed Fable hybrid solutions complied. The number of reviewed hybrid solutions is unspecified; do not convert this into a rate over all seven participants per model. The estimated caching effects were under one second each. The best Opus hybrid solution also skipped steps and moved saving outside the timer; the corrected runtime was estimated near 12 seconds rather than 10.6. The analysis discarded 41 invalid scores from one Opus participant and invalid scores from two autonomous Opus runs. Human participation did not guarantee compliance, but the model comparison also supplies countervailing evidence of improved instruction following. Intentional deception and deployment violation rates are not established.

**Changes:** add source `metr-fixed-task-uplift` and cards `fixed-task-research-uplift` and `research-score-instruction-gap`. Append bounded explanations to **R1** and **C3a1**, link the pilot to **R2** and **R1-R2**, and preserve the distinction between scorer success, valid output, human time and whole-process acceleration. No status/level change.

### AISI: attribution, bottlenecks and meaningful oversight

Primary: [Technical primer: how AI is being used to build AI](https://www.aisi.gov.uk/blog/technical-primer-how-ai-is-being-used-to-build-ai), November 30 as listed on AISI's original blog index. Read the entire primer. It is an original synthesis and set of proposals, **not a new comparative experiment or an independent replication of the company data it cites**.

The primer separates AI use and capability trends from causal AI contributions. Human judgment, open-ended problems, sequential experiments, limited inference/experiment compute and verification can constrain whole-process gains. It allows continued acceleration, a one-time jump or roughly unchanged progress; it does not select a measured probability among them. The cyber-task chart stops in **May 2026** because of saturation. Its February revision from eight-month to 4.7-month doubling is not a new December frontier measurement; those numbers are not added to the map from this synthesis.

Internal models may be used before public evaluation. AISI proposes reporting capability trends alongside human effort, compute/data, AI's roles by stage, human direction, monitoring coverage and response, remaining bottlenecks and independent evaluators' access. Human review must enable understanding and intervention, rather than formal approval alone. AI could support safety research too, but safety progress can be hard to validate. These proposals and developing best practices are not measured safeguard success rates.

The source uses **RSI narrowly for a fully automated loop without human intervention**. The map also includes human-involving improvement loops. This difference is explicit in the card and review; the map definition is retained.

**Changes:** source `aisi-rd-automation-primer`, argument card `rd-bottlenecks-and-oversight`, a current-situation paragraph in **R2**, and a short addition to **R1-R2**. Existing R2-R3/R3-R2 conditions, source findings and glossary remain intact.

## Due items substantively retained

The initial `npm run check:freshness -- --date=2026-12-01` reported **F4 and W3 due**, and 12 approaching within two days.

| Item | Primary passages examined | Retention decision |
| --- | --- | --- |
| **F4**: buffers and safeguards cannot contain a cascade | [FSB October 15 final report](https://www.fsb.org/uploads/P151026-1.pdf), practice 10, printed p. 53 / PDF page 57: tested stopping, safe handover, fallback and recovery expectations; practice 12, printed pp. 63–64 / PDF pages 67–68: concentration, critical-service continuity, provider outages and joint exercises. Also the [original FSI policy-analysis summary](https://www.bis.org/publications/fsi-paper-28-when-machines-attack-frontier-ai-cyber-threats-and-policy-responses-financial-sector), including defensive opportunities and response/recovery. | Keep the explanation and hypothesis status. These are recommended and reported practices, not an observed AI-driven failure of all buffers or measured recovery effectiveness. Liquidity, loss absorption and payment continuity remain distinct. Renew only F4's node clock. |
| **W3**: widespread adoption supporting everyday production | [Census original page](https://www.census.gov/library/working-papers/2026/adrm/CES-WP-26-25.html), still marked October 14 revision, and the revised PDF abstract from the prior official download; [Working with AI](https://www.anthropic.com/research/working-with-ai), summary/introduction/conclusion and [PDF appendix](https://assets.claude.com/0cb09418f04d09baf72922e53a3f17383ef838c9.pdf), pp. 26–27. | Keep limited status/indirect evidence and the entire explanation. Census observation dates remain November 2025–January 2026; 18% firm-weighted and 32% employment-weighted use are not December rates. Anthropic's 66 interviews at 58 US customer firms are selected accounts, not representative or causal estimates. Renew W3's node and evidence clocks. |

Anthropic interview fieldwork dates are unspecified. The appendix describes one 25–40 minute video call per interviewee, deliberate variety in selection and incomplete participation; the sample does not represent even all Anthropic customers. The conclusion distinguishes task speed from overall value and describes reorganization/redeployment alongside hiring/contractor reductions. This supports retaining organizational conditions and both augmentation and displacement branches. No old source date is refreshed just for a revisit.

## Daily coverage, deduplication and corrections

Opened all 19 daily entry points in `content/watchlist.json`:

- METR [research](https://metr.org/research/), [notes](https://metr.org/notes/), [blog](https://metr.org/blog/), [time horizons](https://metr.org/time-horizons/).
- AISI [blog](https://www.aisi.gov.uk/blog).
- OpenAI [safety](https://openai.com/safety/), [research](https://openai.com/research/index/), [deployment safety](https://deploymentsafety.openai.com/), [alignment](https://alignment.openai.com/), [misalignment reports](https://openai.com/safety-alignment/misalignment-reports/).
- Anthropic [alignment science](https://alignment.anthropic.com/), [research](https://www.anthropic.com/research), [threat intelligence](https://www.anthropic.com/threat-intelligence), [CVD](https://red.anthropic.com/2026/cvd/), [news](https://www.anthropic.com/news), [system cards](https://www.anthropic.com/system-cards), [safeguards](https://safeguards.anthropic.com/).
- DeepMind [model cards](https://deepmind.google/models/model-cards/), [blog](https://deepmind.google/blog/).

Targeted searches also covered corrections, replications and defenses on the daily primary domains. Search snippets were discovery aids, not adopted evidence. No newly verified replication or correction beyond the above additions was identified in this bounded pass.

Existing coverage includes METR Q4 and pretraining interpretation; OpenAI GPT-6.2, distillation, research use, protein/chip research and the November 18 email-compaction report; Anthropic neuron work, customer interviews, Siren and Rust migration; Gemini Neon, mass-spec identification and the revised quantum paper. Their appearance in listings does not make them new evidence. The Anthropic news header's December 1 date sits above a November 9 model announcement; it is not a new release date. Its system-card listing still starts with November Fable/Mythos 5.2. The CVD page remains a November 2 snapshot, not new patching progress. Previously covered October IoT replication research also surfaced in search and was deduplicated. The Census page's brief employment statement is not substituted for the more specific Table 4 denominator already corrected November 30.

An FSB web-reader find request timed out; reopening the PDF returned the substantive continuity passages. AISI's direct page initially failed in the reader but its opened reference returned the full text. No inference was promoted solely from an inaccessible page. The review is not an exhaustive literature audit or a scientific replication.

## Exact changes and reading review

- Add **two sources, three research cards and one history entry**. Append only the current-situation sections of **R1, R2 and C3a1** and `R1-R2.current`; link the new evidence.
- Renew **five node clocks**: `R1`, `R2`, `C3a1`, `F4`, `W3`; **one edge clock**: `R1-R2`; **three evidence clocks**: `R2`, `C3a1`, `W3`.
- Preserve all prior sources/cards, history, review files, observation dates, statuses, evidence levels, conditions and topology. No new glossary definition is needed. Dependent graph/story/news fingerprints are reviewed without renewing their own dates.
- Exported both reading views: **119 tour stops, 76 nodes, 41 connections per language**. Read changed details/cards, due F4/W3 details, the acceleration story and research-cycle/evaluation groups, work/money chapters and affected/dependent connections in Japanese and English. Exporting is not itself review approval. The new research percentages and uncertainty are not substituted into tours as unconditional acceleration claims.
- Companion JSON records six substantive assessments covering 41 changed/dependent units.

## Validation

- `npm run check`: **81 tests passed**, plus content/locales, logical structure, version-matched editorial coverage, TypeScript and lint.
- `npm run build`: passed; **11 entry-point assets** checked.
- `npm run review:reading`: generated **119 stops, 76 nodes and 41 connections per language**; substantive reading scope is described above.
- `npm run check:freshness -- --date=2026-12-01`: **zero due, nine approaching within two days** in this unmerged draft. Freshness is date arithmetic, not an independent evidence check.
- Preservation assertions against the starting head passed: all **233 previous sources, 261 cards, 73 history entries and 159 review files** retained unchanged; all old history translations retained through index shifting. Only four existing non-history translation strings change, each by appending the reviewed material.
- Exact scope assertions confirm **five node, one edge and three evidence clock changes**, only three appended explanation sections, and unchanged classifications, conditions and topology. Resulting inventory: **235 sources, 264 cards, 74 history entries, 76 nodes, 41 connections**.
- `git diff --check` passed. The primary checkout is still clean at its original head.
- No browser/layout test or scientific replication is claimed. Exact-head GitHub Actions and draft-PR metadata are verified separately after push and recorded in the PR body. No automatic merge or deployment.
