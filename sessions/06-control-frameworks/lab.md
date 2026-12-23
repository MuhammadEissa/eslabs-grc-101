# Lab 06 — Control mapping for Gulf Meridian Bank

## Objectives

By the end of this lab you will be able to:

- **GRC101-S06-O5** Map eight controls from a bank's control library to ISO/IEC 27001:2022 Annex A, NIST CSF 2.0 and CIS Controls v8.1, with a mapping strength and a rationale for each link.
- **GRC101-S06-O6** Correct and write Statement of Applicability entries with specific, factual and traceable justifications.
- **GRC101-S06-O1** Classify each control by type and category before you map it.

Time: about 1.5 hours. Allow about 40 minutes for Part A, 20 for Part B, 5 for Part C and 5 for the second look, and the rest to finish any remaining rows.

## Scenario

Gulf Meridian Bank is the fictional UAE bank you have met throughout this course. It holds an ISO/IEC 27001:2022 certificate for its information security management system (ISMS), reports to its board risk committee using NIST CSF 2.0, and has adopted the CIS Controls v8.1 as the technical baseline for IT. The Head of GRC wants one control library mapped to all three frameworks, so that each control is tested once and the results are reused for the ISO/IEC 27001 surveillance audit, the CSF Current Profile and the regulator's questionnaires.

You are a GRC analyst in the second line. Your first task is to map eight controls. Your second is to fix a colleague's draft Statement of Applicability (SoA) entries before the ISMS manager sends the SoA to the information security steering committee.

**Controls to map** (from the bank's control library):

| ID | Description | Owner | Frequency | Evidence |
|---|---|---|---|---|
| C-031 | Each quarter, system owners review all privileged accounts on in-scope systems; access no longer needed is removed within five working days | Head of IT Operations | Quarterly | Signed review reports; removal tickets |
| C-052 | Multi-factor authentication (MFA) is required for all remote access to the bank's network and for all administrative access to servers, network devices and cloud consoles | Head of IT Security Operations | Continuous | Configuration export; quarterly exception report |
| C-058 | Operating system and application security patches are deployed through automated patch management every month; critical patches on internet-facing systems within 14 days | Head of IT Operations | Monthly | Patch compliance report |
| C-063 | Core banking and card platform databases are backed up daily to an isolated, immutable store; a sample of backups is restored and checked each quarter | Head of IT Infrastructure | Daily; restore test quarterly | Backup job logs; restore test records |
| C-070 | The security operations centre (SOC) monitors security information and event management (SIEM) alerts 24/7 and triages every high-severity alert within 15 minutes | Head of IT Security Operations | Continuous | Alert queue metrics; sampled tickets |
| C-077 | All staff complete security awareness training on joining and every year, and receive at least four phishing simulations a year | CISO | Annual; quarterly simulations | Training completion report; simulation results |
| C-083 | Procurement includes the bank's standard security schedule (incident notification, right to audit, data protection, return or deletion of data at exit) in every IT service contract; Legal approves any deviation | Head of Procurement | Every new or renewed contract | Contract register; signed schedules; deviation approvals |
| C-090 | Entry to the primary data centre is by personal badge and PIN; the access list is reviewed every quarter by Facilities Security | Head of Facilities | Continuous; review quarterly | Badge system configuration; access list reviews |

**Facts for the SoA** (true at the time of the lab):

- The digital channels team (12 developers) builds the mobile banking app in-house. The internet banking portal is developed and maintained by an external software vendor under contract.
- The bank uses a cloud email and collaboration service for all staff. A cloud security standard has been drafted but not yet approved; cloud configuration is reviewed only when projects ask.
- Internal audit report IA-2026-04 found that C-031 privileged access reviews were not performed in two of the last four quarters. Action ACT-131 (automated review reminders and escalation to the CISO) is due by the end of next quarter.
- Backups (C-063) are in place for core banking and the card platform. Restore tests in the last four quarters were all completed and passed.
- Badge access (C-090) protects the primary data centre. The disaster recovery site is a colocation facility run by a provider whose contract includes the bank's security schedule.

**Risk register and obligations extract** (use these IDs in your justifications):

| ID | Item |
|---|---|
| R-014 | Privileged access misuse on core banking (risk) |
| R-022 | Insider fraud (risk) |
| R-031 | Ransomware encrypts core banking data (risk) |
| R-036 | Phishing leads to stolen staff credentials (risk) |
| R-040 | A supplier's security failure exposes customer data (risk) |
| R-045 | Unauthorised physical access to the data centre (risk) |
| R-048 | Vulnerabilities in mobile or internet banking software are exploited (risk) |
| R-053 | Misconfigured cloud services expose bank data (risk) |
| OB-007 | Card data standard: review user access regularly (obligation) |
| OB-012 | Internal access control policy (obligation) |
| OB-019 | Regulator's outsourcing requirements for material service providers (obligation) |

**A colleague's draft SoA entries** (each one needs correcting):

| Annex A control | Applicable? | Justification | Implementation status | Implementing controls | Evidence / reference | Owner |
|---|---|---|---|---|---|---|
| 8.2 Privileged access rights | Yes | Best practice | Implemented | C-031 | | CISO |
| 8.28 Secure coding | No | We buy our software | | | | |
| 8.30 Outsourced development | No | Not yet implemented | | | | |
| 5.23 Information security for use of cloud services | No | All our systems are on premises | | | | |
| 7.2 Physical entry | Yes | | Implemented | | | Facilities |

## Instructions

### Part A: map the controls (about 40 minutes)

1. Download `S06-control-mapping-template.csv` and `S06-framework-extract.txt` from this lesson's resources. The extract lists the Annex A control titles, CSF 2.0 subcategories and CIS v8.1 Safeguards you may choose from, including some that do not fit. Use only IDs from the extract or from the official sources in the references.
2. For each of the eight controls, record its primary **type** and **category** (Lesson S06-L01).
3. For each framework, choose the **primary** mapping: one Annex A control, one CSF 2.0 subcategory and one CIS v8.1 Safeguard. Add at most one secondary mapping per framework where it really applies. If nothing fits, write "None" and treat it as a gap.
4. Rate each primary mapping **full**, **partial** or **none** (Lesson S06-L05), and write a one-line rationale that explains the rating.
5. Write every reference with its ID and title, for example "8.13 Information backup", "PR.DS-11" or "CIS v8.1 11.2 Perform Automated Backups". Do not use ISO/IEC 27001:2013 or CSF 1.1 identifiers.

### Part B: correct the draft SoA entries (about 20 minutes)

1. Download `S06-soa-template.csv`.
2. Rewrite each of the five draft entries using the facts above. For every entry, decide applicability, write a justification that cites risk or obligation IDs (or, for an exclusion, the fact that makes the control unnecessary), set an honest implementation status, and name the implementing controls, evidence and owner (a role).
3. Write one new entry from scratch for **8.13 Information backup**.
4. Where a control is applicable but not fully implemented, say what action will close the gap and by when, if the facts tell you.

### Part C: gap note (about 5 minutes)

Write a short note to the Head of GRC (60–120 words) that names:

- any control that maps to **none** in a framework, and what that means;
- the mapping you rated **partial** that worries you most, and what extra control or evidence would make coverage full;
- one thing the bank must do before telling the regulator that its controls "meet" any framework.

### Second look (about 5 minutes)

Take a break, then read your Part B entries as if someone else wrote them. Mark one justification that is vague, untrue or untraceable, and rewrite it.

## Deliverable checklist

Submit everything as text in the **Lab 06 deliverable** practical.

- Mapping table for all eight controls: type, category, Annex A, CSF 2.0 and CIS v8.1 primary mappings, each with a strength.
- A one-line rationale for each control, explaining every partial or none.
- All references written with ID and title (CSF: ID), using only ISO/IEC 27001:2022, CSF 2.0 and CIS v8.1 identifiers.
- Five corrected SoA entries and one new entry for 8.13, each with applicability, justification, status, implementing controls, evidence and owner.
- Justifications cite risk or obligation IDs, or the fact behind an exclusion; no "best practice" or "not relevant".
- Implementation status consistent with the audit finding and the other facts.
- Gap note of 60–120 words.
- Only the fictional organisation used; no real employer names, real internal documents or invented framework IDs.

## References

- ISO/IEC 27001:2022 *Information security, cybersecurity and privacy protection — Information security management systems — Requirements*, ISO/IEC: https://www.iso.org/standard/27001
- ISO/IEC 27002:2022 *Information security, cybersecurity and privacy protection — Information security controls*, ISO/IEC: https://www.iso.org/standard/75652.html
- NIST CSWP 29, *The NIST Cybersecurity Framework (CSF) 2.0*, 26 February 2024, NIST: https://doi.org/10.6028/NIST.CSWP.29
- NIST, CSF 2.0 Informative References: https://www.nist.gov/cyberframework/csf-20-informative-references
- CIS Controls Assessment Specification for Controls v8.1, Center for Internet Security: https://cas.docs.cisecurity.org/en/latest/
- CIS Controls Navigator (v8.1 mappings), Center for Internet Security: https://www.cisecurity.org/controls/cis-controls-navigator
- Lessons S06-L01 (types and categories), S06-L02 (Annex A), S06-L03 (CSF 2.0), S06-L04 (CIS Controls) and S06-L05 (mapping and the SoA) in this session.
