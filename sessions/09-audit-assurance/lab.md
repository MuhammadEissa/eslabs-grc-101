# Lab 09 — Write three audit findings

## Objectives

By the end of this lab you will be able to:

- **GRC101-S09-O4** Plan tests for five controls: test of design, test of operating effectiveness, population and source, sample size, selection method, test methods and expected evidence.
- **GRC101-S09-O6** Evaluate five evidence items and decide whether each supports a finding, no finding, an opportunity for improvement or more work.
- **GRC101-S09-O5** Write three audit findings with condition, criteria, cause, effect and recommendation, plus a significance rating and a proposed management action.
- **GRC101-S09-O3** Keep design testing and operating-effectiveness testing separate in your plan.

Time: about 1.5 hours. Allow about 15 minutes for Part A, 15 for Part B, 35 for Part C and 5 for the second look, and the rest to finish your findings.

## Scenario

Gulf Meridian Bank is the fictional UAE bank you have met throughout this course. In Session 06 you mapped eight controls from its control library to ISO/IEC 27001:2022, NIST CSF 2.0 and the CIS Controls. Internal audit now wants to know whether five of them actually work.

Earlier this year, internal audit report IA-2026-04 found that privileged access reviews (control C-031) were not performed in two of four quarters. Management agreed action ACT-131 (automated review reminders and escalation to the CISO) and reported it closed on 30 June 2026. The audit committee has asked for a follow-up audit that covers C-031 and four other controls on the bank's access and resilience risks.

You are an internal auditor in the bank's internal audit function, the third line. You report to a senior auditor, who will review your work before anything reaches management.

**Engagement:** IA-2026-11 Access and resilience controls (follow-up) · **Test period:** 1 January to 30 September 2026 · **Fieldwork:** 5 to 16 October 2026

**Controls in scope** (from the control library, v4.2):

| ID | Description | Owner | Frequency |
|---|---|---|---|
| C-031 | Each quarter, system owners review all privileged accounts on in-scope systems; access no longer needed is removed within five working days | Head of IT Operations | Quarterly |
| C-052 | Multi-factor authentication (MFA) is required for all remote access to the bank's network and for all administrative access to servers, network devices and cloud consoles | Head of IT Security Operations | Continuous |
| C-063 | Core banking and card platform databases are backed up daily to an isolated, immutable store; a sample of backups is restored and checked each quarter | Head of IT Infrastructure | Daily; restore test quarterly |
| C-070 | The security operations centre (SOC) monitors security information and event management (SIEM) alerts 24/7 and triages every high-severity alert within 15 minutes | Head of IT Security Operations | Continuous |
| C-090 | Entry to the primary data centre is by personal badge and PIN; the access list is reviewed every quarter by Facilities Security | Head of Facilities | Continuous; review quarterly |

The evidence pack (`S09-evidence-pack.txt`) has three sections:

- **Section 1:** the criteria (extracts from the bank's standards and procedures) and the risk register extract.
- **Section 2:** the populations available for testing.
- **Section 3:** the evidence collected during fieldwork, in five items E1 to E5.

## Instructions

### Part A: plan the tests (about 15 minutes)

1. Download `S09-evidence-pack.txt`, `S09-control-test-worksheet.csv` and `S09-finding-template.txt` from this lesson's resources.
2. Read **Sections 1 and 2 only**. Do not read Section 3 yet: an auditor plans the test before seeing the results.
3. For each of the five controls, write one **test of design** step and the **test of operating effectiveness** (Lesson S09-L03).
4. Record the **population**, its **source** and its **size**.
5. Choose the **sample size** using the course convention and its rules in Lesson S09-L04. If you depart from the table, say which rule you applied.
6. Choose the **selection method** and the **test methods** (inquiry, observation, inspection, re-performance), and describe the **evidence** you expect to see if the control works.

### Part B: evaluate the evidence (about 15 minutes)

1. Now read **Section 3** (E1 to E5).
2. For each evidence item, decide the outcome: **finding**, **no finding**, **opportunity for improvement**, **more evidence needed** or **scope limitation** (Lesson S09-L05).
3. In the worksheet, justify each decision in two or three sentences using the five questions: valid criteria; verified condition; sufficient evidence; any other explanation (for example an approved exception); significance. Comment on the reliability of the evidence where it matters.
4. Some items contain more than one issue, and some apparent problems are not problems at all. Read carefully.

### Part C: write three findings (about 35 minutes)

1. Choose the **three** evidence items that support a finding.
2. For each, write a finding using `S09-finding-template.txt`: title, condition, criteria, cause, effect, recommendation, significance rating (course scale: High, Medium, Low) and a proposed management action with an owner (a role) and a due date.
3. Use only facts from the evidence pack. State numbers, dates, the period and the sample. Cite criteria by document, version and section. Link the effect to the risk register IDs in Section 1. Make each recommendation address the root cause.
4. Keep each finding to about 150–250 words.

### Second look (about 5 minutes)

Take a break, then read one finding as if someone else wrote it. Mark the weakest element (often the cause or the recommendation) and rewrite it in one sentence.

## Deliverable checklist

Submit everything as text in the **Lab 09 deliverable** practical.

- A test plan for all five controls: design step, operating-effectiveness test, population and source, population size, sample size (with the rule used), selection method, test methods and expected evidence.
- An outcome for each of the five evidence items (E1 to E5), with a two- or three-sentence justification that addresses evidence reliability, sufficiency and any other explanation.
- Three findings, each with title, condition, criteria, cause, effect, recommendation, significance rating and proposed management action (owner role and due date).
- Conditions state facts with numbers, dates, period and sample; no adjectives in place of facts.
- Criteria cite the document, version and section from the evidence pack.
- Causes explain *why*, not *what*; recommendations remove the cause and do not just say "ensure compliance".
- Effects are realistic and cite risk register IDs; no overstated claims such as calling an exposure an incident.
- Only the fictional organisation and the facts in the evidence pack; no real employer names or documents.

## References

- *Global Internal Audit Standards*, 2024 (effective 9 January 2025), Standards 13.4, 13.6, 14.1, 14.2, 14.3 and 14.4, The Institute of Internal Auditors: https://www.theiia.org/en/standards/2024-standards/global-internal-audit-standards/
- ISO 19011:2026 *Guidelines for auditing management systems*, ISO: https://committee.iso.org/standard/88984.html
- NIST SP 800-53A Rev. 5, *Assessing Security and Privacy Controls in Information Systems and Organizations*, January 2022, NIST: https://csrc.nist.gov/pubs/sp/800/53/a/r5/final
- Lessons S09-L03 (design and operating effectiveness), S09-L04 (evidence and sampling) and S09-L05 (findings and judging evidence) in this session; Session 03 (policy exceptions) and Session 06 (the control library).
