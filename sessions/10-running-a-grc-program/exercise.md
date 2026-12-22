# Capstone — GRC programme pack for Al Noor Health Digital Care

## Objectives

The capstone is the course's final practical. By completing it you will show that you can:

- **GRC101-S10-O6** Integrate course skills in the capstone.
- **GRC101-S10-O1** Design KPIs and KRIs for a GRC programme.
- **GRC101-S10-O2** Prepare a one-page board report.
- **GRC101-S10-O3** Evaluate programme maturity against a maturity model.

It also reuses the practical skills from earlier sessions: a policy and an exception (Session 03), a risk register with treatment and KRIs (Sessions 04 and 05), control mapping and SoA entries (Session 06), an obligation map (Session 07), a supplier assessment and a business impact analysis (Session 08), and an audit finding (Session 09). Together these cover course learning outcomes CLO3 to CLO9.

The capstone is required for the course certificate. It is marked out of 100, and the pass mark is 70.

Time: about 80 minutes of guided work in Session 10, then about 8 hours on your own. Submit by the date your instructor gives you.

## Scenario

**Al Noor Health Digital Care (ANDC)** is a fictional subsidiary of Al Noor Health, the course's fictional Abu Dhabi hospital group. It was set up in January 2026 to deliver digital health services at home: telehealth video consultations, remote monitoring of patients with chronic conditions, e-prescriptions with home medicine delivery, and in-app card payments. It has about 140 staff, 20,000 registered patients and six key suppliers. Its board wants to grow to 60,000 patients by the end of 2027 and to bring ANDC into the group's ISO/IEC 27001-aligned ISMS by then.

ANDC's GRC has grown up quickly and unevenly. Policies were adopted "by reference" from the group, a first risk register was drafted by the Chief Technology Officer and never reviewed with business owners, there is no Statement of Applicability, no obligations register and no business impact analysis, and only two of six suppliers have been reviewed. In 2026 there was a three-hour telehealth outage, two privacy complaints linked to home working, and an internal audit that found leavers' accounts still active. The board's Audit and Risk Committee (ARC) has asked: "Are we safe to scale from 20,000 to 60,000 patients next year, and what do you need from us?"

You are ANDC's GRC Analyst. The Head of GRC has asked you to prepare a **GRC programme pack** for the next ARC meeting: a linked set of artefacts that shows how ANDC's GRC programme is governed, run, measured and reported, ending with a one-page board report.

All the facts you need are in the resources for this lesson:

- `S10-capstone-scenario.txt`: the organisation, services, suppliers, what is in place, events in 2026, and the board's risk appetite;
- `S10-andc-metrics-data.csv`: quarterly monitoring data from Q1 to Q3 2026.

Where you must assume a fact, state the assumption in one line. Use only the fictional organisation. Never use real organisations, employers or internal documents. This course explains legal and regulatory obligations at foundation level; it is not legal advice.

## Instructions

Build the pack in eleven parts. Give everything an ID (for example R-01, C-01, OB-01, V1, F-01, KRI-01) and reuse the IDs across parts so that the parts link. You may reuse the templates and your own work from the earlier labs and exercises, adapted to ANDC.

### Part 1: Governance (Session 02)

1. Write a one-page extract of an ANDC security governance charter covering at least six of the twelve charter elements from Lesson S02-L05, including governance structure, decision rights and escalation, and reporting.
2. Build a RACI chart for three decisions: accepting a risk outside appetite; approving a new critical supplier; approving a policy exception. Each decision has exactly one Accountable role.

### Part 2: Policy (Session 03)

1. Write one topic-specific policy, at most two pages, that ANDC is missing: a remote clinical work policy for doctors and nurses working from home. Use the policy structure from Session 03, with document control.
2. Write one policy exception record against your policy, with a risk assessment, compensating controls, an approver role and an expiry date.

### Part 3: Risk register extract (Sessions 04 and 05)

1. Write five risks for ANDC (R-01 to R-05) as well-formed risk statements in the course template: "Because <cause>, <event> could happen, leading to <consequence for an objective>." At least one must concern a supplier and one must concern growth to 60,000 patients.
2. Define ANDC's rating criteria in one short table, using the structure of the Session 05 course criteria (Lesson S05-L02): likelihood 1 Rare to 5 Almost certain over the next 12 months; impact 1 Minimal to 5 Severe, with impact areas that fit ANDC (for example patient safety, patient privacy, service availability, regulatory, financial) and the highest area used; score = likelihood × impact; levels Low (1–4), Medium (5–9), High (10–16) and Critical (20–25); an impact of 5 is never rated below High. Map the levels to the board's appetite.
3. For each risk, record the Session 05 register fields: owner (role); existing controls and whether there is evidence that they operate; inherent likelihood, impact, score and level; residual likelihood, impact, score and level, counting only controls with evidence that they operate; within appetite (Yes or No); a treatment option (Modify, Avoid, Share or Retain, or a combination) with a justification that says why not the main alternative; and at least one KRI ID from Part 8. For a retained risk, say who accepts it and until when.

### Part 4: Control mapping and SoA extract (Session 06)

1. Describe five ANDC controls (existing or planned) with IDs, owners and evidence, and map each to ISO/IEC 27001:2022 Annex A, NIST CSF 2.0 and CIS Controls v8.1, with a mapping strength and a one-line rationale.
2. Write four Statement of Applicability entries for Annex A controls relevant to the facts, with applicability, justification (citing your risk or obligation IDs), implementation status, implementing controls and owner.

### Part 5: Obligation map (Session 07)

1. **Applicability triage.** List at least six candidate instruments for ANDC (laws, regulations, regulators' standards, contracts and voluntary frameworks, using the instruments taught in Session 07). For each, record as in `S07-applicability-triage.csv`: the obligation type (Law, Regulation, Regulator's standard, Contract or Voluntary framework), the binding mechanism (how it binds ANDC, or "Does not bind"), applicability (Yes, Partly, No or Confirm with counsel) and a one-sentence reason that uses a fact from the fact pack. At least one instrument must be **No** or **Partly** with a reason (for example, how the hosted payment page affects card data obligations).
2. **Obligation map.** Map five compliance themes (OB-01 to OB-05) using the columns of `S07-obligation-map-template.csv` (Lesson S07-L06): compliance theme; instruments that impose it, labelled legal or voluntary; key requirement as taught; common control ID (from Part 4); control owner (role); evidence; notes or "check source". Do not add requirement detail from memory: "check source" is a correct answer where Session 07 did not give the detail.

### Part 6: Third parties and continuity (Session 08)

1. Tier all six suppliers (V1–V6) with the course's four factors (criticality of the service, data, access and substitutability, each rated High, Medium or Low) and tiering rule from Lesson S08-L02: **Tier 1 (critical)**, **Tier 2 (significant)** or **Tier 3 (low)**, with a one-line reason each.
2. For one Tier 1 supplier, summarise its due-diligence review: the questionnaire domains that matter most, what the fact pack tells you, each answer you can judge rated **Satisfactory**, **Partially satisfactory**, **Unsatisfactory** or **Not evidenced**, any fourth-party concern, and a recommendation (**Approve**, **Approve with conditions** or **Do not approve**) with the contract or monitoring conditions you would require.
3. Carry out a business impact analysis for two services (S1 and one other) using the Session 08 method (Lesson S08-L04): the impact of losing the service after 1, 4, 8, 24 and 72 hours on your Part 3 impact scale; the catch-up time after restore; dependencies, including suppliers; the maximum tolerable downtime (MTD); a recovery time objective (RTO) no longer than the MTD minus the catch-up time; and a recovery point objective (RPO) from the data loss the service can tolerate. Compare each with the supplier's recovery commitment and record any gap.

### Part 7: Audit finding (Session 09)

Write internal audit's finding from event E3 (access removal for leavers) in the Session 09 finding template (`S09-finding-template.txt`, Lesson S09-L05): a one-line title that states the problem; the five elements condition, criteria, cause, effect (citing your Part 3 risk ID) and recommendation; a significance rating on the course scale (High, Medium or Low) with a one-line reason; and a proposed management action with an owner (one role) and a due date that fits the rating.

### Part 8: KPIs and KRIs (this session, Lesson S10-L02)

1. Using `S10-kpi-kri-template.csv`, define eight indicators: at least three KPIs, at least three KRIs (at least two of them leading) and at least one KCI. You may use measures from the data file or design new ones; at least two must be measures that ANDC does not yet collect.
2. Complete every column, including thresholds tied to the board's appetite or the ARC's tolerances where one exists, the action on amber and red, the Q3 2026 value and RAG where data exists, and the trend.
3. Name one measure from the data file you would **not** report to the board, and say why in one line.

### Part 9: Maturity assessment (this session, Lesson S10-L04)

1. Using `S10-maturity-assessment-template.csv`, rate ANDC on the course's five-level scale for the seven areas, using only evidence from the fact pack, with a rationale for each rating.
2. Give an overall NIST CSF 2.0 Tier with a reason.
3. Set a target level for each area with a reason based on risk, and two roadmap actions for the three areas with the largest gaps.

### Part 10: One-page board report (this session, Lesson S10-L03)

Using `S10-board-report-template.txt`, write ANDC's Q3 2026 report to the ARC, in no more than 450 words. It must answer the ARC's question in its overall position, and request at least one decision.

### Part 11: Traceability and integration note (this session, Lesson S10-L01)

1. Using `S10-traceability-template.csv`, show three traceability chains through your pack, from an obligation or objective to the board report. At least one chain must pass through your audit finding.
2. Write an integration note (150–250 words) for the Head of GRC: the three priorities for ANDC's GRC programme in 2027, why, and one entry each for ANDC's GRC calendar with an owner and evidence output.

### In class (about 80 minutes)

Your instructor runs a guided start to the capstone:

1. **Briefing (10 minutes).** Walk through the fact pack and the deliverable checklist.
2. **Build the spine (30 minutes, in teams of three).** Agree five risk statements, the critical suppliers and three traceability chains. Each learner then writes their own pack; the spine is only a starting point.
3. **Indicators and board report draft (25 minutes, individually).** Draft four of your eight indicators and the overall position and decisions requested blocks of the board report.
4. **Peer review (15 minutes, in pairs).** Swap board report drafts. Apply the "first five lines" test from Lesson S10-L03 and the LIMIT tests from Lesson S10-L02 to two of your partner's indicators.

## Deliverable checklist

Submit the whole pack as text in the **Capstone deliverable** practical, in the order of the parts below. Paste CSV content as text, one row per line.

- Part 1: charter extract with at least six elements; RACI for three decisions, one Accountable each.
- Part 2: remote clinical work policy with document control; one exception record with expiry.
- Part 3: rating criteria table; five well-formed risks with owners, controls and evidence, inherent and residual likelihood, impact, score and level, "within appetite", a treatment option (Modify, Avoid, Share or Retain) with justification, and linked KRI IDs.
- Part 4: five controls mapped to three frameworks with strength and rationale; four SoA entries.
- Part 5: applicability triage of at least six instruments (type, binding mechanism, applicability, reason), including at least one No or Partly; obligation map of five themes (OB-01 to OB-05) with instruments labelled legal or voluntary, requirement, common control, owner, evidence and notes.
- Part 6: six suppliers tiered (Tier 1, 2 or 3) from the four factors; one Tier 1 due-diligence summary with rated answers, fourth-party risk and a recommendation; BIA for two services with impacts over time, MTD, and RTO and RPO justified from them.
- Part 7: one audit finding in the Session 09 template: title, condition, criteria, cause, effect, recommendation, High/Medium/Low rating with reason, management action, owner and date.
- Part 8: eight indicators (at least three KPIs, three KRIs with two leading, one KCI), all columns complete; one measure rejected with a reason.
- Part 9: seven areas rated with evidence and rationale; overall CSF Tier; targets; roadmap actions for the three largest gaps.
- Part 10: board report in the seven blocks, at most 450 words, answering the ARC's question and requesting at least one decision.
- Part 11: three traceability chains (one through the audit finding); integration note of 150–250 words.
- IDs are consistent across all parts; assumptions are stated; only the fictional organisation is used; British English.

## References

- Lessons S10-L01 to S10-L06 in this session.
- Your outputs and the lessons from Sessions 02 to 09.
- ISO/IEC 27001:2022 *Information security, cybersecurity and privacy protection — Information security management systems — Requirements*, ISO/IEC: https://www.iso.org/standard/27001
- NIST CSWP 29 *The NIST Cybersecurity Framework (CSF) 2.0*, 26 February 2024, National Institute of Standards and Technology: https://doi.org/10.6028/NIST.CSWP.29
- CIS Critical Security Controls v8.1, Center for Internet Security: https://www.cisecurity.org/controls/v8-1
- ISO 31000:2018 *Risk management — Guidelines*, International Organization for Standardization (ISO): https://www.iso.org/standard/65694.html
