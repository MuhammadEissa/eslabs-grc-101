# S06-L05 — Mapping controls across frameworks and writing the SoA

## Overview

A bank in the UAE may answer to ISO/IEC 27001 for its certificate, NIST CSF 2.0 for its board reporting, the CIS Controls for its IT baseline, and several regulators and card schemes on top. Running a separate control set for each would be impossible. This lesson teaches the skill that makes GRC workable: mapping one control library to many frameworks. It then shows how to record the ISO/IEC 27001 decisions in a Statement of Applicability. Both are what you will do in the lab.

## Learning objectives

- **GRC101-S06-O5** Map controls across frameworks
- **GRC101-S06-O6** Draft Statement of Applicability entries with justification

## 1. Why map controls

A **control mapping** is a documented link between a control in one set, such as an organisation's control library, and the related controls or outcomes in other frameworks, with a note of how closely they match. It is also called a crosswalk.

Mapping lets you:

- **Test once, report many times.** If control C-015 is tested and evidenced once, the result can support the ISO/IEC 27001 audit, the CSF Current Profile and a regulator's questionnaire.
- **Find gaps.** A framework requirement with no mapped control is a gap. So is a control that maps to nothing: it may be unnecessary, or the mapping may be incomplete.
- **Show coverage to the board.** "Which CSF outcomes do our controls support, and how well?" is a mapping question.
- **Absorb new requirements quickly.** When a new regulation arrives, map it to the existing library first, then build only what is missing.

The control library from Session 01 is the hub. Frameworks are the spokes. Map *from your controls to the frameworks*, not from one framework to another through a chain. Chained mappings (ISO → CSF → CIS) multiply errors.

## 2. How mappings relate: rarely one-to-one

Frameworks are written at different levels, so mappings are often many-to-many:

- One bank control can support several framework items. MFA for remote and administrative access supports Annex A 8.5 Secure authentication, CSF PR.AA-03 and CIS 6.4 and 6.5.
- One framework item usually needs several controls. CSF PR.AA-05 (access permissions "defined in a policy, managed, enforced, and reviewed", with least privilege and separation of duties) needs an access policy, a granting process, a revoking process and periodic reviews.

Record **how strong** each link is. This course uses three levels:

| Strength | Meaning | Example |
|---|---|---|
| Full | The control, as described, meets the whole intent of the framework item | Contract security clauses ↔ CIS 15.4 "Ensure Service Provider Contracts Include Security Requirements" |
| Partial | The control meets part of the intent; other controls are needed for the rest | Quarterly privileged access review ↔ PR.AA-05 (covers review, not policy or least privilege design) |
| None / gap | No framework item matches, or no control meets the item | Data centre badge access ↔ CIS v8.1 (no physical Safeguards) |

NIST explains that some Informative References are narrower than a subcategory. A single control "may be one of many references needed to achieve the outcome". That is exactly what "partial" means.

## 3. A five-step mapping method

1. **Understand your control.** Read the control library entry: what it does, its type and category (Lesson S06-L01), its owner, its frequency and its evidence. If the description is vague, fix it first.
2. **Find candidates.** Start from published mappings: NIST's CSF 2.0 Informative References (which include ISO/IEC 27001:2022 and CIS Controls v8.1) and CIS's own mappings in the CIS Controls Navigator. They save time, but they are a starting point. NIST hosts references produced by other organisations without checking that every mapping is correct, and even published mappings contain errors.
3. **Read the full text of each candidate.** Compare the control with the framework item's wording, not just its title. "Logging" and "Monitoring activities" are different Annex A controls (8.15 and 8.16). DE.CM-01 (networks monitored) is not DE.AE-02 (events analysed).
4. **Decide and record.** Choose the best match in each framework, note the strength (full, partial, none) and write a one-line rationale. Prefer one primary mapping per framework, plus secondary mappings where they really apply. Mapping a control to ten items makes the mapping useless.
5. **Maintain.** Record the framework versions ("ISO/IEC 27001:2022", "CSF 2.0", "CIS v8.1"). Review the mapping when a control changes or a framework is revised.

### Worked example (not one of the lab controls)

Gulf Meridian Bank control **C-015**: "Customer data stored in the core banking database is encrypted at rest using the bank's approved algorithms; encryption keys are held in a hardware security module and rotated annually. Owner: Head of IT Infrastructure. Evidence: configuration export and key rotation log."

| Step | Result |
|---|---|
| Type and category | Preventive; technical |
| ISO/IEC 27001:2022 Annex A | **8.24 Use of cryptography** (full for the encryption itself; key management also falls under 8.24) |
| NIST CSF 2.0 | **PR.DS-01** "The confidentiality, integrity, and availability of data-at-rest are protected" (partial: encryption protects confidentiality; integrity and availability need other controls) |
| CIS v8.1 | **3.11 Encrypt Sensitive Data At Rest** (full) |
| Rationale | Encryption at rest of sensitive customer data; key handling supports the cryptography control |

Note what the published mappings say. NIST's CSF 2.0 Informative References link PR.DS-01 to CIS v8.1 3.11, which confirms that choice. For ISO/IEC 27001, the references list many Annex A controls against PR.DS-01, so you still have to choose the primary one yourself by reading the control texts. That is step 3.

### Common mapping mistakes

- **Keyword matching.** Mapping every control containing "access" to 5.15 Access control. Read the intent.
- **Version mix-ups.** Using CSF 1.1 IDs (PR.AC-…) or 2013 Annex A numbers (A.9…) in a 2022 / 2.0 mapping.
- **Inventing IDs.** Writing a plausible-looking CSF subcategory or CIS Safeguard number that does not exist. Copy IDs from the official source every time.
- **Confusing mapped with met.** A mapping shows *where* a control is relevant. It does not show that the control is implemented or effective; only evidence and testing show that (Session 09).
- **Ignoring gaps.** A "none" is a finding, not an embarrassment. Record it and decide what to do.

## 4. The Statement of Applicability

Lesson S06-L02 introduced the **Statement of Applicability (SoA)** as the ISO/IEC 27001 document that lists, for every Annex A control, whether it is applicable, the justification for including or excluding it, and whether it is implemented, together with any other controls the organisation has found necessary. Clause 6.1.3 d) of ISO/IEC 27001:2022 sets what it must contain. In plain terms, it must show:

- the necessary controls, both Annex A controls and any others the organisation has added;
- the justification for including them;
- whether they are implemented or not;
- the justification for excluding any Annex A control.

Most organisations keep the SoA as a table with one row per Annex A control (93 rows), plus rows for any additional controls. A practical layout:

| Column | What to write |
|---|---|
| Annex A control | Number and title, for example "8.13 Information backup" |
| Applicable? | Yes / No |
| Justification | For Yes: the risks (risk register IDs), obligations (laws, regulations, contracts) or business needs that make it necessary. For No: the factual reason it is not needed |
| Implementation status | Implemented / Partially implemented / Not implemented (planned) |
| Implementing controls | Control library IDs that meet it |
| Evidence / reference | Where the evidence or the procedure lives |
| Owner | The control owner (a role) |

When a justification cites a law or regulation, take the obligation from the compliance obligations register, which legal and compliance maintain. This course explains legal and regulatory obligations at foundation level. It is not legal advice.

### Writing good justifications

A justification must be **specific, factual and traceable**. Compare:

| Weak | Strong |
|---|---|
| "Applicable — best practice." | "Applicable — treats risks R-014 (privileged access misuse) and R-022 (insider fraud); required by the bank's access control standard and card industry obligations (OB-007)." |
| "Not applicable — not relevant." | "Not applicable — no in-scope system gives the bank access to software source code. All in-scope applications are vendor-hosted or commercial off-the-shelf products without source code. Reassess if in-house development or source code escrow is introduced." (Annex A 8.4 Access to source code, for a hypothetical small entity) |
| "Implemented." | "Partially implemented — quarterly reviews are in place for core banking but not yet for the card platform; action ACT-118, due Q3." |

Rules of thumb:

- **Exclusions are rare and must be true.** Auditors test them. If a single in-scope system or contract contradicts the exclusion, it fails.
- **"Not implemented" is allowed** for an applicable control, as long as the risk treatment plan says when and how it will be implemented and the risk owner has accepted the risk until then. Hiding it is not allowed.
- **Applicability and implementation are separate questions.** A control can be applicable and not yet implemented. A control cannot be "not applicable because we have not implemented it".
- **Pairs of controls often go together.** If you exclude 8.28 Secure coding because you develop nothing in-house, check 8.30 Outsourced development. If someone else develops for you, that control is probably applicable.
- **Status must match evidence.** If last quarter's audit found the control did not operate, "Implemented" is no longer an honest status.

### Who owns the SoA?

The SoA is usually maintained by the ISMS manager, a second-line role (Session 01). Its content comes from risk owners and control owners, and top management approves it as part of the ISMS. It is reviewed whenever the risk assessment, scope or controls change, and before every certification or surveillance audit.

## GCC case

Gulf Meridian Bank has received a cybersecurity questionnaire from its regulator, structured by NIST CSF 2.0 categories. The bank holds an ISO/IEC 27001:2022 certificate. The GRC analyst proposes: "We'll attach our SoA and say every applicable Annex A control is implemented, so we meet the CSF." The Head of GRC is not convinced.

Questions:

1. Why is an SoA alone not an answer to a CSF-structured questionnaire? What would you build instead, and from which artefact?
2. The SoA marks Annex A 8.2 Privileged access rights as "Implemented". Session 01's audit found that privileged access reviews were missed in two of the last four quarters. What should the SoA status and the questionnaire answer say?
3. The questionnaire asks about GV.SC-05 (security requirements in supplier contracts). Which bank control and which Annex A control would you point to, and what evidence would you offer?

## Knowledge check

1. Give two reasons why mapping your control library to each framework is better than chaining mappings (ISO to CSF, then CSF to CIS).

Answer: Each step in a chain adds approximation, so errors multiply. A chain also loses the link to your own controls and evidence, which is what an auditor or regulator actually tests. Direct mappings from the library also keep one owner and one evidence trail per control.

2. Which four things must an ISO/IEC 27001:2022 SoA show, in plain terms?

Answer: The necessary controls; the justification for including them; whether they are implemented or not; and the justification for excluding any Annex A control.

3. A colleague writes "Not applicable — not yet implemented" against Annex A 5.23 Information security for use of cloud services, although the bank uses cloud email. What is wrong?

Answer: Applicability and implementation are separate. The bank uses cloud services, so the control is applicable. The honest entry is "Applicable — not implemented (or partially implemented)", with a risk treatment plan and the risk owner's acceptance until it is in place.

## Key terms

- **Control mapping** — A documented link between a control in one set, such as an organisation's control library, and the related controls or outcomes in other frameworks, with a note of how closely they match; also called a crosswalk.
- **Informative Reference (NIST CSF)** — A mapping that shows a relationship between a CSF Core outcome and an existing standard, guideline, regulation or other content, such as a CIS Safeguard or an ISO/IEC 27001 Annex A control.
- **Mapping strength** — A rating of how closely a control meets the intent of the framework item it is mapped to; this course uses full, partial and none.
- **Statement of Applicability (SoA)** — The ISO/IEC 27001 document that lists, for every Annex A control, whether it is applicable, the justification for including or excluding it, and whether it is implemented, together with any other controls the organisation has found necessary.

## Summary

- Map from your control library to each framework (hub and spoke), not framework to framework through a chain.
- Mappings are often many-to-many. Record the strength (full, partial, none) and a one-line rationale, and always state framework versions.
- Published mappings (NIST Informative References, CIS Controls Navigator) are a starting point. Read the full text and decide; never invent IDs.
- The SoA records, for every Annex A control, applicability, justification, implementation status and the implementing controls. Exclusions must be factual, and status must match evidence.
- **Practical takeaway:** for each control you map, ask "what evidence would prove this mapping to an auditor?" If you cannot name the evidence, the mapping is not finished.

## References

- ISO/IEC 27001:2022 *Information security management systems — Requirements*, clause 6.1.3 and Annex A, ISO/IEC: https://www.iso.org/standard/27001
- ISO/IEC 27002:2022 *Information security controls*, ISO/IEC: https://www.iso.org/standard/75652.html
- NIST CSWP 29, *The NIST Cybersecurity Framework (CSF) 2.0*, section 4 (Informative References), NIST: https://doi.org/10.6028/NIST.CSWP.29
- NIST, CSF 2.0 Informative References: https://www.nist.gov/cyberframework/csf-20-informative-references
- CIS Controls Navigator (v8.1 mappings), Center for Internet Security: https://www.cisecurity.org/controls/cis-controls-navigator
