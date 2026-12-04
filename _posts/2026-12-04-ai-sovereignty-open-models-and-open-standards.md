---
layout: post
title: "AI Sovereignty - Open Models and Open Standards"
description: "Why openness in AI-native delivery must cover the delivery engine as well as the model: open, portable and licensed engine artefacts, reuse of established tooling and a tested open-model route in the IntDEx framework, read against the AI Act, EUPL, Think Open and the Interoperable Europe Act, with a worked example."
date: 2026-12-04
author: Georgia Kali
slug: ai-sovereignty-open-models-and-open-standards
permalink: /ai-sovereignty-open-models-and-open-standards/
tags: ["AI Sovereignty", "IntDEx", "open models", "open standards", "open source", "AI Act", "EUPL", "digital sovereignty", "public sector", "AI-native delivery"]
image: /assets/images/2026-12-04-ai-sovereignty-open-models-and-open-standards.png
lang: en-GB
---

*Georgia Kali*

![Abstract illustration of an organisation-owned repository of open plain-text artefacts with an open padlock, feeding both a hosted model and a self-managed open model under an EU star arc]({{ '/assets/images/2026-12-04-ai-sovereignty-open-models-and-open-standards.png' | relative_url }})

## The problem: lock-in hides in the engine, not only in the model

When public organisations discuss open models, the debate usually centres on the model weights: can we download them, run them ourselves and inspect them? That question matters, but in AI-native delivery it is only half of the picture. The other half is the delivery engine that surrounds the model: the prompts, constraints, context files, agent instructions, evaluation sets and checkpoint records that turn a general-purpose model into a team's way of building software.

If those artefacts live in a vendor's proprietary workspace format, a closed configuration console or an undocumented plugin store, the organisation is locked in even when the model itself is open. Leaving the vendor then means rebuilding the team's working method from memory. Floridi (2020) describes digital sovereignty as control: the ability to influence something and to check and correct deviations. Control over a delivery method that cannot be exported, read or reproduced elsewhere is limited.

## What Europe already says about openness

European policy gives public bodies clear signals. The Commission's Open Source Software Strategy 2020-2023, *Think Open* (European Commission, 2020), links open source and open standards to digital autonomy and asks the Commission to prefer open source where it is equivalent in functionality, cost and security. The European Union Public Licence (EUPL v1.2) gives public administrations a licence written for their legal context. The Interoperable Europe Act (Regulation (EU) 2024/903) requires public sector bodies to carry out interoperability assessments for trans-European digital public services, which favours formats and specifications others can reuse.

For AI specifically, the AI Act (Regulation (EU) 2024/1689) recognises open-source releases. Article 2(12) excludes AI systems released under free and open-source licences from the Regulation, unless they are placed on the market or put into service as high-risk systems or fall under Article 5 or Article 50. Article 53(2) relieves providers of general-purpose AI models released under such a licence, with their parameters made publicly available, of some documentation duties, but not where the model presents systemic risk. The Open Source Initiative's Open Source AI Definition 1.0 (2024) sets a stricter bar, requiring the freedom to use, study, modify and share the system, with access to the information and code needed to do so.

None of this tells a delivery team which files it must own, in which format, or how to prove it could switch.

## How IntDEx addresses openness

The IntDEx framework (https://intdex.org) separates two objects of sovereignty: the delivery engine's own artefacts, which the organisation can govern directly, and the specific model or provider instance in use, which depends on procurement and infrastructure choices. Openness is applied to each in a different way:

1. **Open, portable engine artefacts.** Prompts, constraints, context, documentation and licensing records are versioned in a repository under the organisation's control, in open, portable formats and under a recorded licence. Plain text formats such as Markdown and YAML can be read, diffed and reviewed without the tool that created them.
2. **Reuse of established tooling.** IntDEx defines required capabilities and controls rather than a specific implementation, so teams can meet them with simple files and scripts or with tools they already run, instead of adopting a framework-specific platform.
3. **A tested open-model route.** Where organisational policy and infrastructure allow it, the portability capability includes routing a delivery task to a locally hosted or self-managed model. The exercised result is recorded, not only the declared possibility.
4. **A conformance profile that names it.** The SOVEREIGN profile adds open and portable artefact formats, provider and jurisdiction records, portability exercises and a tested provider or model exit capability, so a claim of openness can be checked against a named profile and assessment date.

**Worked example (illustrative only).** A hypothetical regional agency maintains a permit application service with a hosted model and wants evidence that its delivery method is not tied to that provider.

```text
OS-03 v1  Open artefacts and open-model route   Owner: Architect
Engine artefacts: prompts, constraints, context, checkpoint records
Format: Markdown + YAML in agency-owned Git repository
Licence: EUPL v1.2 (recorded in LICENCE file)
Proprietary-only artefacts: none (export of tool settings checked)
Open-model route: self-managed open-weight model, EU data centre
Exercise: same change request run through both routes
  Checks: same constraints loaded, same tests and scans applied
  Outcome: both outputs passed the same deterministic checks;
  differences reviewed and recorded by a named Developer
Re-run: after any model, provider or engine-format change
```

The point is not that both models produce identical code; they will not. It is that the agency's method, rules and evidence travel with it, and that the open route has been tried once under the same checks. Nothing here is a measured result.

**Proposed evaluation criteria (not results).** Share of engine artefacts held in open, documented formats in an organisation-owned repository; share with a recorded licence; whether an open-model or self-managed route has been exercised and when it was last repeated; and the number of artefacts that exist only inside a vendor tool.

**Limitations.** Open weights do not guarantee open training data, and "open" is used loosely in the market; licences must be read, not assumed. Running a self-managed model needs skills, hardware and security work that smaller bodies may lack. Portable formats keep the method transferable but do not remove the effort of re-tuning prompts for a different model. Independent case studies are still needed.

**Conclusion.** Openness becomes a control when the organisation owns its engine artefacts in formats anyone can read, knows their licence, and has exercised an open-model route under the same checks as its usual one. A practical first step: list every artefact your delivery engine depends on and mark any that cannot be exported as plain text.

## References

### IntDEx Framework

- IntDEx.org: [https://intdex.org](https://intdex.org)

### Other references

- European Commission (2017). Commission Implementing Decision (EU) 2017/863 of 18 May 2017 updating the open source software licence EUPL to further facilitate the sharing and reuse of software developed by public administrations. *Official Journal of the European Union*. [https://eur-lex.europa.eu/eli/dec_impl/2017/863/oj](https://eur-lex.europa.eu/eli/dec_impl/2017/863/oj)
- European Commission (2020). *Open Source Software Strategy 2020-2023: Think Open*, C(2020) 7149 final. [https://commission.europa.eu/system/files/2020-10/en_ec_open_source_strategy_2020-2023.pdf](https://commission.europa.eu/system/files/2020-10/en_ec_open_source_strategy_2020-2023.pdf)
- European Parliament and Council (2024). Regulation (EU) 2024/903 laying down measures for a high level of public sector interoperability across the Union (Interoperable Europe Act). *Official Journal of the European Union*. [https://eur-lex.europa.eu/eli/reg/2024/903/oj](https://eur-lex.europa.eu/eli/reg/2024/903/oj)
- European Parliament and Council (2024). Regulation (EU) 2024/1689 laying down harmonised rules on artificial intelligence (Artificial Intelligence Act), Articles 2(12) and 53(2). *Official Journal of the European Union*. [https://eur-lex.europa.eu/eli/reg/2024/1689/oj](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)
- Floridi, L. (2020). The fight for digital sovereignty: What it is, and why it matters, especially for the EU. *Philosophy & Technology*, 33(3), 369-378. [https://doi.org/10.1007/s13347-020-00423-6](https://doi.org/10.1007/s13347-020-00423-6)
- Open Source Initiative (2024). *The Open Source AI Definition 1.0*. [https://opensource.org/ai/open-source-ai-definition](https://opensource.org/ai/open-source-ai-definition)

AI was used for readability improvements.
