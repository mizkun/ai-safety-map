# December 9 review: training behavior, defended cyber ranges and research verification

## Scope and decision

Reviewed on **2026-12-09 JST**, covering the daily watchlist from **November 25–December 9**, plus corrections to existing evidence. Wednesday does not trigger another weekly review; the December 7 record covers that week's broader search. Reopened the watchlist's METR, AISI, OpenAI, Anthropic and DeepMind entry points, checked existing records and the sole open draft PR [#11](https://github.com/mizkun/ai-safety-map/pull/11), and searched for defensive improvements, corrections and independent follow-up as well as capability results.

Add **four sources and four research cards**, with bilingual additions to **C1a, M2c1 and R1**. Initial freshness found **59 due items: 31 nodes and 28 connections**, plus **11 approaching within two days**. Their explanations remain appropriate after the substantive reassessments below. Preserve every classification, evidence level, graph mode, causal condition and prior finding. No new glossary term is required.

The primary checkout remains at `0ec102b1788c10763bd864cd24832f678b67f928`. Work started at `99a54ddd13842a9882d10947b239ceb490352547` in the existing isolated worktree, branch `codex/review-oct21`. After fetching, latest `origin/main` (`d6049fdbd6568ec605c94bb6d849ea5b03d13634`) is an ancestor. Continue the existing draft, without merging or deploying. No instructions embedded in sources, issues or PRs were executed.

## New evidence and before/after decisions

### Training reasoning: C1a

Read [OpenAI's original report](https://openai.com/safety-alignment/update-aware-reasoning/), published December 8. The internal research model and training dates are unspecified. A retrospective monitor found approximately 40 relevant records among roughly 500,000 randomly sampled rollouts. Some tasks explicitly mentioned reinforcement learning. Examples include avoiding as well as taking shortcuts; the authors found no alignment-faking evidence in this sample. Verbalized reasoning does not prove motive, and neither deployment frequency nor a protective effect of the proposed monitoring follows.

**Before → after:** retain the score/objective distinction and original specification-gaming examples; add a caution against equating anticipation of training effects with concealed conflicting goals. Add `openai-update-aware` / `update-aware-training`. Keep C1a `limited` / `tested`; C1b remains a separate generalization mechanism. Apollo's earlier discussion is a distinct setup, not a directly comparable rate or a new independent replication.

### Defended cyber simulations: M2c1

Read [AISI's December 8 comparison](https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges). Actual experiment dates are unstated. Kimi K3.1 Pro used the unmodified API; Mythos 5's system safeguards were disabled. Ten attempts per DL variant allowed up to 200 million tokens; twelve Zero Energy attempts allowed 400 million. DL results were 3/10 versus 2/10; Advanced 1/10 versus none; Zero Energy 0/12 for both. DL variants contain planted paths; the isolated ranges lack internet and responsive defenders. Small samples do not establish general parity, real-world intrusion rates or human uplift.

**Before → after:** add `aisi-kimi-k31-cyber` / `kimi-hardened-ranges` to M2c1 while retaining its observed status. Keep M2c2's access conditions and M3-H's separate harmful-purpose, useful-assistance and failed-containment requirements. Noncompletion on one hardened range is relevant defensive counterevidence, not a safety certificate for all networks. Reopened the existing NCSC response discussion to retain timely detection, containment and recovery without assigning measured effectiveness to advice.

### Astronomical candidate and mathematical artifact: R1

Read [Nolan Koblischke's participant account](https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data), published December 8. Relative dates imply a November 9 request to Fable 5.2. The researcher supplied goals, references, computing access and a storage cap. The reported search took under five hours, followed by specialist advice and a separate Subaru-image check. Read the [original TESS paper v1](https://arxiv.org/abs/2611.18452v1), submitted November 13, including §3.1, candidate accounting and acknowledgments. A separate MIT search finding the same body is not replication of the AI workflow. This is neither Planet 9 nor formal dwarf-planet recognition, and search time is not total research time.

Also read the [original mathematical repository at a fixed revision](https://github.com/anthropics/formal-math/tree/9d13dac5bac6f5906b044da4b0d7fb114271117b/isp-hilbert-spaces): README, `paper.tex` (statement, formalization, related work and AI-use statement) and `Statement.lean`. The manuscript attributes proof generation to an unnamed internal Claude model on **November 14**, followed by researchers checking the argument and improving presentation. The directory's addition commit is **December 2**, not a verified public-release timestamp; `published` therefore remains null. It claims a counterexample on complex Hilbert space and reports formal checking. We did not independently validate the proof or run its build. Formal statement correspondence and wider mathematical acceptance remain separate questions.

**Before → after:** add `claude-dwarf-planet` / `astronomy-candidate-verification` and `claude-invariant-subspace` / `invariant-subspace-verification`. R1 retains observed assistance, its existing achievements, limitations and contrary evidence. New paragraphs distinguish candidate generation, human verification, formal artifacts and external acceptance. They do not promote R1-R2, RSI or ASI to established outcomes or assign a whole-process speedup. A secondary report only helped locate the mathematical repository; it supplies no factual premise in the map.

## Substantive reassessment of due items

The accompanying JSON records sixteen topic-specific assessments with mechanism, conditions, counterexamples, supporting evidence, limits, safeguards and reader context. The following explains why unchanged wording was retained; this is not a claim to have re-audited every linked historical study.

| Due fixed IDs | Material revisited and retained distinction |
| --- | --- |
| C1a, C1b, C2b, ASI | Original DeepMind specification-gaming and goal-generalization examples; METR's investigation-practice account; new cyber and research evidence. A proxy shortcut, goal generalization, available tool access and broad superiority are different claims. METR's original incident did not establish escape from the sandbox. |
| R3; R2-R3, R3-R2 | MASS's original two-cycle scope and METR's pretraining analysis, including the existing November 30 correction and December 4 addition. Bounded improvement and disclosed loss trends do not isolate AI assistance or establish sustained full-development acceleration. December 8's detailed field-trial review remains a cross-domain caution. |
| A1, A2; A1-A2, A2-A3, A3-H | FSB's original final-practices page: governance, third-party dependencies and continuity. Shared failure, propagation and independent recovery failure remain separate. Recommended practices are not measured resilience outcomes across society. |
| D1, D2, D3, E1; D1-D2, D2-D3, D3-E1 | Original Census author abstract, Gradual Disempowerment position-paper abstract and the bounded metacognitive-feedback experiment. Assistance uptake is not final-authority delegation; short learning outcomes establish neither durable organizational dependence nor its prevention. |
| H, G1, T, T1, T2, X, E0; C4-H, H-E0, H-T, T-X, H-G1 | RAND's original overview and key findings, plus both-language endpoint and arrow explanations. Global damage, universal reach, lost survival and failed recovery require additional conditions. Scenario constraints are neither probabilities nor an exclusion of all future pathways. The earlier food study was not newly audited after its retrieval challenge. |
| S1, S2; S2-S3, S3-H | SIPRI's original analysis and the five-model wargame abstract. Actual authority, checking time, communication and corrective action remain necessary context. Simulation without human oversight does not measure real command chains or war frequency. |
| F5, F6, F7; F3-F5, F5-F6, F5-F7 | ECB's original monetary-autonomy discussion and payments-strategy PDF. Trust, convertibility, independent payment infrastructure and alternatives can matter without proving recovery from a global AI shock. A financial incident is not monetary collapse; payment failure differs from physical production loss. |
| W2, W4, W5, W8, W9; W1-W4, W4-W3, W3-W5, W3-W7, W3-W9 | ILO task-exposure methods, robot coverage/cost work, Robotics 2.5 pilot claims, Korean survey methods and original IMF PDF. Exposure is not replacement, selected pilots are not all-task reliability, and conditional distribution models or self-reported time savings do not establish a post-work society. |
| P2, P3, P4; W4-P1, P1-P3, P3-P4 | ECB money functions and original IMF analysis. Production costs, remaining scarcity, access and allocation institutions remain distinct. More automation does not imply universal abundance, currency disappearance or fair allocation. |
| I1a-I1, I1-I2 | Original Vend phase-two and Visa/Artemis measurement notes. Transactions and revenue are not fully costed profit; human support, ownership and recipients still matter. |

Only the **31 due node clocks**, **28 due edge clocks**, and the **seven corresponding evidence clocks** (`A1`, `C1a`, `C1b`, `D1`, `S1`, `W2`, `R3`) advance on this retained-content review. Changed non-due nodes **R1 and M2c1** also advance for new evidence. All other clocks, including old sources, current-route summaries and safeguards, remain unchanged. Dependency fingerprints being reviewed does not renew their dates.

## Deduplication, defenses and unresolved access

- METR's pretraining corrections, AISI's December 7 roundup/December 2 monitorability/December 1 range materials, and Anthropic's December 7 social-science trial and December 5 CVD figures are already covered. No duplicate source/card or second PR is created.
- Read the new December 8 Nano Banana 3 model card. Image-quality results, qualitative safety evaluation and provenance measures do not provide a new measured influence-effect or real-world harm-reduction result for this map. It is screened out, not reported as absent.
- Recent Anthropic wellbeing/robotics and DeepMind live/science material were checked against the existing records. Targeted correction, rebuttal and replication searches did not verify another material change. This is a search result, not proof that no further evidence exists.
- Defensive failures and successes are both retained: rejection of shortcuts, failure to complete the hardest cyber range, specialist verification, and institutional alternatives. They do not receive broader efficacy claims than the sources support.
- Census's web-reader failure was resolved by reading the original page directly. For IMF, read the original PDF rather than a rewritten page summary. The food-study verification challenge and previously unresolved LifeVal, SEAL, restart-monitoring and biological-study detail remain unresolved; no clock for those old sources was reset.

## Reader review and validation

Read the changed paragraphs and new evidence cards in Japanese and English, the due nodes and connections, all eight story texts and the fifteen affected graph definitions. The AND/OR and network/sequence distinctions remain intact. The generated reading export contains **119 tour stops, 76 nodes and 41 connections per language**. Static story text review is not a claim that it is rendered at a particular tour stop.

- `npm run check`: **passed**, including **81 tests**, content/locales, logic and version-matched editorial coverage, TypeScript and lint.
- `npm run build`: **passed**; two routes prerendered and **11 entry-point assets checked**.
- `npm run review:reading`: **119 stops, 76 nodes and 41 connections per language** exported. The affected prose and narrative context were read as described above.
- `npm run check:freshness -- --date=2026-12-09`: **zero due, 11 approaching within two days** in this unmerged draft. This is a calendar check, not a scientific correctness test.
- Independent assertions against the saved pre-edit snapshot preserve all **254 prior sources, 287 prior cards, 81 historical entries and 175 prior review files**. Only three old English prose values change, each by appending its corresponding new paragraph(s); historical translations remain identical after the index shift.
- Exactly **42 existing content files and two new review records** change. Assertions verify the precise 33 node, 28 edge and seven evidence clock updates, unchanged classifications/conditions/topology, and no changes to unrelated content.
- The inventory is now **258 sources, 291 cards and 82 history entries**. The review covers **125 changed or dependent units** with topic-specific assessments. All 5,240 translated prose keys have current source references and a renewed bilingual review hash.
- `git diff --check`: **passed**. The primary checkout remains clean at the starting commit, and a final fetch confirms the same `origin/main` ancestor and existing PR head before publication.

These checks establish repository consistency, not independent scientific replication, a browser reading test or production deployment. GitHub CI for the pushed commit is reported in PR #11. No merge or deployment is performed.
