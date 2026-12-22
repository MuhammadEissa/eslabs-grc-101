# S08-L04 — Business impact analysis: setting RTO and RPO

## Overview

"Everything is critical" is the most common answer when you ask managers how quickly their service must come back after a disruption. If everything is critical, nothing can be prioritised, and the IT budget for recovery is spent in the wrong places. The business impact analysis (BIA) replaces opinion with evidence about how fast harm grows over time. This lesson shows how to run a simple BIA and turn its results into three numbers: maximum tolerable downtime, recovery time objective and recovery point objective.

## Learning objectives

- **GRC101-S08-O4** Conduct a simple BIA and set RTO and RPO
- **GRC101-S08-O3** Explain business continuity management and ISO 22301 basics

## 1. What a BIA is for

ISO 22301:2019 defines a **business impact analysis (BIA)** as the "process of analysing the impact over time of a disruption on the organization" (3.5). A note adds that "The outcome is a statement and justification of business continuity requirements." Clause 8.2.2 of ISO 22301 requires a BIA as part of the BCMS.

Two words in the definition matter most:

- **"Impact"**: the BIA looks at consequences, not causes. It does not matter whether the payments system stops because of ransomware or a burst pipe; what matters is what the stoppage does to customers, finances, compliance and reputation.
- **"Over time"**: impact grows. One hour without card payments is an irritation; a day is a crisis. The BIA describes that growth so that the organisation can see the point at which it becomes unacceptable.

The BIA is different from a risk assessment. A risk assessment (Session 04) asks how likely events are and how bad they would be. A BIA assumes the disruption has happened and asks how long the organisation can survive it. ISO 22301 puts the two side by side in clause 8.2 because each informs the other.

## 2. The steps of a simple BIA

NIST SP 800-34 Rev. 1, *Contingency Planning Guide for Federal Information Systems*, describes three BIA steps: "Determine mission/business processes and recovery criticality", "Identify resource requirements" and "Identify recovery priorities for system resources". This course adapts them into five practical steps for a process-based BIA:

1. **List the activities.** With each business owner, list the processes or activities in scope (for example "authorise card payments", "dispense medicines", "renew business licences"). Name an owner for each.
2. **Rate the impact over time.** For each activity, describe the impact of losing it after set intervals, such as 1, 4, 8, 24 and 72 hours, using the organisation's impact scale: customers or patients, financial loss, legal and regulatory, reputation. Reuse the impact scale from the risk criteria (Session 04) so that the two methods speak the same language.
3. **Set the maximum tolerable downtime.** Find the point at which the impact becomes unacceptable.
4. **Identify dependencies.** List what each activity needs to run: people, premises, IT systems, data, equipment and **suppliers**. NIST lists resources such as "facilities, personnel, equipment, software, data files, system components, and vital records".
5. **Set recovery objectives and priorities.** Set the recovery time and recovery point objectives for each activity and its key systems, and rank activities for recovery.

The BIA is done with the business owners, not about them. The GRC analyst prepares templates, asks the questions, challenges "everything is critical" and records the reasons. The business owner signs off the results, because the owner carries the impact.

## 3. Maximum tolerable downtime, RTO and RPO

Three time-based objectives come out of a BIA. This course uses the definitions in NIST SP 800-34 Rev. 1, which are freely available.

**Maximum tolerable downtime (MTD)** is the total time a process can be disrupted before the impact becomes unacceptable to the organisation; recovery must be complete within it. NIST's glossary describes it as the amount of time a process "can be disrupted without causing significant harm to the organization's mission". You will also meet other names for the same idea in other standards; always check which term your organisation's BIA template uses.

**Recovery time objective (RTO)** is the maximum time a system, activity or resource can remain unavailable after a disruption before the impact becomes unacceptable; it must be shorter than the maximum tolerable downtime. NIST SP 800-34 Rev. 1 is explicit: "Because the RTO must ensure that the MTD is not exceeded, the RTO must normally be shorter than the MTD." The difference is the time needed after the system is back: checking data, re-processing queued transactions, catching up on a backlog.

**Recovery point objective (RPO)** is the point in time before a disruption to which data must be recovered, which sets how much data loss, measured in time, is acceptable. NIST's glossary: "The point in time to which data must be recovered after an outage." An RPO of 15 minutes means the organisation can afford to lose at most the last 15 minutes of data. NIST adds that, unlike the RTO, the RPO is not part of the MTD: it is about data loss, not downtime.

```text
 last good copy      disruption         system restored     service normal
       |                  |                    |                   |
-------+------------------+--------------------+-------------------+-----> time
       |<------ RPO ----->|<------- RTO ------>|<--- catch-up ---->|
                          |<-------------------- MTD ---------------------->|
```

What each objective drives:

| Objective | Question | Drives |
|---|---|---|
| MTD | How long can the business survive without this activity? | Priority of the activity; the business continuity strategy |
| RTO | How fast must the system be back to stay within the MTD? | DR solution: standby site, cloud failover, spare equipment; supplier recovery commitments |
| RPO | How much data can we afford to lose? | Backup and replication frequency; NIST CSF 2.0 PR.DS-11 "Backups of data are created, protected, maintained, and tested" |

A short RTO and a short RPO cost money: real-time replication and a hot standby site are expensive. The BIA's job is to put those costs where the business impact justifies them, and to show where cheaper options (nightly backups, a recovery in days) are good enough.

## 4. A worked example: Al Noor Health pharmacy dispensing

Al Noor Health, a fictional Abu Dhabi hospital group, runs its BIA for the inpatient pharmacy dispensing activity, owned by the Director of Pharmacy. The group's impact scale has four levels: Minor, Moderate, Major and Severe. The board has agreed that **Severe** impact is unacceptable.

| Time without the dispensing system | Impact | Why |
|---|---|---|
| 1 hour | Minor | Pharmacists use the printed medication lists; few delays |
| 4 hours | Moderate | Printed lists go out of date as doctors change orders; delays grow |
| 8 hours | Major | Night shift has fewer staff; risk of dosing errors rises; some planned surgery delayed |
| 24 hours | Severe | Patient-safety incidents likely; the regulator must be informed |

Step by step:

- **MTD.** Impact first reaches Severe at 24 hours, so the dispensing activity must be back before then. The Director of Pharmacy sets the MTD at 24 hours.
- **Catch-up time.** When the system returns, pharmacists need about 4 hours to enter the paper records made during the outage and to check every active prescription.
- **RTO.** The RTO for the dispensing system must leave room for that catch-up: at most 24 − 4 = 20 hours. Al Noor Health sets 12 hours to keep a margin for problems during recovery.
- **RPO.** Prescriptions entered just before the outage might be lost. Doctors can re-enter them only if they know which ones are missing. The pharmacy can tolerate re-entering at most 30 minutes of orders, so the RPO is 30 minutes. Nightly backups would not meet this; the data must be replicated or backed up at least every 30 minutes.
- **Dependencies.** The system is hosted by a fictional software supplier, Dawa Systems, whose contract promises recovery within 48 hours and backups once a day.

The last line is the key finding. The supplier's commitments (RTO 48 hours, RPO 24 hours) do not meet the hospital's requirement (RTO 12 hours, RPO 30 minutes). This is a third-party risk discovered through a BIA. The options are to renegotiate the contract, add a local standby copy of the data, find another supplier, or have the risk owner accept the gap with a stronger manual workaround. The exercise for this session asks you to make exactly this comparison.

## 5. Common BIA mistakes

- **Rating systems instead of activities.** "The email server is critical" says nothing about which business outcome suffers. Start from the activity and find the systems through dependencies.
- **Setting RTO equal to MTD.** This leaves no time for catch-up and checks; the MTD will be missed.
- **Copying RPO from the backup schedule.** The RPO comes from the business ("how much data can we lose?"); the backup schedule must then be designed to meet it, not the other way round.
- **Forgetting suppliers.** A BIA that stops at internal systems misses the supplier whose RTO is longer than yours.
- **Never revisiting.** A BIA is redone when the business changes: a new product, a new supplier, a merger. Many organisations review it at least annually.

## GCC case

Gulf Meridian Bank's BIA covers its corporate salary payment service. Corporate clients upload salary files, which the bank processes and pays out on a fixed day each month. The Head of Corporate Banking describes the impact of the service stopping on salary day:

- 2 hours: Minor. Clients phone to ask about delays.
- 6 hours: Moderate. Some salaries arrive late in the day; complaints increase.
- 12 hours: Major. Salaries for thousands of employees miss the day; client relationship managers escalate.
- 24 hours: Severe. Regulatory reporting is triggered; the bank's reputation is publicly damaged.

When the system returns, the operations team needs 3 hours to reprocess queued files. Clients keep copies of their files and can re-upload any received in the last 24 hours.

1. Using the bank's rule that Severe is unacceptable, set the MTD.
2. What is the longest RTO that still meets the MTD? Would you set the RTO at that value? Explain.
3. Suggest an RPO and justify it from the information given. What would change if clients deleted their files after uploading them?

## Knowledge check

1. An analyst sets the RTO of a process equal to its MTD. What is the problem?

Answer: The RTO must be shorter than the MTD because work remains after the system is restored, such as data checks and reprocessing. With RTO equal to MTD, that work pushes the total outage beyond the tolerable limit.

2. A system is backed up every night at 02:00. It fails at 17:00. Roughly how much data could be lost, and what does that tell you about its achievable RPO?

Answer: About 15 hours of data, from 02:00 to 17:00. The backup approach supports an RPO of up to about 24 hours, so any process needing a shorter RPO needs more frequent backups or replication.

3. Why does a BIA look at impact over time rather than at likelihood?

Answer: A BIA assumes the disruption has happened and asks how long the organisation can bear it, whatever the cause. Likelihood belongs to the risk assessment, which ISO 22301 places beside the BIA in clause 8.2.

## Key terms

- **Business impact analysis (BIA)** — The process of analysing the impact over time of a disruption on the organisation; its outcome is a statement and justification of business continuity requirements.
- **Maximum tolerable downtime (MTD)** — The total time a process can be disrupted before the impact becomes unacceptable to the organisation; recovery must be complete within it.
- **Recovery point objective (RPO)** — The point in time before a disruption to which data must be recovered, which sets how much data loss, measured in time, is acceptable.
- **Recovery time objective (RTO)** — The maximum time a system, activity or resource can remain unavailable after a disruption before the impact becomes unacceptable; it must be shorter than the maximum tolerable downtime.

## Summary

- A BIA analyses how the impact of a disruption grows over time; its outcome is a justified statement of business continuity requirements (ISO 22301:2019, 3.5).
- A simple BIA lists activities, rates impact at set intervals, sets the MTD, identifies dependencies (including suppliers) and sets recovery objectives and priorities.
- The MTD is the business limit; the RTO is shorter, leaving time for catch-up; the RPO sets how much data loss, in time, is acceptable and drives backup frequency.
- Compare every critical supplier's recovery commitments with your BIA results; gaps are third-party risks.
- **Practical takeaway:** never accept an RTO or RPO without asking "What is the MTD, how long is the catch-up, and can our suppliers actually meet it?"

## References

- ISO 22301:2019 *Security and resilience — Business continuity management systems — Requirements*, ISO: https://www.iso.org/standard/75106.html
- ISO/TS 22317:2021 *Security and resilience — Business continuity management systems — Guidelines for business impact analysis*, ISO: https://www.iso.org/standard/79000.html
- NIST SP 800-34 Rev. 1 *Contingency Planning Guide for Federal Information Systems*, May 2010 (updated November 2010), National Institute of Standards and Technology: https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final
- NIST Computer Security Resource Center Glossary, "recovery time objective", "recovery point objective" and "maximum tolerable downtime": https://csrc.nist.gov/glossary
- NIST CSWP 29 *The NIST Cybersecurity Framework (CSF) 2.0*, February 2024, National Institute of Standards and Technology: https://doi.org/10.6028/NIST.CSWP.29
