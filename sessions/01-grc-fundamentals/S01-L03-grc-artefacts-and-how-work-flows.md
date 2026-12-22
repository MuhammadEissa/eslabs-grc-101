# S01-L03 — GRC artefacts and how work flows

## Overview

GRC work leaves a trail of documents and records. Auditors, regulators and boards judge a GRC function largely by the quality of that trail. This lesson introduces the five artefacts you will meet in almost every GRC job: the policy, the risk register, the control library, the compliance obligations register and the audit report. For each one you will learn what it is, who owns it and how it connects to the others.

## Learning objectives

- **GRC101-S01-O3** Identify common GRC artefacts: policy, risk register, control library, audit report
- **GRC101-S01-O1** Define governance, risk management and compliance and explain how each supports the others

## 1. Why artefacts matter

In GRC, "if it is not written down, it did not happen" is close to the truth. Artefacts do three jobs:

- **They record decisions.** Who accepted this risk, when, and on what basis?
- **They assign ownership.** Every risk, control and obligation needs a named person, not a team.
- **They provide evidence.** **Evidence** is information that shows a control operated or a requirement was met, such as a log, a signed approval, a report or a system record. Auditors work from evidence, not from assurances that "we always do that".

Many organisations organise their security artefacts around an **information security management system (ISMS)**: the policies, processes, people, roles and controls an organisation uses to manage information security risk, as specified by ISO/IEC 27001. ISO/IEC 27001:2022 requires, among other things, an information security policy (clause 5.2), a risk assessment and risk treatment process (clauses 6.1.2 and 6.1.3) and an internal audit programme (clause 9.2). Even organisations that are not certified tend to use the same artefacts, because they are the practical way to run GRC.

## 2. The policy

A **policy** is a short, formal statement of management's intent and rules on a topic, approved at a senior level, that everyone in scope must follow. An information security policy might say that all access to customer data is granted on a need-to-know basis and reviewed regularly.

Policies sit at the top of a hierarchy:

- a **standard (internal)** is a mandatory, specific requirement that supports a policy, for example a minimum password length;
- a **procedure** gives step-by-step instructions for carrying out a task in line with the relevant policy and standards.

Session 03 covers the full hierarchy, including guidelines and exceptions.

| | |
|---|---|
| Typical owner | A second-line or senior management role drafts it (for example the information security function); the board or an executive committee approves it |
| Updated | On a fixed review cycle (often yearly) and whenever the risks, obligations or organisation change significantly |
| Connects to | Risk appetite (it puts the board's direction into rules), the control library (controls implement policy statements) and the obligations register (policy is often how an obligation is met) |

## 3. The risk register

A **risk register** is a structured record of identified risks, each with a description, owner, rating, existing controls, treatment decision and status. It is the working memory of risk management.

The register usually shows two ratings for each risk: **inherent risk**, the level of a risk before taking account of existing controls, and **residual risk**, the level of risk that remains after existing controls and treatment.

Every risk in it has a **risk owner**, the person with the accountability and authority to manage a particular risk. The owner is normally a first-line manager, because the first line owns risk. The register also records the **risk treatment**, the choice and action taken to change a risk: reduce (modify) it, avoid it, share it or accept (retain) it. Where the decision is to accept, the register should show a **risk acceptance**: a documented decision, by someone with the authority to make it, to keep a risk without further treatment, usually within risk appetite and for a set period.

An example entry at Gulf Meridian Bank, a fictional UAE bank:

| Field | Example |
|---|---|
| Risk ID | R-014 |
| Risk statement | Because privileged access to the core banking system is not reviewed regularly, a former administrator's account could be misused, leading to fraudulent transactions and regulatory censure |
| Risk owner | Head of IT Operations |
| Inherent rating (before controls) | High |
| Existing controls | C-031 Quarterly privileged access review; C-044 Joiner-mover-leaver process |
| Residual rating (after controls) | Medium |
| Treatment | Reduce: automate leaver removal by Q2 |
| Status | Open, within appetite after treatment |

| | |
|---|---|
| Typical owner of the register | A second-line risk function maintains the register and the method; each risk is owned by a first-line manager |
| Updated | Continuously, with a formal review at least quarterly for significant risks |
| Connects to | Risk appetite (ratings are judged against it), the control library (existing controls) and the audit report (findings often create or change risks) |

Sessions 04 and 05 teach how to write risk statements and rate them.

## 4. The control library

A **control library** is a catalogue of the organisation's controls, each with an ID, description, owner, frequency, linked risks and obligations, and the evidence it produces. Its value is that one control can be linked to many risks and many obligations, so it is tested once and reused many times.

Each control has a **control owner**, the person accountable for making sure a control is designed, operated and evidenced as described.

| Field | Example |
|---|---|
| Control ID | C-031 |
| Description | Each quarter, system owners review all privileged accounts on in-scope systems; access no longer needed is removed within five working days |
| Control owner | Head of IT Operations |
| Frequency | Quarterly |
| Linked risks | R-014, R-022 |
| Linked obligations | OB-007 (card data standard), OB-012 (internal access control policy) |
| Evidence | Signed review report and removal tickets |

| | |
|---|---|
| Typical owner of the library | A second-line role (often information security, risk or compliance) maintains it; first-line control owners operate the controls |
| Updated | When controls change, and after each test or audit |
| Connects to | Risk register (which risks it reduces), obligations register (which obligations it meets), policy (which statement it implements) and audit reports (test results) |

Session 06 maps controls across ISO/IEC 27001, NIST CSF 2.0 and the CIS Controls.

## 5. The compliance obligations register and the audit report

### The compliance obligations register

A **compliance obligations register** is a record of the obligations that apply to the organisation, showing what each requires, who owns it, which controls meet it and how compliance is shown. For a bank in the UAE it might include, for example:

- the Central Bank of the UAE (CBUAE) Outsourcing Regulation for Banks;
- the CBUAE Consumer Protection Regulation and its Standards, which include rules on protecting customer data;
- PCI DSS v4.0.1, the card industry's data security standard, which the bank must meet under its agreements with the card schemes and its acquiring partners;
- the bank's own information security policy.

Each entry is broken down into specific requirements, each with an owner and the controls that meet it.

| | |
|---|---|
| Typical owner | The compliance function (second line) maintains it and tracks new and changed obligations; first-line owners implement them |
| Updated | Whenever a law, regulation, contract or standard changes, plus a periodic completeness review |
| Connects to | Risk register (non-compliance is a risk), control library (controls meet obligations) and policy (obligations often become policy statements) |

This course explains legal and regulatory obligations at foundation level so you can recognise and track them. It is not legal advice; how a law applies to a specific organisation is a question for qualified legal counsel. Session 07 covers the regulatory landscape.

### The audit report

An **audit report** is the formal output of an audit: its scope, overall conclusion, findings and the actions management has agreed, with owners and due dates. Internal audit issues it to management and, in summary, to the audit committee.

Its building block is the **audit finding**: a documented difference between what should be in place (the criteria) and what was found (the condition), with its cause, its effect and a recommendation. For example: "The policy requires quarterly privileged access reviews (criteria). No review was performed for two of the last four quarters (condition)."

| | |
|---|---|
| Typical owner | The internal audit function (third line) writes and issues it; management owns and completes the agreed actions |
| Updated | Issued once per audit; internal audit then follows up the actions until they are closed |
| Connects to | All the others: findings test whether policy is followed, whether the control library is accurate, whether the risk register is complete and whether obligations are met. Findings often create new risks or change ratings |

Session 09 teaches how to write findings.

## 6. How work flows between the artefacts

The artefacts are a connected system, not a filing cabinet.

```text
New obligation (law, contract, standard)
   -> recorded in the COMPLIANCE OBLIGATIONS REGISTER (compliance)
   -> reflected in POLICY (drafted by second line, approved by board/executive)
   -> assessed as a risk in the RISK REGISTER (owned by first line)
   -> met by controls in the CONTROL LIBRARY (operated by first line)
   -> controls produce EVIDENCE
   -> second line monitors; internal audit tests and issues an AUDIT REPORT
   -> findings and actions update the risk register, control library and policy
   -> summary reported to the board, which adjusts direction and appetite
```

This is the GRC loop from Lesson 01 in practical form: governance (policy and appetite), risk management (risk register), compliance (obligations register), with controls and audit connecting them.

## GCC case

During an internal audit at Gulf Meridian Bank, the auditors pick obligation OB-007, the card industry's requirement to review user access regularly. They ask the compliance team which control meets it. Compliance points to C-031 in the control library. The control library says C-031 runs quarterly and is owned by the Head of IT Operations. The risk register shows R-014, privileged access misuse, rated Medium residual "because C-031 operates". When the auditors ask for evidence, they receive review reports for only two of the last four quarters.

1. Which artefacts did the auditors use, in which order, and who owns each?
2. Which artefact will record the problem, and what will it contain?
3. What should change in the risk register after the audit, and who decides?

## Knowledge check

1. Which artefact would you open to answer "Which controls help us meet the data protection law, and who owns them?"

Answer: The compliance obligations register, which links each obligation to its owner and the controls that meet it. The control library gives the detail of each control.

2. Who normally owns a risk in the risk register: the risk function or a business manager?

Answer: A business (first-line) manager owns the risk. The second-line risk function maintains the register and the method and challenges the ratings.

3. What is the difference between a policy and a procedure?

Answer: A policy states management's intent and rules and is approved at a senior level. A procedure gives the step-by-step instructions for carrying out a task in line with the policy and standards.

## Key terms

- **Audit finding** — A documented difference between what should be in place (the criteria) and what was found (the condition), with its cause, its effect and a recommendation.
- **Audit report** — The formal output of an audit: its scope, overall conclusion, findings and the actions management has agreed, with owners and due dates.
- **Compliance obligations register** — A record of the obligations that apply to the organisation, showing what each requires, who owns it, which controls meet it and how compliance is shown.
- **Control library** — A catalogue of the organisation's controls, each with an ID, description, owner, frequency, linked risks and obligations, and the evidence it produces.
- **Control owner** — The person accountable for making sure a control is designed, operated and evidenced as described.
- **Evidence** — Information that shows a control operated or a requirement was met, such as a log, a signed approval, a report or a system record.
- **Information security management system (ISMS)** — The policies, processes, people, roles and controls an organisation uses to manage information security risk, as specified by ISO/IEC 27001.
- **Inherent risk** — The level of a risk before taking account of existing controls.
- **Policy** — A short, formal statement of management's intent and rules on a topic, approved at a senior level, that everyone in scope must follow.
- **Procedure** — Step-by-step instructions for carrying out a task in line with the relevant policy and standards.
- **Residual risk** — The level of risk that remains after existing controls and treatment.
- **Risk acceptance** — A documented decision, by someone with the authority to make it, to keep a risk without further treatment, usually within risk appetite and for a set period.
- **Risk owner** — The person with the accountability and authority to manage a particular risk.
- **Risk register** — A structured record of identified risks, each with a description, owner, rating, existing controls, treatment decision and status.
- **Risk treatment** — The choice and action taken to change a risk: reduce (modify) it, avoid it, share it or accept (retain) it.
- **Standard (internal)** — A mandatory, specific requirement that supports a policy, for example a minimum password length.

## Summary

- Five core artefacts: policy, risk register, control library, compliance obligations register and audit report.
- Each has an owner: policies are approved by the board or executive, risks are owned by the first line, registers and libraries are usually maintained by second-line roles, and audit reports are issued by internal audit.
- They are linked: obligations shape policy, risks are reduced by controls, controls produce evidence, and audit findings update everything else.
- Evidence is what turns a claim into assurance.
- **Practical takeaway:** pick any control and trace it in both directions, to the risks and obligations it serves and to the evidence it produces. A break in the chain is a finding waiting to happen.

## References

- ISO/IEC 27001:2022 *Information security, cybersecurity and privacy protection — Information security management systems — Requirements*, ISO/IEC: https://www.iso.org/standard/27001
- ISO 31000:2018 *Risk management — Guidelines*, ISO: https://www.iso.org/standard/65694.html
- *Global Internal Audit Standards*, 2024 (effective 9 January 2025), The Institute of Internal Auditors: https://www.theiia.org/en/standards/2024-standards/global-internal-audit-standards/
- PCI DSS v4.0.1, PCI Security Standards Council, document library: https://www.pcisecuritystandards.org/document_library/
- CBUAE Rulebook, Central Bank of the UAE: https://rulebook.centralbank.ae/en
