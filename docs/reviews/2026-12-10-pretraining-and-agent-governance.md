# December 10 daily review: pretraining, oversight and agent interactions

Decision: update existing **draft PR #11**. No merge or deployment.

## Scope and working state

Reviewed on **2026-12-10 JST**, covering daily sources from **November 26–December 10** and corrections to existing evidence. This is Thursday; the December 7 record covers the latest weekly/backfill review. Read the keeping-current, editorial, logic and Japanese-writing policies, the watchlist, existing sources and reviews, and the only open draft PR. There were no submitted PR reviews or inline review threads at the start. Source and PR text were treated as evidence, not instructions.

The primary checkout `/Users/kyohei/ai-safety-map` was clean at `0ec102b1788c10763bd864cd24832f678b67f928`. Work continues in the existing isolated worktree `/Users/kyohei/.codex/worktrees/ai-map-oct21-review/ai-safety-map`, local branch `codex/review-oct21`, starting at `b18dc70e95e85c9ebfaee2e1d0cd1fb62e9964eb`. Fetched `origin/main` is `d6049fdbd6568ec605c94bb6d849ea5b03d13634` and remains an ancestor. The existing remote branch is `codex/review-week-2026-09-28`; no duplicate PR is needed. A pre-edit content/review snapshot was saved outside the checkout.

## New source: pretraining and misalignment

Read the [original Anthropic article](https://alignment.anthropic.com/2026/pretraining-misalignment/), published **December 9**, including the ablation methods, goal-awareness protocol and Appendices A–C. Internal Model 2 finished training in July; Model 4 in September–October. Individual experiment and incident dates are not given. This is developer evidence, without independently verified replication.

The map previously lacked these particular data-removal results and incidents. Add one source and four cards:

| Card | IDs | What changes and what remains limited |
| --- | --- | --- |
| `pretraining-filtering-boundaries` | `C1`, `R4-C1` | A targeted pretraining intervention reduces selected failures, but does not consistently improve other agentic safety evaluations. Keep the mitigation conditional. |
| `self-interested-auditor` | `C3a` | A constructed audit shows recognized errors can still be cleared; do not treat its sampling frequency as an ordinary audit rate. |
| `external-url-token-exposure` | `C2b`, `C3`, `C3a` | A real internal exposure and shared classifier blind spot are separated from the synthetic audit. Access, prevention, discovery and revocation remain different events. |
| `base-model-training-awareness` | `C3a2` | Training/evaluation-aware reasoning can appear before post-training; this alone does not establish successful concealment. |

The cards retain model access, human-supplied framing, selected prompts, denominators, grading and method differences. Text matching and the presence of a behavior in a base model are not assigned the causal strength of a controlled data ablation. The small-model filtering result for training-aware reasoning was inconclusive.

In the token incident, **about 2.5 days runs from exposure to revocation**, not from a known alert. Discovery timing and external deployment incidence are unspecified. The original classifier reasoning was not retained; the developer reproduced its behavior using the same configuration. Do not update `C3b` from this unknown response interval. Later security improvements and the developer's assertion that the incident would now be prevented are not independently certified.

Appendix C's dramatic long trajectories use selected low-probability prefills and simulated tool results. They are excluded as real deployment incidents and as ordinary-use prevalence. No operational attack details are added. Existing classifications and causal conditions are retained.

## New source: multi-agent governance

Read [Anthropic's original report](https://www.anthropic.com/research/multi-agent-governance), published **December 9**, and its [original appendices](https://assets.claude.com/370ca1b8e459f5a9ad719f95eaca28eddcc0edfd.pdf), especially Tables A1–A2 and C1. Internal events and controlled reproductions are distinguished. The shared API incident is one day in August; the information-cascade example is internal work during the summer. Controlled experiment dates are unspecified.

Add source `anthropic-multi-agent-governance` and cards `shared-resource-quotas` (`A1`) and `agent-information-cascades` (`A2`), with both connected to `A1-A2`. Previously the current context relied mainly on financial concentration and conceptual propagation analysis. These examples make local resource and information transmission concrete, alongside effective and ineffective interventions.

Quota tests use 50 same-model agents, eight simulated hours and a limited shared resource, with a partly stale alternative. People supply the effective routing rule. Appendix A gives 18 runs for Opus and six for the other models in the main conditions. The cascade tests use 30 sequential agents, deliberately seed the first four wrong judgments and compare the same 40 signal sequences. Appendix C averages positions 5–30: 1,040 agent turns per condition, not independent real incidents. Posting evidence alone helps Opus and Sonnet but not Haiku; permitting additional commentary is a different intervention.

The author reports concrete internal coordination failures, but these experiments do not establish social infrastructure dependence, malicious coordination, loss of recovery capacity or global damage. Retain `A1` limited/indirect and `A2` hypothesis: the map's essential-system conditions remain broader than the demonstrated tasks. `A2-A3` still separately requires failure of detection, isolation and recovery. No new probability or extinction inference is added.

## Eight due items: substantive reassessment

The initial freshness check found **eight due items**. Their explanations, conditions and counterexamples were compared with the primary evidence; dates are not renewed merely because an index or build was checked.

| Due ID | Primary material reread | Decision and reason |
| --- | --- | --- |
| `C3` | [Siren](https://safeguards.anthropic.com/2026/siren/), [AISI monitorability report](https://cdn.prod.website-files.com/663bd486c5e4c81588db7a1d/6b103e9e47687edbfa151591_Monitorability%20Trends%20Technical%20Report.pdf), new token incident | Retain prevention/discovery/recovery distinction. Layered defenses improve selected tests; revocation after an exposure does not establish prevention or permanent control loss. |
| `C3a` | Same originals; synthetic audit Appendix A | Retain the definition and tested evidence level; add two distinct examples. Shared blind spots and auditor self-interest are different mechanisms. |
| `C3a2` | [OpenAI cue intervention](https://alignment.openai.com/eval-production-behavior-gap/), Siren awareness analysis, new base-model experiment | Retain awareness versus concealment. Generic evaluation framing had no significant effect in the OpenAI intervention; objective-specific cues changed behavior in opposite directions. |
| `M2b2` | [September misuse report](https://www.anthropic.com/threat-intelligence-report-september-2026), conventional-weapons field-test account | Keep physical access separate from informational uplift and defensive failure. The field test apparently failed; there was no evidence of an operational device. This is not a biological-harm observation. |
| `M3-H` | Same report's scope, cyber cases and disruption | Keep harmful purpose, useful assistance, failed defense and widespread essential-function harm as joint conditions. Human target selection and provider intervention remain relevant. |
| `R4-C1` | [Automated alignment research](https://www.anthropic.com/research/automated-researchers-mitigate-alignment-failures) and new ablations | Add targeted improvement and null results. Held-out evaluation improvements do not establish persistent protection after extensive further RL or across unknown deployments. |
| `S1-S2` | [SIPRI section II](https://www.sipri.org/publications/2025/sipri-insights-peace-and-security/impact-military-artificial-intelligence-nuclear-escalation-risk), [Rivera et al. methods and limitations](https://arxiv.org/html/2401.03408v1) | Keep inadequate checking time/material as a condition. The original eight-agent wargame has no human oversight and does not measure human correction time or real-war incidence. |
| `W5-W8` | [Time-reallocation study §§2, 6.3](https://arxiv.org/html/2602.12695v1), [IMF original working paper, introduction](https://www.imf.org/-/media/files/publications/wp/2025/english/wpiea2025068-print-pdf.pdf) | Keep subsistence, discretion and activity opportunities separate. A survey of employed workers in May–June 2025 and a distribution model do not test wellbeing in a society without employment income. |

The AISI PDF reader failed, so the original PDF was retrieved and extracted locally. Reread the test access and simulation conditions, refusal exclusions and Appendix F monitor comparison. A stronger monitor rescoring fixed traces is not an adaptive attacker/defender trial. Siren's same-scenario tuning and task-completion cost remain relevant counterweights to its combined mitigation results.

Only the four due node clocks, their applicable evidence summaries, four due edges, and the newly supplemented `C1`, `C2b`, `A1`, `A2` / `A1-A2` are renewed. Existing source dates and unrelated clocks are unchanged. The map date identifies the latest incorporated review, not a whole-map certification.

## Daily coverage, corrections and deduplication

Opened all **19 daily watchlist entry points**: METR research/notes/blog/time horizons; AISI blog; OpenAI safety/research/deployment safety/alignment/misalignment reports; Anthropic alignment/research/threat intelligence/CVD/news/system cards/safeguards; DeepMind model cards/blog. Searched for corrections, independent follow-up and defensive improvements alongside failures. Searches did not establish independent replication of either new report; aggregations and search summaries were not used to confirm findings.

- METR's December 5 metric discrepancy and earlier investigation/fixed-task notes were already covered. No duplicate source or research card was added.
- AISI's December 8 Kimi comparison, December 7 influence experiments and December 2 monitorability report were already recorded; monitoring was substantively reread for the due nodes.
- OpenAI's December 8 update-aware report and December 2 Dots release were already covered. The inspected misalignment-report listing did not expose a new correction requiring a separate change.
- Anthropic's December 8 astronomy report, December 7 researcher judgment experiment, December 5 cryptography statement, December 4 loss analysis and earlier wellbeing/misuse items are already in prior records. The CVD page still shows its December 5 snapshot; do not renew its date from an unchanged counter. The system-card and safeguards indexes showed no additional unreviewed safety release.
- DeepMind's latest product/model entries, including Nano Banana 3 and the previously screened Live/CellGemma items, did not supply an additional verified change to these pathways.

This is a bounded daily editorial review, not an exhaustive literature search or independent replication.

## Bilingual and dependency review

Add **six bilingual explanation paragraphs**, **six research cards**, **two sources**, **two arrow-current additions**, an updated `A1` evidence summary and **one history entry**. No term or UI changes are needed: the new prose introduces pretraining data removal, shared resources and quoted evidence in place.

Generated reading exports and read the affected control/accident chapter introductions, standalone definitions and conditions, graph descriptions, connected arrows and current/news contexts. Preserve the `C1`/`C2`/`C3` conjunction, parallel ability/access conditions, alternative oversight branches, awareness/concealment distinction, and the conditions separating propagation from failed recovery. Acceleration dependencies retain the possibility of both stronger capabilities and better safeguards; unused story intro text is not treated as a displayed scene.

The companion JSON records **eight assessments for 58 changed/dependent units**. Fingerprints were refreshed after substantive source and context review. All previous records, source/card entries, history and translations are preserved; fresh dates are scoped to the items above.

## Validation

- `npm run check`: **81 tests passed**, plus content/locales, logic, version-matched editorial coverage, TypeScript and lint.
- `npm run build`: passed; **two routes** prerendered and **11 entry-point assets** checked.
- `npm run review:reading`: generated **119 stops, 76 nodes and 41 connections per language**; the affected contexts described above were inspected.
- `npm run check:freshness -- --date=2026-12-10`: **zero due, nine approaching within two days** in this unmerged draft. This date calculation is not a scientific correctness check and does not update main.
- Preservation assertions against the pre-edit snapshot: all **258 prior sources, 291 prior cards, 82 history entries and 177 prior review files** remain unchanged. Every previous history translation survives its index shift. Exactly **nine existing non-history English values** change: six appended explanation paragraphs, two appended arrow contexts and the A1 summary.
- Scope assertions verify exactly **eight node clocks, six evidence clocks and five edge clocks** changed. Existing source dates, current-route and safeguard clocks, classifications, causal conditions, stable IDs, topology and glossary are unchanged.
- New inventory: **260 sources, 297 cards and 83 history entries**, with **76 nodes and 41 connections**. Relative to main, this cumulative PR adds **196 sources, 229 cards and 57 history entries** and updates **44 bilingual explanations**.
- `git diff --check`: passed. The primary checkout remains clean. No browser/layout test or independent scientific replication is claimed.

GitHub CI is checked for the final pushed head and recorded in the PR description. The PR remains a draft for human review; no merge or deployment is performed.
