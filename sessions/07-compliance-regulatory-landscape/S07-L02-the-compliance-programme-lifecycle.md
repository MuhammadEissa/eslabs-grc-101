# S07-L02 — The compliance programme lifecycle

## Overview

Laws, regulations and contracts change every year, and organisations change faster. A list of obligations written once and filed is out of date within months. This lesson describes the compliance programme as a cycle that keeps running: identify obligations, assess them, implement controls, monitor, and report. It is the cycle a compliance function runs every day, and the one regulators expect to see working.

## Learning objectives

- **GRC101-S07-O1** Describe the compliance programme lifecycle

## 1. What a compliance programme is

A **compliance programme** is the organised, continuing set of activities, roles and records an organisation uses to identify its compliance obligations, meet them and show that it meets them. It is run by a **compliance function**, a second-line role (Session 01) that maintains the obligations register, advises the business and monitors compliance, while first-line managers own the obligations that fall on their activities.

The international standard for this work is ISO 37301:2021, *Compliance management systems — Requirements with guidance for use*. Its introduction makes the key point: "Compliance is an ongoing process and the outcome of an organization meeting its obligations." Like ISO/IEC 27001, it follows the common management system structure, with clauses on context, leadership, planning, support, operation, performance evaluation and improvement. Clause 4.5 is titled "Compliance obligations" and clause 4.6 "Compliance risk assessment"; later clauses cover controls and procedures, raising concerns, investigations, compliance reporting, internal audit and management review.

This course uses a simpler, five-step model of the same ground. The five steps are a course teaching model, not ISO 37301's structure; organisations name and divide the steps in different ways.

```text
        +-------------------+
        | 1. IDENTIFY       |  find obligations; horizon scanning
        +---------+---------+
                  |
        +---------v---------+
        | 2. ASSESS         |  applicability, interpretation, gaps, compliance risk
        +---------+---------+
                  |
        +---------v---------+
        | 3. IMPLEMENT      |  controls, policies, owners, training, contracts
        +---------+---------+
                  |
        +---------v---------+
        | 4. MONITOR        |  testing, indicators, breaches, change
        +---------+---------+
                  |
        +---------v---------+
        | 5. REPORT         |  management, board, regulators
        +---------+---------+
                  |
                  +-----> back to 1 (new or changed obligations, findings)
```

## 2. Identify: find the obligations

The first step is to find every obligation that might apply and record it in the compliance obligations register. Sources include:

- **official publications**: national legislation portals, official gazettes and regulators' rulebooks, such as the CBUAE Rulebook;
- **sector regulators' standards and circulars**, such as those of the Department of Health – Abu Dhabi;
- **contracts**: customer, supplier, card scheme and acquirer agreements, and licence conditions;
- **voluntary commitments**: certifications held, frameworks adopted by board decision, industry codes signed;
- **internal policy**, which itself often restates external obligations.

Regulators can expect this step to be done formally. The Abu Dhabi Healthcare Information and Cyber Security Standard (ADHICS) V2 requires each health entity to "identify and maintain records of all legislative, regulatory, and governmental executive orders and circulars relevant and applicable to its business", with references, the people involved, compliance checklists, reporting obligations and escalation.

Identification never finishes. **Horizon scanning** is the regular watch for new or changed laws, regulations, standards and contracts before they take effect, so that the organisation has time to prepare. For example, the CBUAE Rulebook shows a new Operational Risk Management Regulation (C 1/2026), effective from 14 September 2026, which replaces the 2018 Operational Risk Regulation. A UAE bank that was scanning the horizon saw it coming; one that was not found out at its next inspection.

Each register entry should name an **obligation owner**: the first-line manager accountable for meeting the obligation in their area. The compliance function maintains the register; it does not own every obligation.

## 3. Assess: does it apply, what does it require, where are the gaps?

Assessment has four parts.

1. **Applicability assessment.** An **applicability assessment** is deciding whether and how far an obligation applies to the organisation, and recording the reason. Lesson S07-L04 shows why this matters: the UAE PDPL excludes some kinds of data and some organisations from its scope, so "Does it apply?" can have the answer "to part of our data only".
2. **Interpretation.** What does the obligation actually require of us? Where the wording is unclear or the stakes are high, legal counsel interprets it. The compliance function records the interpretation so that it is applied consistently.
3. **Gap assessment.** A **gap assessment** compares the organisation's current practices and controls with what an obligation requires, to find what is missing or weak. The output is a list of gaps, each with an owner.
4. **Compliance risk.** **Compliance risk** is the risk of failing to meet a compliance obligation, rated by likelihood and consequence like any other risk. Gaps that create significant compliance risk go into the risk register (Session 04), so that they are rated, owned and treated alongside other risks. ADHICS says the same: "Risk of such non-compliance shall be recorded in the entity's enterprise risk manual and shall be suitably managed."

## 4. Implement: turn obligations into controls

Implementation is where the obligation becomes something people do. Typical actions:

- **design or adjust controls** and record them in the control library, linked to the obligation (Session 06 showed how to map controls across frameworks);
- **update policies and standards** so that the requirement is stated in the organisation's own words (Session 03);
- **change contracts**, for example adding audit rights or breach-notification clauses to supplier agreements;
- **train** the people affected, and record the training;
- **assign owners and evidence**: each control has a control owner and produces evidence that it operates.

Wherever possible, implement one **common control** that meets several obligations at once, rather than a separate control for each law or standard. One incident response procedure can serve data protection law, a banking regulation and a contract, provided it meets the strictest timing and content among them. Lesson S07-L06 shows how.

## 5. Monitor: is it still working?

**Compliance monitoring** is the ongoing checking, mainly by the compliance function and the first line, that obligations are being met and that the controls meeting them work. It includes:

- **testing** a sample of controls against the obligation (for example, checking ten recent supplier contracts for the required clauses);
- **indicators**, such as the percentage of staff who completed mandatory training, or the number of breach notifications made on time;
- **breach and issue handling**: when an obligation is missed, recording it, fixing it, finding the cause and, where the law or regulator requires, reporting it;
- **change triggers**: a new system, product, supplier or country can change which obligations apply, so it sends the item back to step 1.

Monitoring is not the same as internal audit. Second-line monitoring is continuous and owned by management; internal audit, the third line, gives independent assurance that the whole programme works. ADHICS, for example, expects an annual audit programme and independent audits "at least annually or in case of any significant change".

## 6. Report: tell the people who need to know

Reporting closes the cycle and starts the next one.

| Audience | What they receive | Example |
|---|---|---|
| Obligation and control owners | Gaps, failed tests, actions due | Monthly compliance dashboard |
| Senior management | Status by obligation, overdue actions, new obligations coming | Quarterly compliance report |
| Board or board committee | Significant compliance risks, breaches, regulatory relationships | Report to the board audit or risk committee |
| Regulators | Required notifications and periodic returns | ADHICS periodic compliance status submitted to DoH; CBUAE outsourcing reporting |

A **regulatory notification** is a report the organisation must send to a regulator within a set time when a specified event happens, such as a data breach or a major disruption. Notifications are obligations in their own right, often with clocks measured in hours, so they need owners, templates and rehearsal before they are needed.

The table below shows who does what across the cycle, using the Three Lines Model from Session 01.

| Step | First line (management) | Second line (compliance function) | Third line (internal audit) |
|---|---|---|---|
| Identify | Flags new contracts, products, countries | Maintains register, horizon scanning | Checks the register is complete |
| Assess | Provides facts about its activities | Leads applicability and gap assessment; involves legal counsel | Independent view on the method |
| Implement | Owns and operates controls | Advises, sets policy, checks design | — |
| Monitor | Self-assesses, reports breaches | Tests, tracks indicators | Audits the programme |
| Report | Reports to the second line | Reports to management, board, regulators | Reports to the audit committee |

## GCC case

Gulf Meridian Bank is a fictional UAE bank. In August 2026 its compliance analyst, reviewing the CBUAE Rulebook, notices the new Operational Risk Management Regulation (C 1/2026), effective 14 September 2026. Among other things, it requires a licensed financial institution to notify the Central Bank within 4 hours of events that significantly affect its critical operations, and within 72 hours of any high-risk incident, with high-risk criteria defined in board-approved policies.

The bank's current incident procedure says: "Notify regulators as required." The obligations register still lists the 2018 Operational Risk Regulation. Nobody has told the head of IT operations or the CISO.

1. Walk the new regulation through the five lifecycle steps. Name one concrete action for each step.
2. Who should own the obligation to notify the Central Bank within 4 hours, and what should the compliance function do?
3. What evidence would show internal audit, a year later, that the bank meets the notification requirement?

## Knowledge check

1. Name the five steps of the compliance programme lifecycle used in this course, in order.

Answer: Identify obligations, assess, implement, monitor and report, after which the cycle starts again.

2. What is the difference between compliance monitoring and internal audit?

Answer: Compliance monitoring is ongoing checking by the compliance function and the first line that obligations are met and controls work. Internal audit is the third line's independent assurance that the whole compliance programme is effective.

3. Why should a significant compliance gap be recorded in the risk register as well as the obligations register?

Answer: So that the compliance risk is rated, owned and treated alongside the organisation's other risks, and reported against its risk appetite.

## Key terms

- **Applicability assessment** — Deciding whether and how far an obligation applies to the organisation, and recording the reason.
- **Common control** — A single control in the organisation's control library designed to meet requirements from several obligations or frameworks at once.
- **Compliance function** — The second-line role that maintains the obligations register, advises the business on its obligations, monitors compliance and reports on it.
- **Compliance monitoring** — The ongoing checking, mainly by the compliance function and the first line, that obligations are being met and that the controls meeting them work.
- **Compliance programme** — The organised, continuing set of activities, roles and records an organisation uses to identify its compliance obligations, meet them and show that it meets them.
- **Compliance risk** — The risk of failing to meet a compliance obligation, rated by likelihood and consequence like any other risk.
- **Gap assessment** — Comparing the organisation's current practices and controls with what an obligation requires, to find what is missing or weak.
- **Horizon scanning** — The regular watch for new or changed laws, regulations, standards and contracts before they take effect, so that the organisation has time to prepare.
- **Obligation owner** — The first-line manager accountable for meeting a compliance obligation in their area.
- **Regulatory notification** — A report the organisation must send to a regulator within a set time when a specified event happens, such as a data breach or a major disruption.

## Summary

- A compliance programme is a continuing cycle, not a one-off list; ISO 37301:2021 is the international standard for compliance management systems.
- The course model has five steps: identify, assess, implement, monitor, report, then back to identify.
- Assessment covers applicability, interpretation, gaps and compliance risk; significant gaps go into the risk register.
- Implementation turns obligations into controls, policies, contract clauses and training, preferably through common controls.
- **Practical takeaway:** give every obligation an owner, link it to the controls that meet it, and set a horizon-scanning routine so that the next new regulation is found before it takes effect.

## References

- ISO 37301:2021 *Compliance management systems — Requirements with guidance for use*, International Organization for Standardization (ISO): https://www.iso.org/standard/75080.html
- Abu Dhabi Healthcare Information and Cyber Security Standard (ADHICS), Version 2, May 2024, Department of Health – Abu Dhabi: https://www.doh.gov.ae/-/media/78A323607B4C4ACAA58D0C9ACCFB3D59.ashx
- Operational Risk Management Regulation, C 1/2026, Central Bank of the UAE Rulebook: https://rulebook.centralbank.ae/en/rulebook/operational-risk-management-regulation
- CBUAE Rulebook, Central Bank of the UAE: https://rulebook.centralbank.ae/en
