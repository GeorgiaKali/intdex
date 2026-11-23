---
layout: post
title: "AI-Native Development Framework for European Public Organisations (AI SDLC - Human Oversight as an Enforceable Control)"
description: "Why \"a human reviews it\" is not oversight until the review is mandatory, attributed, recorded and able to stop work, and how IntDEx scales review effort to risk, with a worked example."
date: 2026-11-22
author: Georgia Kali
slug: ai-sdlc-human-oversight-enforceable-control
permalink: /ai-sdlc-human-oversight-enforceable-control/
tags: ["AI SDLC", "IntDEx", "human oversight", "AI-native delivery"]
image: /assets/images/2026-11-22-ai-sdlc-human-oversight-enforceable-control.png
lang: en-GB
---

## AI SDLC - Human Oversight as an Enforceable Control

*Georgia Kali · 22 November 2026 · AI SDLC series, IntDEx framework*

![Abstract illustration of a glowing hexagon on a star field splitting into three coloured risk-tier routes: green with one marker and one reviewer, amber with two markers and one reviewer, and red halted by a stop sign before two reviewers, each route passing a checkpoint and ending at a checked document, with the EU flag in the corner]({{ '/assets/images/2026-11-22-ai-sdlc-human-oversight-enforceable-control.png' | relative_url }})

**Why "a human reviews it" is not oversight until the review is mandatory, attributed, recorded and able to stop work, and how IntDEx scales review effort to risk**

## The problem: oversight that exists only on paper

Almost every AI policy says that humans stay in control. In AI-native delivery that promise is easy to write and hard to keep. An engine can produce a feature, its tests and a tidy summary in minutes. A reviewer who skims the summary and clicks "approve" provides the appearance of oversight, not its substance: nobody can later show who decided what, on which evidence, or whether a "no" would have stopped the work.

Human-automation research explains why intentions are not enough. Parasuraman and Manzey (2010) describe complacency and automation bias as attention problems that affect experts as well as novices and are not removed by simple practice. Goddard, Roudsari and Wyatt (2012) found automation bias across many decision-support settings. Bainbridge (1983) noted the irony that automation erodes the very skills humans need to supervise it. For public bodies, Green (2022) argues that human-oversight policies for government algorithms often give false comfort, because people frequently cannot perform the oversight assumed.

Article 14 of the EU AI Act (Regulation (EU) 2024/1689) names the same risk: overseers of high-risk systems must be able to remain aware of automation bias, override outputs and stop the system, with measures commensurate with risk, autonomy and context of use.

## What IntDEx asks for

The IntDEx framework (https://intdex.org) treats human augmentation as implemented only when it is a checkpoint, recorded in a machine- and human-readable log, and verifiable. Four elements make that concrete.

**1. Mandatory checkpoints.** The engine may not proceed on its own in defined situations. These include major intent changes; significant changes to user-visible behaviour, business rules or data contracts; anything touching security, privacy or personal data; schema changes; major releases; cost or risk threshold breaches; and any case where the engine cannot validate its own output.

**2. Named accountability.** Each checkpoint belongs to a role: the Delivery Manager owns scope, release and escalation, the Architect security, privacy and compatibility, the Tester acceptance of validation evidence. The engine holds no approval authority for major checkpoints.

**3. A decision record.** Every checkpoint records reviewer, role, decision, rationale, artefacts inspected, linked evidence, severity and timestamp. The engine may open the entry but must never fill in the human-validation field. Reviewers must inspect the underlying artefacts, not the engine's own description of them.

**4. A blocking rule.** Unresolved checkpoints build up as debt. When unvalidated high-severity checkpoints exceed the threshold in the engine manifest, the engine must stop and report the blocking condition.

**Risk-tiered intensity.** Weighting every checkpoint equally slows delivery and invites rubber-stamping, so IntDEx assigns a tier to each change, not to each team. **Tier 1 (standard)** changes touch no personal data, security boundary or regulatory exposure and are reversible within one release; routine checkpoints may use time-boxed asynchronous review. **Tier 2 (elevated)** changes affect personal data, authentication, a schema, a public API or a cost or risk threshold; review is synchronous and blocking. **Tier 3 (critical)** changes affect a regulatory classification, a sovereignty constraint or safety-relevant behaviour; a second named reviewer is required and the change is automatically included in the next re-sampling cycle. The preparer proposes the tier and the accountable role confirms it; consistent down-tiering is a finding, not an optimisation.

**Designing against reviewer failure.** The reviewer is also a failure mode, which may worsen as the engine improves, because confident, well-formatted output is harder to challenge. It names automation bias, initial bias (anchoring on the engine's conclusion; compare Tversky and Kahneman, 1974) and the loss of skills in teams that no longer produce artefacts themselves. The responses are structural: acceptance criteria are confirmed before implementation exists, approved checkpoints are re-sampled by someone other than the approver, and a zero rejection rate is investigated, not celebrated.

## Research-style validation

**Problem.** How can a public organisation make oversight of AI-native delivery real, auditable and proportionate without stalling delivery?

**How IntDEx addresses it.** By making oversight owned, recorded and blocking, scaling intensity to each change's risk, and auditing reviewers as well as the engine.

**Worked example (illustrative only).** A hypothetical municipal team uses an AI delivery engine to update a parking-permit service:

```text
CHG-41  Button label wording         Tier 1  async review, 48h window
CHG-42  New field: vehicle owner ID  Tier 2  Architect, blocking
CHG-43  Automated permit refusals    Tier 3  Delivery Manager + Risk Manager
CHK     High-severity open: 3 / manifest limit 2 -> ENGINE HALTED
```

CHG-42 adds personal data, so no asynchronous window. CHG-43 could affect people's rights and needs two named reviewers. Open high-severity checkpoints exceed the manifest limit, so the engine stops until humans decide. Nothing here is a measured result.

**Proposed evaluation criteria (not results).** Share of mandatory situations with a decision record; share of records naming inspected artefacts; tier-assignment disagreements found during re-sampling; overturn rate in independent re-sampling; and time spent on blocking review per tier.

**Limitations.** IntDEx does not claim that human checkpoints reliably catch machine errors. It claims that a recorded, attributed and inspectable checkpoint can be audited, whereas informal review cannot. Tiering depends on honest impact declarations, small teams may lack a second reviewer, and recorded rationale can be superficial. Independent case studies are needed.

**Conclusion.** Oversight that cannot stop work is commentary; IntDEx makes it a control. A practical first step: list your mandatory checkpoint situations, name an owner for each, and set a manifest limit that actually halts the engine.

## References

### IntDEx Framework

- IntDEx.org: [https://intdex.org](https://intdex.org)

### Other references

- Bainbridge, L. (1983). Ironies of automation. *Automatica*, 19(6), 775-779. [https://doi.org/10.1016/0005-1098(83)90046-8](https://doi.org/10.1016/0005-1098(83)90046-8)
- European Parliament and Council (2024). Regulation (EU) 2024/1689 laying down harmonised rules on artificial intelligence (Artificial Intelligence Act), Article 14. *Official Journal of the European Union*. [https://eur-lex.europa.eu/eli/reg/2024/1689/oj](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)
- Goddard, K., Roudsari, A., & Wyatt, J. C. (2012). Automation bias: A systematic review of frequency, effect mediators, and mitigators. *Journal of the American Medical Informatics Association*, 19(1), 121-127. [https://doi.org/10.1136/amiajnl-2011-000089](https://doi.org/10.1136/amiajnl-2011-000089)
- Green, B. (2022). The flaws of policies requiring human oversight of government algorithms. *Computer Law & Security Review*, 45, 105681. [https://doi.org/10.1016/j.clsr.2022.105681](https://doi.org/10.1016/j.clsr.2022.105681)
- Parasuraman, R., & Manzey, D. H. (2010). Complacency and bias in human use of automation: An attentional integration. *Human Factors*, 52(3), 381-410. [https://doi.org/10.1177/0018720810376055](https://doi.org/10.1177/0018720810376055)
- Tversky, A., & Kahneman, D. (1974). Judgment under uncertainty: Heuristics and biases. *Science*, 185(4157), 1124-1131. [https://doi.org/10.1126/science.185.4157.1124](https://doi.org/10.1126/science.185.4157.1124)

AI was used for readability improvements.
