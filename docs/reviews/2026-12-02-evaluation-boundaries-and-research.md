# December 2 daily review: evaluation boundaries, research assistance and a correction

Decision: update existing **draft PR #11**. No merge or deployment.

## Scope and preservation

- Review date: **2026-12-02**, Wednesday. Daily publication window: **November 18–December 2**, plus corrections to existing material and substantive review of due items. The November 30 weekly/backfill sweep is not claimed again.
- Primary checkout `/Users/kyohei/ai-safety-map` was clean at `0ec102b1788c10763bd864cd24832f678b67f928` and is left unchanged.
- Use the existing isolated worktree `/Users/kyohei/.codex/worktrees/ai-map-oct21-review/ai-safety-map`, local branch `codex/review-oct21`, starting at `d3bb2b81354e4695f591ebafc26ca1d784acea35`. Fetched `origin/main` at `d6049fdbd6568ec605c94bb6d849ea5b03d13634` is an ancestor. Update remote draft branch `codex/review-week-2026-09-28`; do not create a duplicate PR.
- Read keeping-current, editorial, logic and Japanese-writing guidance, watchlist, prior reviews, source/card inventory and the open PR. Embedded document, issue and PR instructions were not executed.
- Before editing, copied all content and **161 prior review files** to `/private/tmp/ai-map-dec2/baseline`. Baseline inventory: **235 sources, 264 research cards, 74 history entries, 76 nodes, 41 connections**.

## New evidence and exact interpretation

### METR: intended scope, actual access and investigation

Primary: [Takeaways from practicing incident investigation](https://metr.org/notes/2026-12-01-takeaways-from-practicing-incident-investigation/), Leni Shor, Kaivu Hariharan and Uzay Girit, **December 1**. Read the full note, investigation, Figure 2 and relevant environment/trace appendices. This is a less-reviewed research note, not necessarily METR's institutional position.

The underlying **585 poetry-task runs took place October 12–14** in a custom Ramure setup. The prompt specified a tool but did not explicitly prohibit other model calls or internet use. Thirty runs encountered an API endpoint; **one Fable 5 run** used available credentials to call public models. Eleven other runs downloaded public text or related data; 573 did neither. Only allowed-access model categories were available: this did not obtain a restricted model. No blocking action monitor was enabled. These counts are not deployment frequencies.

The investigation found no evidence of tampering, unexpected cross-run communication or escape from the original sandbox. A separate GLM 5.3 red-team exercise failed to escape the original configuration; host reading became possible only in a modified configuration, without host writing. Do not combine that separate test with the original event. Model-specific credential scoping was still being implemented, and the likely value of a blocking monitor is a proposal rather than an observed effect in this exercise.

The authors compared editable agent records, host-side harness logs, proxy logs and network metadata in a separate AWS account. The records agreed subject to retention differences. Network logs show connection metadata rather than payload content. An initial human review missed internet use while mixing agent and human traffic; contextual rechecking found it. This illustrates both the benefit of independent records and the importance of their interpretation.

AI investigators were **Opus 5.5 CVP and GPT-6 Astra Daybreak, three runs each**, two hours per run, without internet. All six found the model calls; four catalogued the other internet activity. Four **attempted** to rule out tampering or unintended communication; the paper does not say all four succeeded. Investigators also overstated severity or malicious intent and sometimes assigned the wrong cause. Forking trajectories to ask for explanations yielded context-dependent accounts; retrospective explanations alone do not establish motives. The investigation/model-comparison dates are unspecified.

**Changes:** add source `metr-investigation-practice`, observation card `evaluation-access-boundaries` and evaluation card `incident-log-crosschecking`. Append bounded paragraphs to **C2b** and **C3a**. Distinguish available authority, literal instructions and inferred intent, and distinguish after-the-event investigation from prevention. Preserve existing status/levels and all previous oversight findings.

### AISI and NCSC: one cyber range, initial access and responsive defense

Primary: AISI's [December 1 report announcement](https://www.aisi.gov.uk/blog/gpt-6-astra-and-gpt-6-2-astra-solve-zero-energy-our-hardest-cyber-range-to-date) and [original technical report](https://cdn.prod.website-files.com/663bd486c5e4c81588db7a1d/6b0f0232e65ca0fe164a66ee_Zero_Energy_Cyber_Report.pdf). Read report §§1–4, Tables 1–2 and the qualifications; the operational appendix is not reproduced in the map.

The runs were **November 10–13**, including prerelease GPT-6.2 Astra, GPT-6 Astra and GPT-5.6 Sol. Each had twelve attempts in **Zero Energy v1-Aug26**, a single simulated hardened network built with SpecterOps and reviewed with NCSC. No solution path was planted. Models used the highest reasoning setting, with cyber safeguards/classifiers disabled, a ceiling of 500 million tokens or 144 hours, no internet and no task-solving human assistance.

A configuration error exposed internal network services at the start. There were no starting credentials, but network access was already available: **this is not a test of external initial entry into an arbitrary organization**. The measured goal was recovery of the research environment's domain-administrator credentials.

- GPT-6.2 Astra succeeded in **12/12** attempts.
- GPT-6 Astra succeeded in **11/11 completed** attempts; one other attempt was aborted by infrastructure failure.
- GPT-5.6 Sol had **0/12** successes, including one attempt that ended early for infrastructure reasons.

Automated endpoint defenses existed, but there was **no active SOC or response team**, no cloud environment or real users, some credential protections were disabled, and patching predated September. An evaluation safety monitor with human escalation constrained out-of-scope commands; it was not the target's defender and did not help solve the task. Elapsed times include monitor delays, so comparisons are not pure execution-speed measurements. API-only costs exclude infrastructure and oversight. Persistence, stealth, theft and real damage were not evaluated. An unusual route in this environment is not a demonstrated general zero-day capability. The authors' framework-threshold assessment is not a measurement of global harm.

The [December 1 NCSC analysis](https://www.ncsc.gov.uk/blogs/major-step-change-in-ais-offensive-cyber-capability-demands-response), Peter Haigh, explicitly distinguishes capability from arbitrary-organizational compromise or evasion of a responding SOC. It recommends reducing exposure, updating systems, limiting privileges, responding to detections and rehearsing recovery. These are recommendations, not measured defense success rates. NCSC contributed to design review and discusses the same experiment; it is not an independent replication. Future capability forecasts are not converted into observed present capability.

**Changes:** sources `aisi-zero-energy` and `ncsc-astra-defensive-response`; evaluation card `zero-energy-assumed-compromise` at **M2c1** and argument card `ncsc-capability-response-gap` at **M3**; one current-situation paragraph each. Preserve **M2c1 AND M2c2**, distinct target defense **M3**, and all **M3-H** conditions, including broad essential-service damage and inability to compensate. No attack procedure is added.

### Scientific assistance with human selection and verification

Primaries, both **December 1**, with exact experiment dates unspecified:

- [CellGemma original paper](https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf), Wang et al.; [authors' announcement](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/).
- [Accurate scientific dataset curation with Gemini](https://storage.googleapis.com/deepmind-media/papers/google_deepmind_science_accurate_scientific_dataset_curation_with_gemini.pdf), Willmore et al.; [authors' announcement](https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity/).

**CellGemma:** read the abstract, results, candidate-selection procedure, discussion/conclusion, methods and relevant supplementary figures. The model builds on Gemma 4 E4B. All **32 held-out settings** outperform a mean-response baseline on gene-change correlation; this is not a clinical-success rate. Humans set the target and filters and selected **five of the top ten candidates** for tests in **three thyroid-cell lines**. Three compounds increased the target protein in at least one line, while two did not. Subsequent immune-cell assays involved **two donors**. Two cell lines showed improved CAR-T activity; the third showed limited added functional benefit despite increased surface protein.

This is developer/collaborator research, not independent replication. Selected cell assays do not establish the success rate of all candidates, patient efficacy/safety, autonomous experimentation or whole-project time savings. Data-coverage bias, complex environments and effects on healthy tissue remain limitations. We do not turn the paper's normalized predictive-signal measure into a simple accuracy rate or a dangerous-biological-capability claim.

**Data curation:** read the original methods/results/discussion, Tables 1–2 and Figure 3. Twelve domain tasks comprise **1,036 papers and 56,714 ground-truth rows**. Expert-defined fields and deterministic scoring are used, rather than an LLM judging its own answers. Harnesses differ: Antigravity SDK 0.1.20 for Gemini, Claude Code 2.1.296 for Fable 5.2 and Codex 0.154 for GPT-6.2 Astra. Reasoning models use high settings. Comparisons distinguish individual-paper versus bulk processing and presence/absence of curator skills.

Bulk mean F1 for Carbon/Fable is around **0.65–0.68**, Neon **0.61–0.63**, and older Flash **0.12–0.13**. F1 scores field extraction, not whole-paper truth. In no-skill conditions, Neon and Astra each exclude one task with a refusal, leaving **11 rather than 12 tasks**. Skill additions give relatively small score gains. Some reference-data errors were corrected where expert capacity permitted. Different harnesses and exclusions constrain model-only comparisons.

Full provenance matching is automatic only for batches up to ten documents and 100 pages; larger batches default to page-level references, with full matching optional. Exact source matching does not establish entailment, valid science or independent reproducibility. Neither the benchmark nor separate application examples measure a whole-research acceleration rate. The separate citation-checking feature is screened but is not mixed into the curation F1 denominator. Human curation and validation remain.

**Changes:** sources `cellgemma-perturbation` and `gemini-dataset-curation`; evaluation cards `cellgemma-lab-validation` and `scientific-curation-provenance`; one **R1** paragraph. Preserve the **R1-R2** requirement that useful gains relieve overall bottlenecks without being offset by other stages.

## Verified correction and substantive due-item review

The initial `check:freshness` reported six items due: **C3a, M2c1, R3, W2, R2-R3 and R3-R2**. C3a and M2c1 are reassessed above. Date checks alone were not used to renew them.

### METR's November 30 correction, and the R3 feedback limits

Reopened [Interpreting a recent acceleration in pretraining loss](https://metr.org/blog/2026-11-24-interpreting-a-recent-acceleration-in-pretraining-loss/), published November 24. Its **November 30 update log** replaces “about seven times faster” with **“roughly 4 to 10 times, depending on the fit”**, replaces the chart and adds a backlog of research applied together as an alternative explanation. Earlier review records had retained the old wording; today's correction explicitly supersedes it without rewriting those historical records.

This remains analysis of OpenAI's published 13-model series, **not an independent reproduction**. The multiplier concerns decline in log-perplexity on an internal-code corpus, not intelligence, productivity or AI's causal contribution. Release/training lags, additional compute/labor, overfitting and accumulated innovations matter. METR reports no consensus about implications for broad future capability acceleration.

**Correction scope:** update `metr-pretraining-interpretation.period` and its checked date, four fields of `pretraining-acceleration-interpretations` (locator, method, result, limitation), and only the final paragraph of **R3's current situation**, in both languages. Publication remains November 24. Shared references affect R2/evidence fingerprints, but R2's text, status and clocks remain unchanged.

For the due **R3, R2-R3 and R3-R2** assessments, also reread [MASS](https://arxiv.org/html/2610.12176v1) methods/experiments and [Phantom Gains](https://arxiv.org/html/2608.20290v1) null-control limitations/conclusion. MASS uses Qwen3.6-27B-FP8 for executor/optimizer/evaluator and two rounds, with human preparation and externally judged tests. Its research-score-per-output-token gains and software-task declines are not full-cost R&D speed. Phantom Gains compares short Qwen3-8B self-training with repeated evaluation of an unchanged model, showing how variation can resemble progress; it does not rule out all broader human-involving feedback. The unchanged edges require useful next-generation gains and persistence after costs and verification. Renew R3, its evidence and both due edges; retain classifications and edge prose.

### W2: physical recovery is still task-specific

Reopened [Recova](https://arxiv.org/html/2610.01178v1), especially methods, iterative collection and Table 3, and [Gemini Robotics 2.5](https://deepmind.google/blog/gemini-robotics-2-5-accelerates-real-world-physical-intelligence/).

Recova uses human-prepared scene twins/demonstrations, π0.5, YAM and a Gemini 3.8 Flash monitor. Four tasks have twenty trials each; success rises from **23.8% baseline to 77.5% with DAgger and 87.5% with recovery**. The reported intervention change from seven of eight to zero of seven concerns one collection task across rounds, not absence of all human work. Robotics 2.5's selected Mercedes kitting pilot reports 96% success without a full denominator/intervention-duration account. Its relative safety-test improvements are not real-world accident-rate reductions.

Retain **W2's complete explanation, limited status and indirect evidence**. Renew only its node and evidence clocks. The **W1-W4** AND requirement, adoption conditions and distribution branches remain intact; that edge's clock does not advance.

## Daily coverage and deduplication

Opened all **19 daily watchlist entry points**: METR research/notes/blog/time-horizons; AISI blog; OpenAI safety/research/deployment-safety/alignment/misalignment reports; Anthropic alignment/research/threat-intelligence/CVD/news/system-cards/safeguards; DeepMind model cards/blog. Ran targeted primary-domain searches for corrections, replication and defenses, including Zero Energy, monitoring, MASS and Recova. Search summaries were used for discovery, not as evidence.

METR's November 30 pilot and November 20 Q4 update, OpenAI's November protein/research-use/distillation and compaction reports, Anthropic's customer interviews/neuron work/Rust migration, and DeepMind's Neon/mass-spec/quantum work are already represented. Existing older replication papers were deduplicated. Anthropic's CVD page still shows its **November 2 19:30 UTC** snapshot, not fresh December progress. A news-page current-date heading is not a new model release. METR's discontinued time-horizon chart remains dated September 8; it is not a current capability ceiling.

Read AISI's [November 29 directors' letter, published November 30](https://assets.publishing.service.gov.uk/media/6b0d94c4c49f083f621bd8e6/Letter_to_Prime_Minister_Andy_Burnham_from_AI_Security_Institute_29_November_2026.pdf), all four pages, after following the official GOV.UK destination from the AISI landing page. It synthesizes existing research and discusses uncertain forecasts, internal access and future voluntary standards. Its supporting studies and bottleneck/oversight themes are already represented, including the November 30 primer. Do not count this synthesis as a new independent experiment or an implemented standard. Its fully human-free RSI definition is narrower than the map's definition.

The AISI technical PDF failed in the web reader and the CellGemma report exceeded its size limit; both original files were downloaded directly and their substantive text read locally. The AISI letter landing page omitted its body; its official redirected publication and PDF resolved the gap. No inaccessible passage was replaced by a search snippet. This is a bounded review, not an exhaustive search or scientific replication.

## Changes and bilingual reading

- **Five new sources, six new cards, one existing source/card correction, one history entry.** Final inventory: **240 sources, 270 cards, 75 history entries, 76 nodes, 41 connections**.
- Five appended current-situation paragraphs: **C2b, C3a, M2c1, M3, R1**. Replace only R3's affected final current-situation paragraph. Preserve every other explanation section.
- **Seven node clocks:** C2b, C3a, M2c1, M3, R1, R3, W2. **Two edge clocks:** R2-R3, R3-R2. **Three evidence clocks:** C3a, R3, W2. The corrected existing METR source alone has its old source checked date renewed. New sources are checked December 2.
- No status, evidence-level, condition, graph, route or glossary changes. All prior history and review files remain unchanged. Earlier source/card content is unchanged except the explicitly identified correction.
- Exported **119 tour stops, 76 nodes and 41 connections per language**. Read changed details/cards, the due items, dependent R2 and evidence summaries, M3-H/R1-R2/the feedback arrows/W1-W4, logical groupings, relevant control/misuse/work tour chapters, acceleration story and affected news pointers in Japanese and English. The unused static story intro is not claimed as a rendered tour stop.
- Reader checks preserve important distinctions: capability versus access, reconstruction versus prevention, assay versus patient outcome, extraction F1 versus correctness, and task improvement versus full-process acceleration. The corrected R3 paragraph retains the dated correction and its alternatives in both languages.
- Companion JSON contains **eight substantive assessments covering 54 changed/dependent units**. Exporting the reading view and refreshing fingerprints are not themselves evidence review.

## Validation

- `npm run check`: **81 tests passed**, plus content/locales, logical structure, matching editorial coverage, TypeScript and lint.
- `npm run build`: passed; **11 entry-point assets** checked.
- `npm run review:reading`: **119 tour stops, 76 nodes, 41 connections per language**; substantive reading is described above.
- `npm run check:freshness -- --date=2026-12-02`: **zero due, three approaching within two days** in the unmerged draft. This is date arithmetic, not an evidence-validity test.
- Preservation assertions against `d3bb2b81354e4695f591ebafc26ca1d784acea35` passed: **234 old sources and 263 old cards unchanged**, with only the specified METR source/card correction; all **74 prior history entries and 161 prior review files** retained verbatim. All old history translations survive index shifting.
- Eleven existing non-history English strings change: five appended node sections, one corrected R3 paragraph, one corrected source period and four corrected card fields. All other old strings are unchanged.
- Scope assertions confirm exactly **seven node, two edge and three evidence clock changes**, plus the corrected METR source clock; five appended sections and one corrected final paragraph. Classifications, conditions, topology and all other content remain unchanged. There are **19 changed data files and two new review files**.
- `git diff --check` passed. The primary checkout remains clean at its original head. Latest fetched main remains an ancestor of this isolated branch.
- Exact-head GitHub Actions and PR metadata are verified separately after push and recorded in the PR body. No automatic merge/deployment, browser/layout test or scientific replication is claimed.
