# S10-L05 — GRC tooling and continuous monitoring

## Overview

As a programme grows, spreadsheets and email start to fail: versions multiply, evidence goes missing and nobody can see the whole picture. Tools can help, but a tool bought before the process is understood usually automates confusion. This lesson compares the main categories of GRC tooling, gives you vendor-neutral criteria for choosing between them, and explains how continuous monitoring changes the way controls and indicators are checked. No products are recommended.

## Learning objectives

- **GRC101-S10-O4** Compare GRC tooling and continuous monitoring approaches

## 1. What tools are for

Whatever the tool, a GRC programme needs it to do five jobs:

1. **Hold the records**: policies, risks, controls, obligations, suppliers, findings and indicators, each with an ID and owner.
2. **Link them**: keep the traceability chain from Lesson S10-L01 intact, so a failed control test shows up against the right risk, SoA entry and obligation.
3. **Run the workflow**: reminders, reviews, approvals, exception expiry, action follow-up.
4. **Collect evidence**: store or point to the evidence each control produces, with dates.
5. **Report**: produce the KPI and KRI pack and the inputs to the board report from the same data.

If you cannot describe how your programme does these five jobs today, on paper or in spreadsheets, a new tool will not fix it.

## 2. Categories of GRC tooling

The market uses many names, and vendors change them often. The course groups tools by what they do.

| Category | What it is | Strengths | Limits |
|---|---|---|---|
| Spreadsheets and shared documents | Registers in spreadsheets; policies in a document library | Cheap, flexible, everyone can use them; good for learning and for small programmes | Weak version control and access control; links between registers break; evidence scattered; reporting is manual |
| Workflow or ticketing tools adapted for GRC | Existing service-management or project tools configured for risks, exceptions and actions | Reuses tools staff know; good for workflow and reminders | Not designed for many-to-many links (control ↔ framework ↔ risk); reporting needs work |
| **GRC platform** | Software that holds GRC records in linked modules (policy, risk, controls, compliance, third parties, audit) with workflow, evidence storage and reporting | One source of records; traceability; workflow; framework content libraries; dashboards | Cost and configuration effort; needs data ownership and process discipline; risk of over-engineering |
| Specialist tools | Tools for one area: third-party risk exchanges, policy management, audit management, privacy management | Deep features for that area | Another silo unless integrated with the main records |
| Monitoring and automation tools | Security and IT tools that produce control data: vulnerability scanners, identity governance, configuration and cloud posture monitoring, the SIEM | Objective, frequent, machine-generated evidence | Produce data, not judgements; need mapping to controls and thresholds |

A **GRC platform** is software that holds an organisation's GRC records, such as policies, risks, controls, obligations, suppliers, audit findings and indicators, in linked modules with workflow, evidence storage and reporting. Some vendors call similar products "integrated risk management" platforms. The label matters less than what the tool does.

Many organisations end up with a combination: a GRC platform for records and workflow, fed by monitoring tools for evidence, with spreadsheets still used for one-off analysis. That is normal.

## 3. Choosing a tool: vendor-neutral criteria

Selection should follow the same governance as any other decision: requirements first, then options, then a decision by someone with authority. Criteria the course recommends:

| Criterion | Questions to ask |
|---|---|
| Fit to your process | Does it support the way your risk method, SoA, exception process and audit follow-up already work, without forcing a different method? |
| Data model and traceability | Can it link one control to many risks, obligations and framework items, and show the chain? Can you use your own IDs? |
| Framework content | Does it hold current versions (for example ISO/IEC 27001:2022, NIST CSF 2.0, CIS Controls v8.1)? Who updates them when frameworks change? |
| Integration and evidence | Can it pull data from your identity, vulnerability, ticketing and cloud tools? Can it import and export in open formats? |
| Security and data residency | Where is the data hosted? Does hosting meet the organisation's own and its regulators' data residency and outsourcing rules? Is it covered by your third-party risk process? |
| Access control and audit trail | Role-based access; segregation of duties between record owners, reviewers and auditors; a tamper-evident history of changes |
| Reporting | Can it produce your KPI and KRI pack and board inputs without manual rework? |
| Usability | Will first-line owners actually use it? |
| Total cost and effort | Licences, configuration, integration, training, internal administration, and the cost of leaving: can you export everything if you change tools? |

Two warnings. First, a GRC platform is itself a third party holding some of your most sensitive information, such as known weaknesses and audit findings. Assess it with the third-party process from Session 08. Second, avoid **lock-in**: make sure your records, IDs and evidence can be exported in a usable format.

NIST's **Open Security Controls Assessment Language (OSCAL)**, a NIST-led initiative developed with industry, provides standard machine-readable formats for control catalogues, system security plans and assessment results. Asking whether a tool can import or export OSCAL is one way to test openness. It is not a requirement for every organisation.

## 4. Continuous monitoring

Traditional assurance checks controls at a point in time: a quarterly review, an annual audit sample. Between checks, a control can fail unnoticed. Continuous monitoring shortens that gap.

NIST SP 800-137 (September 2011) defines **information security continuous monitoring (ISCM)** as maintaining ongoing awareness of information security, vulnerabilities and threats to support organisational risk management decisions. NIST notes that "continuous" and "ongoing" mean that controls and risks are assessed at a frequency sufficient to support risk-based decisions, not literally every second. NIST SP 800-137A (May 2020) describes how to assess an ISCM programme.

Within that, **continuous control monitoring (CCM)** is the automated, frequent testing of specific controls against defined rules, using system data, so that control failures are flagged soon after they occur rather than at the next periodic review. Examples:

- every day, compare the HR leavers list with active accounts and flag any account still active one working day after the leaving date;
- every day, flag critical vulnerabilities on internet-facing systems that are older than 14 days;
- every hour, check cloud storage for publicly accessible buckets holding tagged sensitive data;
- every week, confirm that backups completed and that this quarter's restore test is recorded.

Each rule is in effect a KCI with a threshold, and the flags become exceptions that an owner must resolve. NIST CSF 2.0 has a matching outcome category, Continuous Monitoring (DE.CM): "Assets are monitored to find anomalies, indicators of compromise, and other potentially adverse events."

## 5. Point-in-time, continuous, or both?

| | Periodic (point-in-time) testing | Continuous control monitoring |
|---|---|---|
| How | People sample evidence on a schedule | Automated rules run against system data |
| Best for | Judgement-heavy controls: risk acceptance decisions, policy approval, supplier due diligence quality | Rule-based, data-rich controls: access removal, patching, configuration, backup completion |
| Strength | Considers context and quality, not only presence | Full population, fast detection, cheap per test once built |
| Weakness | Samples can miss failures; failures found months later | Only as good as the rule and the data; produces noise; cannot judge quality |
| Who uses it | All three lines; internal audit for independent assurance | Mainly first and second line; internal audit may rely on it after testing the rules and data |

The practical answer is both. Automate what is rule-based and data-rich, keep human testing for judgement, and remember the reliance principle from Session 01: before internal audit relies on a monitoring rule, it checks that the rule and its data are complete and accurate. A monitoring dashboard is not assurance on its own.

## GCC case

Gulf Meridian Bank's GRC team of four manages 14 linked spreadsheets: risk register, control library, SoA, obligations register, exception register, supplier list and others. Last quarter, two different versions of the risk register went to the board risk committee, and an audit found that three controls marked "implemented" in the SoA had no evidence for six months. The CIO proposes buying "the market-leading GRC platform" that another bank uses and going live in eight weeks. The bank's data protection officer asks where the platform would store the bank's data.

1. Which of the five jobs in section 1 is the spreadsheet set failing at? Give evidence.
2. List four selection criteria the bank should apply before choosing any platform, and explain why "another bank uses it" is not one of them.
3. Which two of the bank's controls would you move to continuous control monitoring first, and which control would you keep under periodic human testing? Explain why.

## Knowledge check

1. What does "continuous" mean in NIST's definition of information security continuous monitoring?

Answer: Controls and risks are assessed at a frequency sufficient to support risk-based security decisions. It does not mean literally non-stop checking of every control.

2. Give one control better suited to continuous control monitoring and one better suited to periodic human testing.

Answer: Continuous: removal of leavers' access, patch age or backup completion, because they are rule-based and data-rich. Periodic: approval of risk acceptances, quality of supplier due diligence or policy approval, because they need judgement.

3. Why should a GRC platform go through the third-party risk process?

Answer: It is a supplier that will hold highly sensitive information, such as known weaknesses, audit findings and risk acceptances. Its hosting, security, data residency, access controls and exit terms must be assessed like any other critical supplier.

## Key terms

- **Continuous control monitoring (CCM)** — The automated, frequent testing of specific controls against defined rules, using system data, so that control failures are flagged soon after they occur rather than at the next periodic review.
- **GRC platform** — Software that holds an organisation's GRC records, such as policies, risks, controls, obligations, suppliers, audit findings and indicators, in linked modules with workflow, evidence storage and reporting.
- **Information security continuous monitoring (ISCM)** — Maintaining ongoing awareness of information security, vulnerabilities and threats to support organisational risk management decisions (NIST SP 800-137).
- **Lock-in** — Dependence on one supplier's tool that makes it hard or costly to change, for example because records cannot be exported in a usable format.
- **Open Security Controls Assessment Language (OSCAL)** — A NIST-led set of standard, machine-readable formats for control catalogues, system security plans and assessment results, used to exchange GRC data between tools.

## Summary

- Any GRC tooling must hold records, link them, run workflow, collect evidence and report; fix the process first, then choose the tool.
- Tool categories range from spreadsheets to GRC platforms, specialist tools and monitoring tools; most organisations combine them.
- Choose with vendor-neutral criteria: process fit, traceability, framework content, integration, security and data residency, audit trail, reporting, usability, total cost and exit.
- ISCM (NIST SP 800-137) means ongoing awareness at a frequency that supports decisions; continuous control monitoring automates rule-based control tests.
- **Practical takeaway:** automate the rule-based, data-rich controls and keep human testing for judgement; check the rules and data before anyone relies on them.

## References

- NIST SP 800-137 *Information Security Continuous Monitoring (ISCM) for Federal Information Systems and Organizations*, September 2011, National Institute of Standards and Technology: https://csrc.nist.gov/pubs/sp/800/137/final
- NIST SP 800-137A *Assessing Information Security Continuous Monitoring (ISCM) Programs: Developing an ISCM Program Assessment*, May 2020, National Institute of Standards and Technology: https://csrc.nist.gov/pubs/sp/800/137/a/final
- NIST Glossary, "information security continuous monitoring", National Institute of Standards and Technology: https://csrc.nist.gov/glossary/term/information_security_continuous_monitoring
- NIST CSWP 29 *The NIST Cybersecurity Framework (CSF) 2.0*, 26 February 2024, National Institute of Standards and Technology: https://doi.org/10.6028/NIST.CSWP.29
- Open Security Controls Assessment Language (OSCAL), National Institute of Standards and Technology: https://pages.nist.gov/OSCAL/
