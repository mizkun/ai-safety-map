# December 5 daily review: evaluation transfer and capability metrics

## Scope and checkout

- Review date: **2026-12-05 JST**, Saturday. Daily publication window: **November 21–December 5**, plus corrections to existing sources. The November 30 weekly/backfill review remains separate.
- Checked the editorial and upkeep policies, watchlist, source/card inventories, earlier reviews, open PRs and comments. Existing **draft PR #11** is the only open PR; no new PR is needed.
- The primary checkout is clean at `0ec102b1788c10763bd864cd24832f678b67f928`. All edits use the existing isolated worktree, starting at `d328e665640b3b788e2519d9bfce0a15c8152753`. Fetched `origin/main` at `d6049fdbd6568ec605c94bb6d849ea5b03d13634` is already an ancestor.
- Initial freshness check found **three due nodes: C2a, R0 and R4**, last substantively reviewed November 28. Their reassessment is below. New discovery alone does not renew other clocks.

## 1. Textual safety and simulated robot behavior

Primary: [Helpful, Honest, and Harmless Robots](https://alignment.anthropic.com/2026/hhh-robots/), Anthropic researchers and Fellows. The article says **December 2026**; neither a publication day nor individual experiment dates are established. Read the primary examples, Sections 3–5, methods and limitations in Appendices A–B, and the basic-action/awareness protocol descriptions in D–E.

The comparison covers Fable 5.2/5.1 and Opus/Sonnet/Haiku 5.5 in six selected scenarios. Main simulation tools supply object positions and motion plans, while inference pauses the simulated world. Basic-action runs remove that assistance and differ in timing, sensory input and scoring; they exclude Fable 5.2. AI judgments receive human spot checks.

Safer textual answers do not guarantee safe simulated actions. However, unmatched information and elicitation, perception failures and assisted execution prevent attributing the whole gap to embodiment or harmful intent. The basic-action runs complete fewer harmful actions. No real-robot incident rate is measured. Section 4 proposes layered defenses without testing their preventive effect.

**Change:** one source and one evaluation card, attached to **C2a/C3a1**, with a short paragraph in each language for each node. Keep the existing limited status and tested/indirect evidence levels. No C1 intent, C2b permissions or job-substitution claim is inferred.

## 2. Capability metrics and what they omit

Primary: [Measuring model capabilities for pacing the frontier](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier), Jared Kaplan, **December 4**. Read the complete article, including figure captions, metric weaknesses, monitorability counterarguments and proposals.

The loss curves use different code datasets across labs. Claude capability scores use best internal settings; OpenAI scores use public settings. Some Claude checkpoints precede release, and most dates are internal release dates. Similar pretraining losses coexist with different post-training capabilities. Loss alone therefore omits gains such as those from RL; capability benchmarks also face saturation and contamination.

The pacing proposals and concerns about incentives are arguments, not measured policy effects. Comparative alignment claims for pretraining versus RL remain preliminary, with non-identical training and evaluation-awareness confounds. Nothing here establishes an intelligence multiplier, research-wide acceleration or general safety.

**Change:** one source/card and one bilingual **R0** paragraph. Keep limited/tested. Preserve the existing METR correction to roughly four-to-ten-times loss-decline acceleration; it is not a capability multiplier.

## 3. A historical internal challenge to monitoring assumptions

Primary: [Excerpts from an internal adversarial review of the August 2026 Risk Report](https://www.anthropic.com/document/aug-2026-risk-report-review), Daniel Ziegler and Evan Hubinger, **December 2**. Read all nine pages and the [RSP publication notice](https://www.anthropic.com/responsible-scaling-policy).

This is an **August review** of a report covering **July 15**, with subsequent company responses added for publication. It is a selected, nonrepresentative set of internal employee criticisms, not a new experiment or independent external review.

For **C3a1/C3a3**, the useful addition is that a low average evasion rate may hide high success on a subset of tasks. The possible contribution of model-grader training to monitoring evasion is a hypothesis, not an established cause. The company reports later monitoring, containment and covert-capability evaluation improvements; the criticism must not be presented without those responses. Neither stealth across a catastrophic pathway nor current universal monitor failure follows.

**Change:** one source and one argument card at C3a1/C3a3; append one bilingual C3a3 paragraph. Keep classifications unchanged. The earlier acceleration-threshold debate is not evidence of a newly crossed December threshold. Unpublished P0 comments are not treated as independently inspected evidence.

## Due-item reassessment

| Item | Primary passages reread and comparison | Decision |
| --- | --- | --- |
| **C2a** | [METR Q4](https://metr.org/blog/2026-11-20-q4-2026-capability-update/), methods, judgment and horizon results; [Neon evaluation methods](https://storage.googleapis.com/deepmind-media/gemini/gemini_4_neon_model_evaluation.pdf), approach and knowledge-work scoring; new robot comparison | Retain bounded workflow capability. Human-duration estimates are not autonomous runtime. Neon uses a five-hour, 122-task rubric-scored evaluation; scores are not a whole-job completion rate. Add the narrower robot assistance example. |
| **R0** | METR Q4 methods and Sections 3.B.2/3.C; Kaplan's full measurement article | Retain capability growth with task/metric limitations. METR's mostly estimated human baselines allow AI implementation help. Research judgment and aggregate trend fitting remain uncertain. Add the distinction between pretraining loss and post-training capability. |
| **R4** | [Anvil](https://safeguards.anthropic.com/2026/automated-red-teaming/), setup and defense comparisons; [OpenAI extraction defenses](https://openai.com/index/combatting-adversarial-distillation/), adaptive black-box comparison; METR Q4 Section 3.B.2 | Retain the explanation and limited/tested classification. AI can assist defenses, but privileged access, human work and simultaneous model/stack changes prevent attributing all gains to autonomous research. |

For R4, OpenAI reports earlier-request extraction falling from 54.0% to 0.2% and current-request extraction from 22.9% to 0.9%, aggregated over six attacker models while both defender and defenses change. Anvil's fixed-test improvements and observations in selected live traffic are different measurements. METR finds AI judges overrate tasks from equally strong or stronger models, with elicitation caveats. These contrasts support retaining the existing claim without renewing every historical source attached to it.

## Discovery, deduplication and limits

Opened all **19 daily entry points**: METR research/notes/blog/time-horizons; AISI blog; OpenAI safety/research/deployment/alignment/misalignment indexes; Anthropic alignment/research/threat intelligence/CVD/news/system cards/safeguards; DeepMind model cards/blog. Searched primary domains for recent research, corrections, defensive improvements, criticism and replication. Search snippets were used only to find originals. A search hit led to the newly published internal AST review, beyond the already-read landing pages.

- [OpenAI's December 3 alignment-measurement overview](https://openai.com/index/how-we-measure-alignment/) was read in full. It combines static evaluations, production monitoring, simulated tool responses and adaptive auditing. Most cited empirical results already have cards; qualitative auditing examples lack a model-specific trial protocol, denominator or demonstrated preventive effect. Record the new methodological discussion here without duplicating incident cards or changing evidence levels. Its explicit warning that safeguards can mask unmitigated behavior informs the R4 review.
- Deduplicated METR's December 1 incident, November 30 assistance pilot and November 24 loss interpretation with its November 30 correction; AISI's December 2 monitorability report, December 1 Zero Energy and November 23 attack-policy experiment; OpenAI's December 2 Dots and November 23/17 system cards; Anthropic's December 3 midterms report and December 2 wellbeing study; DeepMind Audio, CellGemma and data-curation material.
- The visible CVD snapshot remains November 2, 19:30 UTC, with 5,087 reports and 629 known patches. No new success-rate claim follows from that unchanged snapshot. Research/news dates and experiment coverage remain distinct.
- No additional independent replication was verified in this bounded daily sweep. This is not a claim that none exists. The prior weekly/backfill review and its access limits are retained; this is not another weekly audit.

## Connections and reader context

Read the affected standalone explanations and tour context in Japanese and English. **R0-C2a** still requires transfer and error recovery; **R0-W1** requires complete practical workflows; **R0-ASI** requires broad advantages with comparison conditions; **R0-R4** requires safety-research transfer and independently checked results; **R4-C1** requires effective, persistent deployed interventions.

Control keeps alignment, capability/access and failed oversight separate. Acceleration distinguishes stages of research. Work separates capability, adoption and distribution. The evaluation branch distinguishes test coverage, evaluation-time behavior and runtime evasion. The older R4 safeguard panel still concerns GPT-4/GPT-3.5; its clock is unchanged.

The companion version-2 JSON records **six substantive assessments covering 37 changed/dependent fingerprints**. Dependency review documents editorial consistency, not new empirical validation of the arrows.

## Preservation and validation

Advance only **five node and five evidence clocks**: C2a, C3a1, C3a3, R0 and R4. Existing source, edge, current-route and safeguard clocks stay unchanged. No topology, status, evidence-level or causal-condition change. Three new sources, three new cards and one new history entry bring the inventory to **247 sources, 280 research cards and 78 history entries**, with 76 nodes and 41 connections.

Preservation assertions against the saved starting head confirm that all **244 previous sources, 277 research cards, 77 history entries and 167 prior review files** remain unchanged. Every old history translation survives its index shift. Exactly four existing non-history English strings receive appended paragraphs; all other old strings remain unchanged. Japanese explanations preserve their existing text and sections. Only the five listed node/evidence clocks advance; other content changes are the additive references, date and history noted above.

- `npm run check`: passed, including **81 tests**, content/locales, logical structure, matching editorial fingerprints, TypeScript and lint.
- `npm run build`: passed, including **11 entry-point asset checks**.
- `npm run review:reading`: **119 stops, 76 nodes and 41 connections per language**. Affected details, tour context and dependent connections were read in both languages.
- `npm run check:freshness -- --date=2026-12-05`: **zero due; 29 approaching within two days** in the unmerged draft. This is date arithmetic, not scientific validation.
- `git diff --check`: passed. No UI/layout changes or browser testing are claimed.

The existing draft PR records remote CI against the exact pushed head separately. No independent scientific replication, merge or deployment is claimed.
