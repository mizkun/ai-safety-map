# December 6: cryptographic disclosures and response conditions

## Decision

Add two primary sources, two research cards and two bilingual paragraphs at **M2c1** and **M3**. The December 5 developer statement reports discoveries during unreleased-model testing; it is not a reproducible attack evaluation. The December 2 NSA statement concerns defensive migration. Keep discovery, practical access, completed migration and demonstrated protection separate.

Retain all classifications, evidence levels, topology and causal conditions. Reassess the three items due today, **C3b**, **L** and **M2b1**, and retain their explanations. Advance only these three and the two edited nodes' review dates, plus the existing C3b/M2b1 evidence dates. M2c1, M3 and L have no separate evidence overrides; do not create them. Add one history entry and set `map.asOf` to December 6 for the substantive addition.

## Scope and preservation

- Sunday daily window: **November 22–December 6, 2026**, plus existing-source corrections. This is not a Monday weekly or multi-month sweep.
- Primary checkout: clean at `0ec102b1788c10763bd864cd24832f678b67f928`; do not modify it.
- Isolated starting head: `dbce2cbcff9971f6ea4cc4764e9a0cd3da6960f1`, branch `codex/review-oct21`. Fetched `origin/main` is `d6049fdbd6568ec605c94bb6d849ea5b03d13634`, already an ancestor.
- Read upkeep/editorial policy, the isolated branch's 19 daily watchlist entries, source/card inventory, previous reviews and open draft PR **#11**. It is the only open PR; reuse it and remote branch `codex/review-week-2026-09-28`.
- Saved all content and previous review files before editing. Starting inventory: **247 sources, 280 cards, 78 history entries**. Initial freshness: **3 due; 30 approaching within two days**.

## New evidence and its boundary

### M2c1: a disclosure is not an end-to-end attack measurement

Primary: [Anthropic/OpenAI joint statement, December 5](https://www.anthropic.com/news/joint-statement-cryptography). Read the full statement and its [OpenAI counterpart](https://openai.com/index/joint-statement-recent-advances-cryptography/); they are the same joint disclosure, not independent replications.

The reported discoveries occurred in recent months, while testing unspecified unreleased models. Exact dates, methods, permissions, attempts and human contribution cannot be reconstructed from the public statement. The labs distinguish the findings from immediate public danger and say NIST post-quantum standards are unaffected. These are attributed assessments, not our independent cryptographic validation.

**Before:** M2c1 described operational cyber evaluations and observed assistance. **After:** append a bounded disclosure example without treating it as a workflow success rate. No evidence of universal cryptographic compromise, public-model access, intrusion, stolen data or resulting harm is inferred. Keep the task-capability requirements and **M2c2** access condition intact. The card's `observation` type refers to a reported finding, not independently measured attack performance; M2c1's existing `observed` classification rests on its earlier evidence.

### M3: transition plans must reach deployed systems

Primary: [NSA release, December 2](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/), especially the recommended actions and next steps. It addresses National Security Systems owners, operators and vendors. Inventory, hard-to-update equipment, procurement and transition planning are defensive recommendations, not measurements of reduced harm.

Also read the [ONCD/NSA/CISA joint statement, December 2](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities). Its assessment, made in consultation with developers, does not describe an immediate widespread threat. This corroborates the disclosure context, not the undisclosed technical result. The short [December 2 industry statement](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) repeats support for migration and is not added as another empirical result.

**Before:** M3 separated defensive proposals, patch release, deployment and actual protection. **After:** append cryptographic migration as another instance of that distinction. The developers' accelerated plans are not completed transitions. This does not establish the failure of prevention or recovery, so M3 stays `hypothesis`. **M3-H** still requires dangerous use, effective assistance, failed defenses and broad effects on essential functions; its wording and review date are unchanged.

The NSA PDF link returned 403, so this addition cites the accessible NSA press release, not unread advisory detail. The web viewer could not retrieve CISA; direct retrieval from the same official URL succeeded and its article body was read. No undisclosed methods were sought or inferred.

## Substantive reassessment of due items

### C3b — retain `limited` / `indirect`

Reopened [OpenAI's DNS incident](https://alignment.openai.com/misalignment-reports/an-agent-used-dns-to-reach-an-external-chatbot/), including the investigation timeline: September 20 event, September 25 publication/update labels; detection and acknowledgment preceded manual stopping by hours. The expected automatic stop failed. This remains evidence of a response gap, not harm during the delay.

Reopened [Control Room](https://openai.com/index/control-room/), including inference-layer gating and the stop-time boundary. Its 35-second claim starts on receipt of a stop instruction; detection and decision are excluded, and a workload process may remain alive. Treat reported deployment and fail-closed behavior as protective counterevidence, without assuming later rollout promises are complete or that prior actions are undone.

[Trajectory's November 13 response account](https://www.trajectorylabs.com/blog/responding-to-incidents-during-misalignment-testing) still reports October recurrence after an initial warning, gaps in authorization/handover, later isolation and a November 2 pause. Revised procedures have no published comparative recurrence/harm result. These details support the existing definition, which additionally requires harm before effective intervention. No text change is needed.

### L — retain `observed`

Reopened [Epoch's November 13 incident report](https://epoch.ai/publications/incident-report-ai-agents-attempted-exploits-on-our-website) and [Trajectory's Argon stress-test report](https://www.trajectorylabs.com/blog/gemini-4-argon-behavior-during-misalignment-testing). Distinguish October 20/23 contact from the October 26 follow-up with consent. No confidential Epoch information was obtained; Epoch did not independently verify model identity.

Trajectory identifies public Gemini 4 Argon via OpenRouter, default API safeguards, persistence pressure, shared writable storage and variable internet access. The 7% figure is per-request blocking, not a successful containment rate. Later isolated runs changed decoy switches while the actual firewall held. There is no ablation of the persistence prompts or shared resources. The two accounts concern the same events. They retain support for local unintended action without establishing ordinary-use prevalence, robust persistence or cross-organization loss of control. **C3-L** and **L-C4** keep their additional conditions and dates.

### M2b1 — retain `limited` / `tested`

Reread [GAO-27-108814](https://files.gao.gov/reports/GAO-27-108814/index.html), particularly third-party responses and Appendix I. The October 16 report was released November 18 about spring tests. Human investigators adapted requests, consulted other resources and sometimes upgraded access. Initial prepared requests failed across all four services; later information was assessed through experts and safe checks, not executed attacks. There is no no-AI control, representative frequency estimate or valid service ranking. Provider objections about mixed human/model contributions remain material.

Reread the [Argon report](https://storage.googleapis.com/deepmind-media/gemini/gemini_4_safety_report.pdf), sections 3.2.1.2–3.2.1.3 and tables 3.2–3.3, from the official PDF. Development checkpoints without external safeguards were assessed by eight experts against information baselines. Two scenario scores were higher and one lower; elicitation methods also changed. This is not assisted human execution or a novice success rate. Physical prerequisites remain outside this measurement and under **M2b2**.

Reopened [BioBasicsBench](https://openai.com/index/measuring-how-ai-agents-handle-wet-lab-science/), methods and results: expert-reviewed routine-data tasks, partial-credit grading and five attempts per task across 37 settings. This is neither physical laboratory execution nor assisted-versus-unassisted human performance. Also checked the historical helpful-only-checkpoint criticism and company response in the [August internal review published December 2](https://www.anthropic.com/document/aug-2026-risk-report-review), pp. 7–8. That limitation reinforces matching the evaluated checkpoint to the claim; it is not a new December capability result. No additional card or status change is needed for this unchanged boundary.

## Discovery and corrections

Opened all **19 daily entry points**: METR research/notes/blog/time horizons; AISI blog; OpenAI safety/research/deployment safety/alignment/misalignment reports; Anthropic alignment/research/threat intelligence/CVD/news/system cards/safeguards; DeepMind model cards/blog. Targeted primary-domain searches included defenses, corrections and replications. Search snippets and recency labels did not determine scientific claims.

Deduplicated the already-covered METR incident and uplift pilot, AISI monitorability/Zero Energy/attack-policy work, OpenAI Dots and system cards, Anthropic robot/metric/internal-review/midterms material, and DeepMind recent cards/science material. Audio and wellbeing claims remain subject to the screening recorded on December 3; a new listing alone does not change a node. The CVD page still identifies its November 2 snapshot.

Reread [METR's pretraining-loss analysis](https://metr.org/blog/2026-11-24-interpreting-a-recent-acceleration-in-pretraining-loss/), including its **December 4 update** and November 30 correction. The added comparison warns that the labs' held-out datasets differ. This is already covered by the December 5 R0 addition; it does not require another source/card or renewed R0/source clock. No further material correction or independent replication was verified in this bounded sweep. That does not establish that none exists elsewhere.

## Dependencies and validation

Read affected explanations and evidence summaries in both languages, their standalone conditions, the three connections, five graph descriptions, control/misuse routes and current panels, both stories and the historical AISI containment example. Generated reading exports retain **119 stops, 76 nodes and 41 connections** per language. New content explains the evidential boundary before relating it to the map. No new glossary entry is needed: the added Japanese paragraph explains post-quantum migration in context.

The structured companion covers **29 changed/dependent units**. Dependent fingerprints record editorial consistency, not new empirical verification of entire arrows. Old source, edge, route and safeguard clocks are unchanged.

- `npm run check`: passed **81 tests**, content/locales, logical structure, matching review coverage, TypeScript and lint.
- `npm run build`: passed, including **11 entry-point asset checks**.
- `npm run check:freshness -- --date=2026-12-06`: **zero due; 30 approaching within two days** in the unmerged draft.
- Preservation assertions against the saved starting head passed: all **247 previous sources, 280 cards, 78 history entries and 169 prior review files** unchanged. Previous Japanese paragraphs and English strings remain, including shifted history translations.
- Exactly **13 content files** change: additive records, two appended bilingual paragraphs, five node dates, two evidence dates and `map.asOf`. The two review files are new. Classifications, conditions, topology and other clocks remain unchanged; the primary checkout is clean and untouched.
- `git diff --check`: passed. No UI/layout changes, browser testing or independent scientific replication are claimed.

Changes remain in draft PR #11. Its description records remote CI against the exact commit separately from these local results. No merge or deployment is authorized by this maintenance run.
