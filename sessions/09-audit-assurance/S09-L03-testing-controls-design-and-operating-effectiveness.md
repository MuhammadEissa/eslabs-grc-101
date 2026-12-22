# S09-L03 — Testing controls: design and operating effectiveness

## Overview

"Do we have a control?" and "Does the control work?" are different questions, and auditors answer them with different tests. A control can look perfect on paper and never run; it can also run every day exactly as written and still miss the risk. This lesson separates the test of design from the test of operating effectiveness, shows the methods auditors use for each, and applies them to controls from Gulf Meridian Bank's control library that you mapped in Session 06.

## Learning objectives

- **GRC101-S09-O3** Distinguish test of design from test of operating effectiveness

## 1. Two questions about every control

Session 06 described a control by what it achieves, with an owner, a frequency and evidence. Testing a control asks two questions, in this order:

1. **Is it designed well?** If the control is performed exactly as described, by the right person, would it address the risk and meet its objective?
2. **Did it operate as designed?** Was it actually performed, as described, consistently, throughout the period under review?

A **test of design** is a test of whether a control, as described and put in place, is capable of meeting its objective and addressing the risk if it operates as intended. A **test of operating effectiveness** is a test of whether a control operated as designed, consistently and by the right people, throughout a defined test period.

GIAS 2024 describes the same sequence for internal audit planning: "For the most significant risks, assessing the adequacy of the design of the controls helps internal auditors determine which controls to continue testing for operating effectiveness." Design comes first because testing the operation of a badly designed control wastes time: even a perfect sample would not show that the risk is managed.

When a test fails, the result is a **control deficiency**: a shortfall in a control's design or operation that means a risk is not managed as intended. It is useful to say which kind:

- A **design deficiency** exists when a control needed to meet an objective is missing, or is designed so that it would not meet the objective even if it operated as described.
- An **operating deficiency** exists when a well-designed control did not operate as designed, was performed late or inconsistently, or was performed by someone without the authority or competence to do it.

## 2. Testing design

A test of design starts from the control description in the control library and asks whether it is fit for the risk. Useful questions:

| Question | Example of a design weakness |
|---|---|
| Does the control address the risk it is linked to? | A firewall rule review that checks only rule *documentation*, not whether rules are still needed |
| Does it cover the full scope? | Patching applies only to servers registered in the patch tool, not all servers in the asset inventory |
| Is the right person doing it, with authority and independence? | A system administrator reviews his own privileged access |
| Is the frequency and timing right for the risk? | A leaver's access removed at the monthly review instead of on the leaving date |
| Is it precise enough to catch the problem? | A reviewer is asked to "confirm the list looks reasonable" without criteria for what to remove |
| Does it produce evidence? | Reviews are done on screen with nothing recorded |
| What happens to exceptions? | Failed backup jobs raise an alert, but no one is assigned to act on it |

The usual technique is a **walkthrough**: tracing one occurrence of a process or control from start to finish, through documents and systems and by talking to the people involved, to confirm how it really works. GIAS calls directly observing a process "also known as performing a walk-through". A walkthrough tests design and confirms that the control has been put in place at least once. It does **not** show that the control worked all year.

## 3. Testing operating effectiveness

A test of operating effectiveness looks at a defined **test period**, the span of time over which the auditor wants to conclude that a control operated, such as 1 January to 30 September 2026. It asks, for each occurrence tested:

- **Did it happen?** Is there evidence the control was performed?
- **On time?** At the frequency and within the deadlines in the description?
- **By the right person?** Someone with the authority and independence the design requires?
- **As described?** Every step, including follow-up of exceptions?
- **Consistently?** Across the whole period, not just the month before the audit?

Because a control may run hundreds of times in a period, auditors usually test a **sample** of occurrences (Lesson S09-L04). A control that is designed well but missed two of nine monthly runs has an operating deficiency.

| | Test of design | Test of operating effectiveness |
|---|---|---|
| Question | Would it work if performed as described? | Did it work, as described, throughout the period? |
| When | First, usually during planning | After design is confirmed adequate |
| Typical evidence | Control description, process walkthrough, one occurrence, configuration | Records of a sample of occurrences across the test period |
| Typical failure | Design deficiency: missing, wrong scope, wrong person, no evidence | Operating deficiency: missed, late, incomplete, wrong person |
| Effect of failure | Do not test operation; report the design issue | Report how often and how badly it failed |

## 4. Test methods

Auditors combine four methods. NIST SP 800-53A Rev. 5 groups the same ideas into three assessment methods: examine, interview and test.

| Method | What the auditor does | Strength of the evidence |
|---|---|---|
| **Inquiry** (interview) | Asks the control owner or performer how the control works | Weakest on its own: it shows what people *say* happens. Use it to understand and to corroborate, never as the only evidence |
| **Observation** | Watches the control being performed | Good for that moment, but people may behave differently when watched |
| **Inspection** (examine) | Examines records, logs, configurations, signed reviews, tickets | Strong when the records are complete and come from a reliable source |
| **Re-performance** (test) | Performs the control again independently, such as re-running a report or restoring a backup, and compares the result | Strongest: the auditor sees the result directly |

ISO 19011:2026 notes that objective evidence "can be obtained through observation, measurement, test or by other means". A common rule in audit practice is that **inquiry alone is never enough** to conclude that a control works: back it up with inspection, observation or re-performance.

**Manual and automated controls.** A **manual control** is performed by a person, such as a signed review. An **automated control** is performed by a system without human action once configured, such as MFA enforced by an identity provider. Manual controls vary from day to day, so they need samples across the period. An automated control does the same thing every time unless its configuration changes, so auditors often test one occurrence plus evidence that the configuration did not change during the period. That second part depends on **IT general controls**: the controls over the IT environment, such as change management and administrator access, that keep automated controls working as configured.

## 5. Worked example: C-063 backups at Gulf Meridian Bank

Control C-063 in the bank's library: *Core banking and card platform databases are backed up daily to an isolated, immutable store; a sample of backups is restored and checked each quarter.* Owner: Head of IT Infrastructure. Test period: 1 January to 30 September 2026.

**Test of design**

- Inspect the control description and the backup standard: are both databases in scope? Is the store isolated and immutable? (Ransomware risk R-031 depends on it.)
- Walk through one day: the backup job, its log, the alert on failure and who receives it.
- Ask what happens when a job fails. If the description says nothing, check how failures are handled in practice; a design with no failure handling is a weakness.
- Inspect one quarterly restore test record: was the restore checked for completeness and integrity, and signed?

**Test of operating effectiveness**

- From the backup system (not from a spreadsheet kept by the team), extract the list of daily jobs for the period and select a sample of days. For each, inspect the job log: completed, both databases, written to the isolated store.
- Inspect all three quarterly restore test records in the period (Q1–Q3): performed on time, results checked, issues followed up.
- Optionally re-perform: ask to observe, or re-perform with the team, a restore of one sampled backup into a test environment.

If the walkthrough had shown that the card platform database was not in the backup job at all, the auditor would stop there and report a design deficiency. There would be no point sampling 20 days of a job that cannot protect the card platform.

## GCC case

Gulf Meridian Bank's control C-058 reads: *Operating system and application security patches are deployed through automated patch management every month; critical patches on internet-facing systems within 14 days.* An auditor walks through the September cycle with the Head of IT Operations:

- The patch tool deploys monthly to every server registered in it. The asset inventory lists 412 servers; the patch tool lists 371. Operations says the other 41 are "legacy or special" and are patched "when the team has time".
- The 14-day deadline for critical patches is measured from the date the vendor releases the patch, but the tool's report only shows the deployment date.
- The monthly patch compliance report is produced by an engineer and emailed to the Head of IT Operations, who replies "noted".
- The Head of IT Operations says: "It works every month; you can see the September report."

Questions:

1. Which of these points are design weaknesses, and which would only show up in a test of operating effectiveness?
2. Is the September report enough to conclude that C-058 operated effectively from January to September? What would you test, and with which methods?
3. Which method would give the strongest evidence that critical patches on internet-facing systems were deployed within 14 days?

## Knowledge check

1. An auditor walks through the January privileged access review and finds it was done correctly. What can she conclude?

Answer: That the review is designed adequately and was put in place at least once. She cannot conclude it operated effectively for the whole year; that needs a test of operating effectiveness across the period.

2. The leaver process says accounts are disabled "at the next monthly access review". Is this a design or an operating issue?

Answer: A design deficiency. Even if performed perfectly, a former employee could keep access for up to a month, which does not address the risk of unauthorised access by leavers.

3. Why is inquiry alone not enough to conclude a control operates effectively?

Answer: Inquiry shows only what people say happens. It must be corroborated by inspection, observation or re-performance before it can support a conclusion.

## Key terms

- **Automated control** — A control performed by a system, without human action once configured, such as MFA enforced by an identity provider.
- **Control deficiency** — A shortfall in a control's design or operation that means a risk is not managed as intended.
- **Design deficiency** — A control deficiency in which a needed control is missing, or is designed so that it would not meet its objective even if it operated as described.
- **Inquiry** — A test method in which the auditor asks people how a control works; it must be corroborated by other evidence.
- **Inspection** — A test method in which the auditor examines records, logs, configurations or documents for evidence that a control operated.
- **IT general controls (ITGCs)** — Controls over the IT environment, such as change management and administrator access, that keep automated controls and system data working as intended.
- **Manual control** — A control performed by a person, such as a signed review or an approval.
- **Observation** — A test method in which the auditor watches a control being performed.
- **Operating deficiency** — A control deficiency in which a well-designed control did not operate as designed, was performed late or inconsistently, or was performed by someone without the authority or competence to do it.
- **Re-performance** — A test method in which the auditor independently performs a control again and compares the result with the original.
- **Test of design** — A test of whether a control, as described and put in place, is capable of meeting its objective and addressing the risk if it operates as intended.
- **Test of operating effectiveness** — A test of whether a control operated as designed, consistently and by the right people, throughout a defined test period.
- **Test period** — The span of time over which an auditor wants to conclude whether a control operated, such as the nine months covered by an audit.
- **Walkthrough** — Tracing one occurrence of a process or control from start to finish, through documents, systems and interviews, to confirm how it really works.

## Summary

- Test design first: would the control address the risk if performed as described? Then test operation: was it performed as described, consistently, throughout the period?
- A failed design test is a design deficiency; stop and report it rather than sampling a control that cannot work.
- A walkthrough tests design and implementation at one point in time; operating effectiveness needs a sample across the test period.
- Inquiry is the weakest method; inspection and re-performance are stronger. Automated controls are tested once, plus evidence that their configuration did not change.
- **Practical takeaway:** for any control you own, write down the one walkthrough and the sample an auditor would ask for. If you cannot produce them, fix the evidence before the audit, not during it.

## References

- *Global Internal Audit Standards*, 2024 (effective 9 January 2025), Standards 13.2 and 14.1, The Institute of Internal Auditors: https://www.theiia.org/en/standards/2024-standards/global-internal-audit-standards/
- NIST SP 800-53A Rev. 5, *Assessing Security and Privacy Controls in Information Systems and Organizations*, January 2022, NIST: https://csrc.nist.gov/pubs/sp/800/53/a/r5/final
- NIST Computer Security Resource Center glossary, "assessment method": https://csrc.nist.gov/glossary/term/assessment_method
- ISO 19011:2026 *Guidelines for auditing management systems*, ISO: https://committee.iso.org/standard/88984.html
