---
layout: post
title: "AI Sovereignty - Auditability and Traceability"
description: "Why auditability in AI-native delivery means reconstructing who decided what, on what evidence, from records the organisation owns: versioned artefacts, human decision records, evidential independence, Minimum Sufficient Evidence and run-time records in the IntDEx framework, read against GDPR Article 5(2), the AI Act logging and documentation duties and SLSA provenance, with a worked example."
date: 2026-12-16
author: Georgia Kali
slug: ai-sovereignty-auditability-and-traceability
permalink: /ai-sovereignty-auditability-and-traceability/
tags: ["AI Sovereignty", "IntDEx", "auditability", "traceability", "AI Act", "record-keeping", "provenance", "digital sovereignty", "public sector", "AI-native delivery"]
image: /assets/images/2026-12-16-ai-sovereignty-auditability-and-traceability.png
lang: en-GB
---

*Georgia Kali*

![Abstract illustration of a chain of linked artefact cards from intent to release, one marked with a human approval tick, a magnifying glass inspecting a link, and an audit ledger below, under an EU star arc]({{ '/assets/images/2026-12-16-ai-sovereignty-auditability-and-traceability.png' | relative_url }})

## The problem: a complete trail that proves nothing

When an AI engine writes the intent, the prompt, the code, the tests and the test report, it can also write a perfect trail linking them. Every requirement maps to a test, every test passes, every change has a tidy commit message. To an auditor this looks like traceability. It may only be internal consistency: if the model misunderstood the requirement at the start, it will misunderstand it consistently all the way down.

For a public organisation this is a sovereignty question as much as a quality one. Control means being able to reconstruct, years later and without the vendor's help, who decided what, on what evidence, and which model version produced which artefact. If the only account of the work is the engine's own summary, held in a provider's console, the organisation has handed over its memory along with its coding.

## What European law expects

Several instruments already assume that decisions can be reconstructed. The GDPR (Regulation (EU) 2016/679) makes the controller responsible for, and able to demonstrate, compliance with its principles (Article 5(2)), and requires records of processing activities (Article 30).

The AI Act (Regulation (EU) 2024/1689) is more specific for high-risk AI systems. Article 11 requires technical documentation. Article 12 requires that such systems technically allow the automatic recording of events (logs) over their lifetime, and Articles 19 and 26(6) require providers and deployers to keep the logs under their control for at least six months, unless other Union or national law provides otherwise. Article 18 asks providers to keep documentation available for ten years after the system is placed on the market or put into service.

These obligations attach to the system being delivered. They do not, by themselves, cover how an AI engine built it. Software supply-chain practice fills part of that gap: the SLSA specification defines provenance as verifiable information about software artefacts describing where, when and how they were produced.

## How IntDEx addresses it

The IntDEx framework (https://intdex.org) treats auditability as a property of the delivery process, not a report written at the end:

1. **Versioned artefacts.** Intent, prompts, model and engine configuration, constraints and governance context files are versioned. Release packages record prompt bundles, model versions, constraint versions and validation metadata.
2. **Decision records at every checkpoint.** Each record names the reviewer, role, decision, rationale, artefacts inspected, linked evidence, change severity and timestamp. The engine may create the entry, but only a human may set the human-validation field, and the reviewer must inspect the underlying artefacts, not the engine's summary of them.
3. **Evidential independence.** A claim of correctness counts only if its evidence comes from a source other than the model that did the work. Executed evidence, such as test results, build logs and HTTP responses, is the strongest kind.
4. **Minimum Sufficient Evidence.** A record is kept only if it drives an execution decision, meets an independent verification need, proves a governed decision or supports operation and reconstruction. Traceability matrices are generated on demand from identifiers and links rather than maintained by hand.
5. **Run-time records.** Where the delivered solution itself uses AI to make or support decisions about people, the build-time audit log is not enough. The solution must keep its own auditor-readable record of what it decided and whether a human reviewed it.

The GOVERNED conformance profile adds checkpoint records, evidence records and automated conformance checks; REGULATED adds retention and audit requirements.

## Research-style validation

**Problem.** Can an organisation reconstruct, without the engine or its provider, why a specific behaviour reached production?

**How IntDEx addresses it.** By linking each released change to versioned inputs, a human decision record and independent evidence, and by generating the trace rather than trusting a stored one.

**Worked example (illustrative only).** A hypothetical regional agency changes an income threshold in a housing grant service. Eighteen months later, a complaint asks why one applicant was refused. The trace generated for that release:

```text
TRACE  release 2.4.1   rule ELIG-07 (income threshold)
Intent      INT-112 v3    author: Analyst (human)
Constraint  CON-031 v2    legal basis ref; threshold source
Prompt      PB-ELIG v1.4  model and version pinned in bundle
Change      commit a91f3c  tier 2
Evidence    CI run 5521: exit 0 (executed evidence)
            boundary test: income = threshold -> refused
Checkpoint  DR-0448  Tester accepts evidence
            inspected: CON-031 v2, CI log 5521
            human-validated: yes (set by reviewer)
Release     DR-0451  approved by Delivery Manager
Runtime     case 7731: rule ELIG-07 applied
            human review: no (below review threshold)
```

The trace is assembled from identifiers, not narrated by the engine afterwards, and every link resolves to an artefact the agency holds. Nothing here is a measured result.

**Proposed evaluation criteria (not results).** Share of production changes whose trace resolves end to end without provider systems; share of checkpoint records that name the artefacts inspected; share of correctness claims backed by executed rather than model-generated evidence; and time to reconstruct a sampled decision in a periodic audit drill.

**Limitations.** A trace shows that a process was followed, not that it was right: a human can approve the wrong constraint with a flawless record. Records cost storage and attention, and retention periods have to be reconciled with data minimisation. Provider-side detail about model behaviour may not be available at all, so pinning a model version is only as reliable as the provider's own versioning. Independent case studies are still needed.

**Conclusion.** Auditability in AI-native delivery is the ability to answer "who decided, on what evidence" from records the organisation owns. A practical first step: pick one recent production change, try to rebuild its trace from your own repositories alone, and note every point where you had to ask the engine or the vendor.

## References

### IntDEx Framework

- IntDEx.org: [https://intdex.org](https://intdex.org)

### Other references

- European Parliament and Council (2016). Regulation (EU) 2016/679 (General Data Protection Regulation), Articles 5 and 30. *Official Journal of the European Union*. [https://eur-lex.europa.eu/eli/reg/2016/679/oj](https://eur-lex.europa.eu/eli/reg/2016/679/oj)
- European Parliament and Council (2024). Regulation (EU) 2024/1689 laying down harmonised rules on artificial intelligence (Artificial Intelligence Act), Articles 11, 12, 18, 19 and 26. *Official Journal of the European Union*. [https://eur-lex.europa.eu/eli/reg/2024/1689/oj](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)
- SLSA (Supply-chain Levels for Software Artifacts). *SLSA Specification v1.0: Provenance*. Open Source Security Foundation. [https://slsa.dev/spec/v1.0/provenance](https://slsa.dev/spec/v1.0/provenance)

AI was used for readability improvements.
