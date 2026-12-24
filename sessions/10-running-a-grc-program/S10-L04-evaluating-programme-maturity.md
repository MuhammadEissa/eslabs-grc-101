# S10-L04 — Evaluating programme maturity

## Overview

Sooner or later a board member asks: "How good are we, really, and how good do we need to be?" Compliance status alone cannot answer it, because an organisation can pass an audit and still run its GRC activities in a fragile, person-dependent way. This lesson shows you how maturity models describe the rigour of a programme, how to rate maturity on evidence instead of optimism, and how to turn the gap between current and target maturity into a roadmap.

## Learning objectives

- **GRC101-S10-O3** Evaluate programme maturity against a maturity model

## 1. Maturity, compliance and effectiveness are different questions

A **maturity model** is a structured scale of levels that describes how established, consistent and self-improving an organisation's practices are, used to assess the current level, set a target and plan improvements. **Maturity** is the level an organisation reaches on such a scale.

Three questions are often confused:

| Question | What it asks | Typical evidence | Example answer |
|---|---|---|---|
| Compliance | Do we meet this requirement? | Requirement-by-requirement assessment, audit report | "We meet 41 of 45 requirements" |
| Effectiveness | Do our controls actually reduce the risk? | Control tests of operating effectiveness, incidents, KRIs | "Access reviews ran in four of four quarters and found 12 leavers" |
| Maturity | How established, consistent and self-improving are our practices? | Documented processes, repeatability across units, measurement, improvement records | "Risk assessment is defined and repeated group-wide, but not yet measured" |

They influence each other but do not move together. A small clinic can be compliant with a short list of requirements while every process depends on one person: compliant, but immature. A large bank can have well-defined processes that are tested yearly and still miss a new regulation: mature in most areas, non-compliant on one point. A board needs all three answers.

## 2. Two published models you already know

**NIST CSF 2.0 Tiers.** Session 06 taught the **CSF Tier**: one of four levels that describe how rigorous an organisation's cybersecurity risk governance and management practices are: Partial (Tier 1), Risk Informed (Tier 2), Repeatable (Tier 3) and Adaptive (Tier 4).

| Tier | In short (from NIST's notional illustration) |
|---|---|
| 1 Partial | Strategy applied ad hoc; limited awareness of cybersecurity risk; unaware of supplier risks |
| 2 Risk Informed | Practices approved by management but not organisation-wide policy; awareness exists, approach not organisation-wide |
| 3 Repeatable | Practices formally approved as policy and regularly updated; organisation-wide approach; consistent monitoring |
| 4 Adaptive | Organisation-wide approach that adapts from lessons learned and indicators; risk management part of the culture |

Remember two points from Session 06. NIST says Tiers "should complement an organization's cybersecurity risk management methodology rather than replace it". And Tier 4 is not automatically the right target: moving to a higher Tier is encouraged when risks or mandates are greater, or when a cost-benefit analysis supports it.

**COBIT 2019 capability and maturity.** COBIT 2019, from Session 02, rates each process on **capability levels from 0 to 5**, based on the CMMI performance management scheme. ISACA describes the capability level as "a measure of how well a process is implemented and performing". COBIT 2019 also uses **maturity levels** for focus areas, which reflect how well a group of processes reaches a given capability level. COBIT is detailed and process-by-process; it suits organisations that already manage IT with COBIT. ISACA has since released COBIT 7, so state the version you use; Session 02's note on COBIT 7 applies here too.

## 3. A course maturity scale for a GRC programme

CSF Tiers describe the organisation's cybersecurity risk governance and management as a whole. For the capstone you also need to rate the separate parts of a GRC programme: governance, policy, risk, controls, compliance, third parties and continuity, and assurance. The course therefore uses its own five-level scale. It follows the common pattern of published maturity models, but it is **a course tool, not a published standard**. Do not cite it as anything else.

| Level | Name | What you see |
|---|---|---|
| 1 | Initial | Activity happens only when someone remembers or something goes wrong; depends on individuals; little documentation |
| 2 | Developing | Some documented practice in some units; done, but not the same way everywhere; owners partly named |
| 3 | Defined | Approved, documented process applied across the scope; named owners; runs on the GRC calendar; produces evidence |
| 4 | Managed | Defined, and measured: indicators with thresholds, regular review, results reported and acted on |
| 5 | Optimising | Managed, and improving: lessons from incidents, audits and indicators change the process; benchmarked; automated where useful |

Each level includes the one below. An area cannot be "Managed" (4) if its process is not "Defined" (3) across the scope: measuring an undocumented process only measures chaos.

## 4. Rating on evidence

The most common failure in maturity work is **self-assessment optimism**: people rate what they intend, or what the policy says, rather than what happens. Use these rules.

1. **Rate what is operating, not what is written.** A policy approved last month with no records of use is level 2 at best.
2. **Ask for evidence at the level claimed.** For level 3, ask for the documented process, the owners and the last cycle's records. For level 4, ask for the indicators, thresholds and the minutes where results were acted on.
3. **Take the weakest part of the scope.** If risk assessment is defined at head office but not at two of five clinics, the area is level 2 for the organisation.
4. **Use a rationale line.** Every rating has one or two sentences explaining why it is that level and not one higher.
5. **Get challenge.** A second-line self-assessment is more credible when internal audit, or another independent party, reviews a sample of ratings.

| Area | Claimed | Evidence found | Evidence-based rating | Rationale |
|---|---|---|---|---|
| Policy | 4 Managed | Policies approved; 9 of 24 past their review date; no measures | 2 Developing | Reviews are not happening on the calendar across the set, so not yet Defined |
| Third parties | 3 Defined | Tiering procedure approved; applied to new suppliers only; 40% of existing critical suppliers never assessed | 2 Developing | Process defined but not applied across the scope |
| Risk | 3 Defined | Group method, criteria and register; quarterly reviews minuted; KRIs exist but no thresholds | 3 Defined | Defined and operating across the scope; not Managed until KRIs have thresholds and actions |

## 5. From gap to roadmap

A **target maturity** is the maturity level an organisation decides it needs for an area, based on its risks, obligations and resources; it is not automatically the highest level. Setting it is a governance decision, because it commits resources.

- **Higher targets** suit areas linked to the top risks or to strict regulation, for example third-party risk at a bank that outsources critical services.
- **Lower targets** are acceptable where risk is low. Level 3 is a sensible target for many areas in a mid-sized organisation.
- **Gaps of more than one level** take more than a year to close; plan intermediate steps.

The output is a short **maturity roadmap**: for each area with a gap, the current and target level, the two or three actions that would raise it, an owner and a date. Actions should be things you can evidence, such as "apply the tiering procedure to all existing critical suppliers by June", not "improve third-party risk".

Maturity results also feed the board report: a single line such as "Programme maturity: 3 of 7 areas at target (Q2: 1)" is a useful KPI, provided the ratings are evidence-based.

## GCC case

EDSA's information security team completed a self-assessment ahead of a board strategy day. Their summary slide reads:

- "EDSA is CSF Tier 4 (Adaptive) across all functions."
- "Every GRC area is at maturity level 5, except third-party risk (level 4)."
- "Target for next year: level 5 everywhere."

Supporting notes show that the risk register is updated once a year; the third-party procedure was approved two months ago and has been applied to three of 31 critical suppliers; KRIs are reported but have no thresholds; and lessons from a major outage last year are still "under discussion".

1. Which rating rules from section 4 has the team broken? Give two examples from the notes.
2. Using the notes, give an evidence-based rating on the course scale for risk management and for third-party risk, each with a rationale line.
3. Why is "level 5 everywhere" a poor target? Propose a target for third-party risk and two roadmap actions with owners.

## Knowledge check

1. An organisation passed its ISO/IEC 27001 surveillance audit with no findings. Does that prove its GRC programme is mature?

Answer: No. Certification shows conformity with the standard's requirements in the audited scope at that time. Maturity is about how established, consistent, measured and self-improving the practices are across the organisation. The two often go together, but one does not prove the other.

2. Risk assessment is documented and run quarterly at head office but not at two regional offices. What is the organisation-wide rating on the course scale, and why?

Answer: Level 2, Developing. The process is documented but not applied across the whole scope, and the rule is to take the weakest part of the scope.

3. Who should decide the target maturity for third-party risk, and on what basis?

Answer: Management proposes it and the governance body that owns the GRC plan, typically the risk committee, approves it. The basis is the organisation's risks, obligations and resources. It should not default to the highest level.

## Key terms

- **Capability level (COBIT 2019)** — A rating from 0 to 5 of how well a COBIT process is implemented and performing.
- **CSF Tier** — One of four levels that describe how rigorous an organisation's cybersecurity risk governance and management practices are: Partial (Tier 1), Risk Informed (Tier 2), Repeatable (Tier 3) and Adaptive (Tier 4).
- **Maturity** — The level an organisation reaches on a maturity model for a given area.
- **Maturity model** — A structured scale of levels that describes how established, consistent and self-improving an organisation's practices are, used to assess the current level, set a target and plan improvements.
- **Maturity roadmap** — A short plan that lists, for each area with a maturity gap, the current and target level, the actions that would close the gap, an owner and a date.
- **Self-assessment optimism** — The tendency to rate maturity on what is intended or written rather than on what is operating, which is countered by rating on evidence and getting independent challenge.
- **Target maturity** — The maturity level an organisation decides it needs for an area, based on its risks, obligations and resources; it is not automatically the highest level.

## Summary

- Compliance, effectiveness and maturity answer different questions; a board needs all three.
- NIST CSF 2.0 Tiers (Partial, Risk Informed, Repeatable, Adaptive) describe the rigour of cybersecurity risk governance and management; COBIT 2019 rates process capability from 0 to 5.
- The course's five-level scale (Initial, Developing, Defined, Managed, Optimising) is a course tool for rating the parts of a GRC programme.
- Rate on operating evidence, take the weakest part of the scope, write a rationale and get challenge.
- **Practical takeaway:** set targets by risk, not ambition, and turn each gap into two or three evidenced actions with owners and dates.

## References

- NIST CSWP 29 *The NIST Cybersecurity Framework (CSF) 2.0*, 26 February 2024, National Institute of Standards and Technology: https://doi.org/10.6028/NIST.CSWP.29
- COBIT (framework hub), ISACA: https://www.isaca.org/resources/cobit
- "Effective Capability and Maturity Assessment Using COBIT 2019", ISACA Industry News, 2020: https://www.isaca.org/resources/news-and-trends/industry-news/2020/effective-capability-and-maturity-assessment-using-cobit-2019
- NIST SP 800-55 Vol. 1 *Measurement Guide for Information Security: Volume 1 — Identifying and Selecting Measures*, December 2024, National Institute of Standards and Technology: https://csrc.nist.gov/pubs/sp/800/55/v1/final
