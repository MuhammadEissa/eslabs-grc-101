# S08-L02 — Tiering suppliers and running due diligence

## Overview

A bank may have hundreds of suppliers and a hospital group even more. Sending every one of them a 300-question security questionnaire wastes everyone's time and buries the critical suppliers in paperwork. This lesson shows how to tier suppliers by inherent risk, how to match the depth of due diligence to the tier, and how to read a supplier's answers and evidence so that the result is a decision, not a filing exercise.

## Learning objectives

- **GRC101-S08-O2** Apply a tiered vendor due-diligence questionnaire
- **GRC101-S08-O1** Describe the third-party risk management lifecycle

## 1. Tiering: proportionate effort

NIST CSF 2.0 expects that "Suppliers are known and prioritized by criticality" (GV.SC-04). NIST SP 800-161 Rev. 1 explains why: exposure "depends largely on the relationship between the products and services provided and the criticality of the missions, business processes, and systems that they support".

A **supplier tier** is a category, set from a supplier's inherent risk and criticality, that decides how much due diligence, contract protection and monitoring the supplier receives. Session 04 defined **inherent risk** as the level of a risk before taking account of existing controls. For a supplier, inherent risk is judged before you know anything about its controls: it describes what the relationship could do to you, not how well the supplier behaves.

This course rates four factors as High, Medium or Low:

| Factor | High | Medium | Low |
|---|---|---|---|
| Criticality of the service | A failure would stop or seriously disrupt a critical service or harm customers or patients | A failure would disrupt an internal or non-critical service | A failure would be an inconvenience |
| Data | Stores or processes sensitive personal, health, payment or confidential data in volume | Limited or pseudonymised personal data, or internal business data | No organisational data, or public data only |
| Access | Logical access to production systems or networks, or unescorted access to secure areas | Limited, monitored or escorted access | No access |
| Substitutability | Hard to replace in under six months | Replaceable in weeks | Many alternatives, replaceable in days |

The course's tiering rule:

- **Tier 1 (critical):** criticality is High, **or** both data and access are High.
- **Tier 2 (significant):** not Tier 1, but at least one factor is Medium or High.
- **Tier 3 (low):** all four factors are Low.

Organisations use different factors and thresholds. What matters is that the rule is written down, approved and applied the same way every time, just like the risk criteria in Session 04. Substitutability rarely changes the tier on its own, but it matters later: a Tier 1 supplier that is also hard to replace needs a stronger exit plan (Lesson S08-L05).

## 2. Matching due diligence to the tier

A **due diligence questionnaire** is a structured set of questions, with evidence requests, that a third party completes so that the organisation can assess its controls; its depth depends on the supplier's tier. NIST SP 800-161 Rev. 1 mentions "due diligence questionnaires for the initial screening and collection of evidence from potential suppliers", and warns that organisations "should not treat the initial C-SCRM due diligence risk assessment as exhaustive".

A tiered programme might look like this:

| | Tier 1 (critical) | Tier 2 (significant) | Tier 3 (low) |
|---|---|---|---|
| Questionnaire | Full: all domains | Core domains only | None; basic screening (company registration, sanctions, contract terms) |
| Evidence | Required for every answer; independent reports where available | Required for key answers | Not required |
| Assessor review | Security and resilience specialists; possibly a remote or on-site assessment | Analyst review | Procurement check |
| Approval | Risk owner, with second-line review | Risk owner | Procurement |
| Reassessment | Annually and on any major change | Every two years and on major change | At contract renewal |

The questionnaire's **domains** usually include:

1. **Governance**: a named security lead, approved policies, staff screening and training.
2. **Assurance**: certifications and independent test reports, and what they cover.
3. **Data protection**: where data is stored and processed, encryption, retention and deletion.
4. **Access control**: multi-factor authentication, privileged access, joiners and leavers.
5. **Subcontractors**: who else stores or processes your data, and how the supplier controls them (Lesson S08-L05).
6. **Incident management**: how fast the supplier tells you about an incident affecting you.
7. **Resilience**: recovery time and recovery point objectives for the service, backups and tested recovery (Lessons S08-L03 and S08-L04).
8. **Rights and exit**: the right to audit, data return and transition support.

Tier 2 suppliers might answer domains 1, 3, 4 and 6 only. Tier 3 suppliers get no questionnaire at all.

## 3. Reading answers and evidence

A questionnaire is only as good as its evidence. Train yourself to rate each answer against what was **shown**, not what was **claimed**. This course uses four ratings:

| Rating | Meaning |
|---|---|
| Satisfactory | The answer meets the requirement and the evidence supports it |
| Partially satisfactory | The answer is relevant but incomplete, out of date, or the evidence covers only part of the service |
| Unsatisfactory | The answer does not meet the requirement |
| Not evidenced | The answer may be fine, but nothing supports it |

Patterns to watch for:

- **Certificate scope.** An ISO/IEC 27001 certificate covers a defined scope. A certificate for "software development at the head office" says nothing about the hosting service you are buying. Always read the scope statement.
- **Old or summarised evidence.** A one-page letter saying "a penetration test found no critical issues" 20 months ago is weak evidence for a service that changes every month.
- **Vague answers.** "Data is stored in our secure cloud" does not say which country, which provider or which subcontractors.
- **Mismatched numbers.** The supplier's recovery time objective may be longer than the time your own business can tolerate. You will compare the two in the exercise.
- **Refusals.** "On-site audits are not permitted" may be a commercial position the contract can change, but for a Tier 1 supplier it is a red flag until resolved.

The questionnaire is not an exam the supplier passes or fails. Its purpose is to find the gaps, so that the organisation can decide what to do about them.

## 4. From findings to a decision

Due diligence ends with a recommendation to the risk owner. There are three usual outcomes:

- **Approve**: the residual risk is within appetite.
- **Approve with conditions**: the supplier is acceptable only if specific gaps are closed, ideally **before** signature (for example a contractual 24-hour incident notification) or by a fixed date after it (for example an independent penetration test within three months).
- **Do not approve**: the gaps cannot be closed, or the residual risk is outside appetite. Look for another supplier or keep the service in-house.

Conditions usually become contract clauses. Common ones:

| Gap found in due diligence | Contract response |
|---|---|
| Slow incident notification | Notification within a fixed number of hours of detection |
| No visibility of subcontractors | Disclosure of subcontractors; prior notice of changes; **flow-down clauses** |
| Recovery time too long | Recovery time and recovery point commitments, with tested recovery reported each year |
| No audit access | **Right to audit** for the organisation, its auditors and its regulator |
| Hard to leave | Data return in a usable format, secure deletion, transition support and an **exit plan** |

A **right to audit** is a contract clause that allows the organisation, its auditors or its regulator to inspect a supplier's controls, records and premises relevant to the service. A **flow-down clause** is a contract clause requiring a supplier to impose the same security and other obligations on its own subcontractors. An **exit plan** is a documented, tested plan for ending a third-party relationship and moving the service back in-house or to another provider without unacceptable disruption or data loss.

If some residual risk remains, the risk owner accepts it formally, within appetite, with a review date (Session 03's exception process works the same way). Accepted gaps then become items to monitor in stage 5 of the lifecycle.

## GCC case

Al Noor Health, a fictional hospital group in Abu Dhabi, plans to use a fictional tele-radiology company, Basira Reporting Services, to report scans overnight. Basira's radiologists will log in remotely to Al Noor Health's image archive and see patient names, images and clinical history. If Basira is unavailable, scans taken at night wait until morning. Two other companies offer a similar service.

Basira's questionnaire includes these answers:

- "ISO/IEC 27001 certified." The certificate's scope is "Head office finance and HR systems".
- "Our radiologists use multi-factor authentication." Evidence: none.
- "We notify customers of confirmed breaches within 10 working days."
- "Recovery time objective: 48 hours."

1. Rate the four factors and use the course's tiering rule to set Basira's tier.
2. Rate each of the four answers (Satisfactory, Partially satisfactory, Unsatisfactory or Not evidenced) and explain why.
3. Recommend approve, approve with conditions or do not approve, and list two conditions you would put in the contract.

## Knowledge check

1. Why does a tiering rule rate suppliers on inherent risk rather than on the quality of their controls?

Answer: Tiering decides how much scrutiny a supplier gets before you know how good its controls are. Inherent risk describes what the relationship could do to the organisation: criticality, data, access and substitutability. Control quality is what due diligence then finds out.

2. A supplier sends an ISO/IEC 27001 certificate in answer to every security question. What should you check first?

Answer: The certificate's scope statement: whether it covers the service, locations and teams you are buying from. A certificate outside the service's scope gives little assurance about it.

3. Name two contract responses to a supplier that will not tell you which subcontractors handle your data.

Answer: Any two of: require disclosure of subcontractors that store or process your data; require prior notice of, or approval for, changes of subcontractor; include flow-down clauses so subcontractors meet the same obligations.

## Key terms

- **Due diligence questionnaire** — A structured set of questions, with evidence requests, that a third party completes so that the organisation can assess its controls; its depth depends on the supplier's tier.
- **Exit plan** — A documented, tested plan for ending a third-party relationship and moving the service back in-house or to another provider without unacceptable disruption or data loss.
- **Flow-down clause** — A contract clause requiring a supplier to impose the same security and other obligations on its own subcontractors.
- **Inherent risk** — The level of a risk before taking account of existing controls.
- **Right to audit** — A contract clause that allows the organisation, its auditors or its regulator to inspect a supplier's controls, records and premises relevant to the service.
- **Supplier tier** — A category, set from a supplier's inherent risk and criticality, that decides how much due diligence, contract protection and monitoring the supplier receives.

## Summary

- Tier suppliers by inherent risk: criticality, data, access and substitutability, using a written rule applied the same way every time.
- Match effort to the tier: a full questionnaire with evidence for Tier 1, core domains for Tier 2, basic screening for Tier 3.
- Rate answers on evidence, not claims; check certificate scope, the age of evidence, vague answers, mismatched recovery times and refusals.
- Due diligence ends in a decision (approve, approve with conditions, do not approve), and conditions become contract clauses such as incident notification, flow-down, right to audit and exit support.
- **Practical takeaway:** for every Tier 1 supplier, make sure each gap you found is closed before signature, written into the contract, or formally accepted by the risk owner with a review date.

## References

- NIST CSWP 29 *The NIST Cybersecurity Framework (CSF) 2.0*, February 2024, National Institute of Standards and Technology: https://doi.org/10.6028/NIST.CSWP.29
- NIST SP 800-161 Rev. 1 *Cybersecurity Supply Chain Risk Management Practices for Systems and Organizations*, May 2022 (updated November 2024), National Institute of Standards and Technology: https://csrc.nist.gov/pubs/sp/800/161/r1/upd1/final
- ISO/IEC 27036-2:2022 *Cybersecurity — Supplier relationships — Part 2: Requirements*, ISO/IEC: https://www.iso.org/standard/82060.html
- ISO/IEC 27002:2022 *Information security, cybersecurity and privacy protection — Information security controls*, ISO/IEC: https://www.iso.org/standard/75652.html
