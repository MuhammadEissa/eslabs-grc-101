# S09-L01 — Audit and assurance: who audits, and for whom

## Overview

Every control you mapped in Session 06 will one day be tested by someone: an internal auditor, a certification body, a regulator's inspector or a customer. Each of them works for a different audience and gives a different kind of comfort. This lesson explains what an audit is, how internal and external audit differ, and how assurance differs from advisory (consulting) work, so that you know who is asking for your evidence and what they will do with it.

## Learning objectives

- **GRC101-S09-O1** Distinguish internal and external audit, assurance and consulting

## 1. What an audit is

Session 01 defined **assurance** as an objective conclusion, based on evidence, that increases stakeholders' confidence in whether governance, risk management, compliance and control processes are adequate and effective. An audit is the most formal way of producing assurance.

**ISO 19011** is the international standard that gives guidelines for auditing management systems: audit principles, managing an audit programme, conducting an audit and auditor competence; the current edition is ISO 19011:2026. It defines an **audit** as a "systematic, independent and documented process for obtaining objective evidence and evaluating it objectively to determine the extent to which the audit criteria are fulfilled". Three ideas in that sentence matter for everything in this session:

- **Audit criteria** are the requirements used as the reference against which evidence is compared: a policy, a standard, a procedure, a contract, a law or a control description in the control library. No criteria, no audit: you cannot say something is wrong without saying what "right" looks like.
- **Evidence** is information that shows a control operated or a requirement was met, such as a log, a signed approval, a report or a system record (Session 01). Auditors must obtain it and check it, not take it on trust.
- **Independent and documented.** The auditor should not be auditing their own work, and the work must be written down so that another competent person could follow it and reach the same conclusion.

An audit ends in an **audit conclusion**: the overall result of the audit after considering its objectives and all its findings. Lesson S09-L05 shows how individual findings are written.

ISO 19011:2026 replaced the 2018 edition in May 2026. The core ideas taught here (principles, audit programme, conducting an audit) carry over; the new edition adds a risk-based approach to its principles and expands guidance on remote auditing.

## 2. Internal and external audit

Audits are usually grouped by **who** carries them out and **for whom**. ISO 19011:2026 uses three "parties":

| Type | Who audits | For whom | Example at Gulf Meridian Bank |
|---|---|---|---|
| First-party (internal) audit | The organisation itself, or someone acting on its behalf | Its own management and board | Internal audit tests privileged access reviews; the ISMS internal audit required by ISO/IEC 27001 |
| Second-party audit | A party with an interest in the organisation, such as a customer | That party | The bank audits its cloud email provider under the right-to-audit clause in the contract |
| Third-party audit | An independent organisation, such as a certification body or a regulator | Outside stakeholders: certificate users, regulators, the public | A certification body's ISO/IEC 27001 surveillance audit; the central bank's inspection |

Definitions you will use:

- An **internal audit** is an audit carried out by, or on behalf of, the organisation itself, for its own management and board; it is also called a first-party audit.
- An **external audit** is an audit carried out by a party outside the organisation, either a party with an interest in it such as a customer (second-party audit) or an independent body such as a certification body or regulator (third-party audit).
- A **second-party audit** is an audit carried out by, or on behalf of, a party with an interest in the organisation, such as a customer auditing its supplier.
- A **third-party audit** is an audit carried out by an independent organisation, such as a certification body, an accreditation body or a regulator.

Two points cause confusion:

- **"Internal audit" has two meanings.** It can mean the **internal audit function**, the third line from Session 01: an independent function, reporting functionally to the board, that gives objective assurance and advice on governance, risk management, compliance and control. It can also mean any internal (first-party) audit, such as the internal audit of the ISMS that ISO/IEC 27001:2022 requires in clause 9.2. A trained ISMS internal auditor from the second line can carry out that audit, provided they are not auditing their own work.
- **External does not mean "better".** The external statutory auditor gives an opinion on the financial statements; a certification body checks conformity with a management system standard. Neither is designed to tell the board whether all its cyber risks are well controlled. In the Three Lines Model, these are **other providers of assurance or advice**: parties outside the three lines, such as external auditors and regulators, that give assurance or advice, usually for audiences outside the organisation. Internal audit, as integrator of assurance, can rely on their work where it meets its quality expectations.

Not every review is an audit. A control owner's own quarterly self-assessment, or a second-line compliance review, produces useful assurance, but it is not independent of management. That does not make it worthless: it is the first and second lines' contribution to the board's overall picture.

## 3. Assurance and advisory (consulting) work

The IIA's **Global Internal Audit Standards** (GIAS), published in 2024 and effective from 9 January 2025, describe two kinds of internal audit service. The 2024 Standards use the word "advisory"; older material, and this course's objective, say "consulting". GIAS confirms they mean the same: "'Advisory services' are also known as 'consulting services.'"

- **Assurance services** are internal audit services that perform objective assessments to provide assurance, such as compliance, financial, operational and technology audits.
- **Advisory services** are internal audit services that give advice to stakeholders without providing assurance or taking on management responsibilities; they are also called consulting services. Examples are advising on the design of a new process or system, providing training and facilitating discussions about risks and controls.

| Question | Assurance engagement | Advisory (consulting) engagement |
|---|---|---|
| What is the output? | A conclusion: is the activity effective against the criteria? | Advice, options or insight |
| Who sets the scope? | Internal audit, through its risk-based plan agreed with the board | Agreed with the stakeholder who asks |
| Are criteria and evidence required? | Yes, always | Depends on the agreement |
| Who decides what to do? | Management, through agreed actions | Management; the adviser must not decide |
| Main risk to watch | Missing evidence; weak criteria | Drifting into management decisions; later self-review |

Session 01 defined **advice** as insight, perspective or options offered to help management or the board improve, without giving assurance or taking on management responsibility for the decision. Advisory services are how internal audit delivers it.

**The self-review trap.** If internal audit helps design a process this year, can it audit the same process next year? Session 01 introduced the **self-review threat**: the risk to objectivity when a person or function assesses work, a process or a decision that they designed, operated or made. The 2026 Three Lines statement treats a gap of at least 12 months as typically sufficient, and GIAS requires the chief audit executive to confirm that earlier advisory work does not impair objectivity before assigning assurance work. In practice: record the advisory work, keep the adviser off the later audit team, and tell the audit committee.

**Limited and reasonable assurance.** GIAS notes that internal auditors may give limited or reasonable assurance depending on the nature, timing and extent of their procedures. A short review of a few documents supports a limited statement ("nothing came to our attention"); full testing of design and operation supports a stronger one. Neither is absolute: no audit can promise that nothing will ever go wrong.

## 4. The standards behind audit work

Different audits follow different rulebooks. At foundation level you need to recognise three:

| Standard | Who uses it | What it gives |
|---|---|---|
| IIA Global Internal Audit Standards (2024) | Internal audit functions | Mandatory requirements for internal auditing: 5 domains and 15 principles, from purpose and ethics to planning, performing and reporting engagements |
| ISO 19011:2026 *Guidelines for auditing management systems* | Anyone auditing a management system, such as an ISMS: internal (first-party) and second-party auditors | Guidance on audit principles, managing an audit programme, conducting an audit and auditor competence |
| NIST SP 800-53A Rev. 5 | Assessors of security and privacy controls | Assessment procedures using three methods: examine, interview and test |

GIAS Domain V, "Performing Internal Audit Services", holds the three principles you will use most in this session: Principle 13 Plan Engagements Effectively, Principle 14 Conduct Engagement Work, and Principle 15 Communicate Engagement Results and Monitor Action Plans. ISO 19011 is guidance ("should"), not a certifiable requirement; certification bodies follow their own requirements standard, ISO/IEC 17021-1.

This course explains audit and regulatory obligations at foundation level. It is not legal advice; how a regulator's rules apply to a specific organisation is a question for qualified counsel.

## 5. Where GRC analysts fit

Most GRC analysts sit in the second line. You will meet audit from both sides:

- **As the auditee's partner.** You maintain the control library, gather evidence for auditors, coordinate responses and track actions. Session 01 called this second-line monitoring and support.
- **As a tester.** Many second-line teams test controls themselves (control self-assessment or compliance testing) before internal audit arrives. The methods in Lessons S09-L03 to S09-L05 are the same; the difference is independence. Your test results are management information, and internal audit decides whether it can rely on them.
- **As a future auditor.** ISMS internal auditor, IT auditor and security control assessor are common next steps from GRC analyst roles. The NICE Framework work role "Security Control Assessment" (OG-WRL-012) covers this work.

## GCC case

Al Noor Health, the fictional Abu Dhabi hospital group, is replacing the way it grants access to its electronic medical record (EMR) system. In March, the chief information officer asked the chief audit executive (CAE) to "send someone to help us design the new access approval workflow". Senior auditor Mariam spent three weeks in the project team, advising on approval steps and the evidence the workflow should keep. In September, the audit committee asked internal audit to give assurance on EMR access controls before the health regulator's inspection next year, and the CAE proposed that Mariam lead it "because she knows the workflow best". At the same time, a certification body will carry out the surveillance audit of the hospital's ISO/IEC 27001 certificate, and a large insurer has asked to audit how Al Noor Health protects the claims data it receives.

Questions:

1. Classify each activity: Mariam's work in March, the audit committee's request, the certification body's visit and the insurer's request. Which are assurance and which advisory; which are internal and which external (and which party)?
2. What is the problem with the CAE's proposal, and what should the CAE do instead?
3. The CIO says: "The certification body will check our controls anyway, so internal audit can skip EMR access this year." How would you respond?

## Knowledge check

1. A bank's compliance team reviews a sample of customer complaints each month against the regulator's complaint-handling rules. Is this an internal audit?

Answer: It is an internal (first-party) review that gives management some assurance, but it is a second-line activity, not an audit by the independent internal audit function. Internal audit may decide to rely on it after checking its quality.

2. What is the key difference between an assurance service and an advisory service?

Answer: An assurance service gives an objective conclusion, based on evidence and criteria, on whether something is adequate and effective. An advisory service gives advice, options or insight agreed with the stakeholder, without providing assurance and without taking management decisions.

3. Who carries out a third-party audit of an ISMS, and against what?

Answer: An independent certification body, auditing against the requirements of ISO/IEC 27001:2022, to decide whether to grant or keep the certificate.

## Key terms

- **Advisory services** — Internal audit services that give advice to stakeholders without providing assurance or taking on management responsibilities; also called consulting services.
- **Assurance** — An objective conclusion, based on evidence, that increases stakeholders' confidence in whether governance, risk management, compliance and control processes are adequate and effective.
- **Assurance services** — Internal audit services that perform objective assessments to provide assurance, such as compliance, financial, operational and technology audits.
- **Audit** — A systematic, independent and documented process for obtaining objective evidence and evaluating it objectively to determine the extent to which the audit criteria are fulfilled (ISO 19011:2026).
- **Audit conclusion** — The overall result of an audit, reached after considering the audit objectives and all the audit findings.
- **Audit criteria** — The requirements used as the reference against which audit evidence is compared, such as a policy, standard, procedure, contract, law or control description.
- **External audit** — An audit carried out by a party outside the organisation, either a party with an interest in it such as a customer (second-party audit) or an independent body such as a certification body or regulator (third-party audit).
- **Global Internal Audit Standards (GIAS)** — The IIA's mandatory standards for internal auditing, published in 2024 and effective from 9 January 2025, organised into 5 domains and 15 principles.
- **Internal audit** — An audit carried out by, or on behalf of, the organisation itself, for its own management and board; also called a first-party audit.
- **Internal audit function** — The third line: an independent function, reporting functionally to the board, that gives objective assurance and advice on governance, risk management, compliance and control.
- **ISO 19011** — The international standard that gives guidelines for auditing management systems: audit principles, managing an audit programme, conducting an audit and auditor competence; the current edition is ISO 19011:2026.
- **Second-party audit** — An audit carried out by, or on behalf of, a party with an interest in the organisation, such as a customer auditing its supplier.
- **Self-review threat** — The risk to objectivity when a person or function assesses work, a process or a decision that they designed, operated or made.
- **Third-party audit** — An audit carried out by an independent organisation, such as a certification body, an accreditation body or a regulator.

## Summary

- An audit compares objective evidence with audit criteria, independently and in writing, and ends in a conclusion.
- Internal (first-party) audits serve the organisation's own management and board; external audits serve a customer (second party) or outside stakeholders through a certification body or regulator (third party).
- Assurance services give a conclusion against criteria; advisory (consulting) services give advice without assurance or management decisions. Keep advisers off later audits of the same area.
- GIAS 2024 governs internal audit functions; ISO 19011:2026 guides management-system audits; NIST SP 800-53A gives control assessment procedures.
- **Practical takeaway:** before you hand over evidence, ask "Who is auditing, for whom, against which criteria?" The answer tells you what they need and how much they can rely on your own testing.

## References

- ISO 19011:2026 *Guidelines for auditing management systems*, Edition 4, May 2026, ISO: https://committee.iso.org/standard/88984.html
- *Global Internal Audit Standards*, 2024 (effective 9 January 2025), The Institute of Internal Auditors: https://www.theiia.org/en/standards/2024-standards/global-internal-audit-standards/
- *Assurance and Advice in Support of Effective Governance: Three Lines Model*, Statement of Position, 8 July 2026, The Institute of Internal Auditors: https://www.theiia.org/en/resources/statements-of-position/
- NIST SP 800-53A Rev. 5, *Assessing Security and Privacy Controls in Information Systems and Organizations*, January 2022 (Release 5.2.0, August 2025), NIST: https://csrc.nist.gov/pubs/sp/800/53/a/r5/final
- ISO/IEC 27001:2022 *Information security management systems — Requirements*, ISO/IEC: https://www.iso.org/standard/27001
