# S10-L01 — Running GRC as a programme

## Overview

Sessions 01 to 09 gave you the parts of GRC one at a time: governance, policy, risk, controls, compliance, third parties, continuity and audit. An organisation does not experience them one at a time. This lesson shows how the parts run together as one programme with a yearly rhythm, how each artefact feeds the next, and how you will pull everything together in the capstone.

## Learning objectives

- **GRC101-S10-O6** Integrate course skills in the capstone

## 1. Programme, not project

A **project** has a start, an end and a fixed deliverable: "implement a risk register by June". A **GRC programme** is the ongoing, coordinated set of activities, people, artefacts and reporting through which an organisation directs, measures and improves its governance, risk management and compliance; unlike a project, it has no end date. It is a permanent part of how the organisation is run.

The difference matters because many GRC failures start as successful projects. A consultant delivers a policy set, a risk register and a Statement of Applicability (SoA). Everyone celebrates. Twelve months later, the policies have not been reviewed, half the risk owners have left, and the SoA describes controls that were never tested. Nothing was wrong with the documents. What was missing was the programme that keeps them alive.

Session 01 defined **governance, risk and compliance (GRC)** as an integrated way of setting direction, managing uncertainty and meeting obligations, in which the three disciplines share objectives, information, owners and reporting. A programme is how that integration happens in practice. It has four ingredients:

- **Mandate and structure**: a charter, committees and decision rights (Session 02).
- **Artefacts that are kept current**: policies, the risk register, the control library, the obligations register, third-party and continuity records, audit reports (Sessions 03–09).
- **A rhythm**: a calendar of reviews, assessments, tests and reports.
- **Measurement and improvement**: indicators, reporting to the board, and an honest view of maturity (this session).

The NICE Framework work role **Program Management (OG-WRL-010)**, which Session 01 introduced, describes this job: leading and coordinating a defined programme and keeping it aligned with organisational priorities.

## 2. The GRC operating model

A **GRC operating model** is the description of who does which GRC activities, how they work together across the three lines, and which processes, artefacts and tools they use. It answers the questions that a charter leaves open.

| Question | What the operating model says | Course session |
|---|---|---|
| Who directs and oversees? | Board and committees, with their charters and reporting cycle | S02 |
| Who owns risks and controls? | First-line managers, named in the risk register and control library | S01, S04 |
| Who sets the frameworks and challenges? | Second-line roles: risk, compliance, information security, data protection, third-party risk | S01, S03, S07, S08 |
| Who gives independent assurance? | The internal audit function, plus other providers of assurance or advice | S01, S09 |
| Which artefacts are kept, by whom? | Policy framework, risk register, control library and SoA, obligations register, third-party and BIA records, audit findings | S03–S09 |
| What is measured and reported? | KPIs, KRIs and a board report on a fixed cycle | S10 |

Small organisations combine roles: the same person may maintain the risk register and the obligations register. That is fine, provided the Three Lines safeguards from Session 01 hold. In particular, nobody should give assurance over work they designed or operate, which is the self-review threat.

## 3. The yearly rhythm

A programme is easier to run, and much easier to audit, when its activities sit on a calendar. A **GRC calendar** is the planned schedule of recurring GRC activities, such as policy reviews, risk assessments, control tests, third-party reviews, continuity exercises, audits and reports, with owners and dates. The example below is the course's illustration for a mid-sized organisation. Real calendars follow the organisation's own board cycle and regulators' deadlines.

| Quarter | Typical activities |
|---|---|
| Q1 | Board approves the risk appetite statement and GRC plan for the year; annual policy review cycle starts; internal audit plan agreed |
| Q2 | Risk assessment refresh for top risks; tier-1 supplier reviews; first round of control tests |
| Q3 | Business impact analysis refresh and continuity exercise; obligations register review for new laws and regulations |
| Q4 | Second round of control tests; maturity self-assessment; annual GRC report and next year's plan to the board |
| Every month | KRIs collected and checked against thresholds; exceptions and overdue actions followed up |
| Every quarter | KPI and KRI pack to the management committee; one-page report to the board risk committee |

Two rules make a calendar work. First, every activity has a named owner and an evidence output, such as signed minutes, a dated register or a test record. Second, events trigger off-cycle work. A major incident, a new regulation, a new critical supplier or an acquisition reopens the relevant assessments without waiting for the next quarter. ISO 31000:2018, which Session 04 taught, calls this monitoring and review: continual, not annual.

## 4. Traceability: how the artefacts connect

Session 01 showed the GRC loop as a chain from a new obligation, through policy, risk, controls, evidence and audit, back to the board. In a running programme the chain is made explicit with IDs. **Traceability** is the ability to follow a documented link, using IDs, from an obligation or objective through the related risks, controls, tests, findings and indicators to what is reported to the board, and back again.

```text
OBLIGATION  ->  RISK  ->  CONTROL  ->  TEST / EVIDENCE  ->  FINDING / ACTION  ->  INDICATOR  ->  BOARD REPORT
OB-07          R-03      C-12         T-12-Q2              F-04                  KRI-02         "Top risk 2"
```

Here is one chain at Gulf Meridian Bank, the course's fictional UAE bank:

1. **Obligation** OB-07: the bank must protect customer card data (a contractual and industry requirement).
2. **Risk** R-03: because privileged access to the card platform is broad and rarely reviewed, a misused administrator account could expose card data, leading to fraud losses, fines and loss of customer trust.
3. **Control** C-12: quarterly privileged access review on the card platform, owned by the Head of Card Operations.
4. **Test** T-12-Q2: internal audit sampled two quarters and found one review not done.
5. **Finding** F-04: a written finding with condition, criteria, cause, effect and recommendation, plus an agreed action and due date.
6. **Indicator** KRI-02: number of privileged accounts not reviewed in the last 90 days, with thresholds linked to the bank's tolerance.
7. **Board report**: R-03 appears as a top risk, outside tolerance this quarter, with the action and date.

Traceability is what turns a pile of documents into a programme. With it, you can answer the board's hardest question, "How do you know?", by walking the chain. Without it, every report is an opinion.

## 5. What the capstone asks you to do

The capstone is the course's final practical. You build a **GRC programme pack**: the set of linked artefacts and reports that shows how a GRC programme is governed, run, measured and reported for one organisation. Your pack is for a fictional GCC organisation, Al Noor Health Digital Care, described in the exercise for this session. It reuses what you produced in the labs and exercises:

| Pack part | Skills from |
|---|---|
| Governance charter extract and RACI | Session 02 |
| One topic-specific policy, with an exception | Session 03 |
| Risk register extract with treatment and KRIs | Sessions 04 and 05 |
| Control mapping and SoA extract | Session 06 |
| Obligation map | Session 07 |
| Third-party assessment and BIA extract | Session 08 |
| One audit finding | Session 09 |
| KPIs and KRIs, maturity assessment, one-page board report | Session 10 |
| Traceability chains linking the parts | Session 10 |

The rest of this session teaches the last three skills: designing indicators (Lesson S10-L02), reporting to the board (S10-L03) and evaluating maturity (S10-L04). It then looks at the tools that support a programme (S10-L05) and at your own next steps (S10-L06).

## GCC case

Gulf Meridian Bank has just appointed a new Head of GRC. In her first month she finds the following:

- the information security policy was approved three years ago and has not been reviewed since;
- the risk register has 140 risks, 30 of them owned by people who have left the bank;
- the control library and the SoA use different control IDs, so nobody can say which SoA entry a control test supports;
- internal audit's last report raised eight findings, and five actions are past their due date with no update;
- the board risk committee receives a 45-page security report each quarter, which members say they "skim".

1. Which of the four programme ingredients (mandate and structure, current artefacts, rhythm, measurement and improvement) is weakest at the bank? Give evidence for your choice.
2. Where is the traceability chain broken? Name two breaks and the question the board could not answer as a result.
3. Propose three entries for the bank's GRC calendar that would prevent these problems from returning, each with an owner role and an evidence output.

## Knowledge check

1. What is the difference between a GRC project and a GRC programme?

Answer: A project delivers a fixed output and ends, for example a first risk register. A programme is ongoing: it keeps the artefacts current, runs on a calendar, measures performance and reports to the board, with no end date.

2. Why does a GRC calendar need both a fixed schedule and event triggers?

Answer: The schedule makes sure every activity happens and produces evidence. Event triggers, such as a major incident, a new regulation or a new critical supplier, make sure the programme reacts to change without waiting for the next scheduled review.

3. A control test finds that a key control did not operate. Using traceability, name three other artefacts that should change as a result.

Answer: The audit finding and action plan; the residual rating of the linked risk in the risk register; the implementation status in the SoA; and the related indicator and board report. Any three earn the mark.

## Key terms

- **GRC calendar** — The planned schedule of recurring GRC activities, such as policy reviews, risk assessments, control tests, third-party reviews, continuity exercises, audits and reports, with owners and dates.
- **GRC operating model** — The description of who does which GRC activities, how they work together across the three lines, and which processes, artefacts and tools they use.
- **GRC programme** — The ongoing, coordinated set of activities, people, artefacts and reporting through which an organisation directs, measures and improves its governance, risk management and compliance; unlike a project, it has no end date.
- **GRC programme pack** — The set of linked artefacts and reports that shows how a GRC programme is governed, run, measured and reported for one organisation; the course capstone deliverable.
- **Governance, risk and compliance (GRC)** — An integrated way of setting direction, managing uncertainty and meeting obligations, in which the three disciplines share objectives, information, owners and reporting.
- **Traceability** — The ability to follow a documented link, using IDs, from an obligation or objective through the related risks, controls, tests, findings and indicators to what is reported to the board, and back again.

## Summary

- A GRC programme is permanent: mandate and structure, artefacts kept current, a yearly rhythm, and measurement and improvement.
- The operating model says who does what across the three lines; small organisations can combine roles if the self-review safeguard holds.
- A GRC calendar gives every recurring activity an owner and an evidence output, and events trigger off-cycle reviews.
- Traceability links obligation, risk, control, test, finding, indicator and board report by ID, so the programme can answer "How do you know?".
- **Practical takeaway:** pick one top risk you know and try to walk its chain from obligation to board report. Every place you get stuck is a gap in the programme.

## References

- ISO 31000:2018 *Risk management — Guidelines*, International Organization for Standardization (ISO): https://www.iso.org/standard/65694.html
- NIST CSWP 29 *The NIST Cybersecurity Framework (CSF) 2.0*, 26 February 2024, National Institute of Standards and Technology: https://doi.org/10.6028/NIST.CSWP.29
- NICE Framework Components v2.2.0 (JSON), April 2026, National Institute of Standards and Technology: https://csrc.nist.gov/csrc/media/Projects/cprt/documents/nice/v2-2-0_nf_components.json
- *Assurance and Advice in Support of Effective Governance: Three Lines Model*, IIA Statement of Position, July 2026, The Institute of Internal Auditors: https://www.theiia.org/en/resources/statements-of-position/
