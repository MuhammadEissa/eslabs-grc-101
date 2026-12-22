# S09-L04 — Choosing evidence and sample sizes

## Overview

An audit conclusion is only as good as the evidence behind it. Auditors cannot look at everything, so they choose which evidence to collect, where to get it and how many items to test. Those choices decide whether a conclusion would survive a challenge from management, the audit committee or a regulator. This lesson shows how to judge evidence quality, define a complete population, select a sample and decide how many items to test, using a course convention for sample sizes.

## Learning objectives

- **GRC101-S09-O4** Select evidence and sample sizes for a control test

## 1. What good evidence looks like

ISO 19011:2026 defines **audit evidence** as "records, statements of fact or other information, which are relevant to the audit criteria and verifiable". Session 01 defined **evidence** as information that shows a control operated or a requirement was met, such as a log, a signed approval, a report or a system record. GIAS 2024 Standard 14.1 gives three tests that every piece of evidence must pass:

- **Relevant**: it relates to the audit objectives and criteria, for the right control, system and period. A March review report is not evidence for the June review.
- **Reliable**: it is factual and current. GIAS says reliability is strengthened when information is obtained directly by an internal auditor or from an independent source, is corroborated, or comes from a system with effective controls.
- **Sufficient**: there is enough of it for a "prudent, informed, and competent person" to repeat the work and reach the same conclusion (GIAS Standard 14.1).

GIAS also requires **professional scepticism**: questioning and critically assessing the reliability of information. Scepticism is not distrust of people; it is refusing to accept a statement as evidence until it has been checked.

## 2. Ranking evidence by reliability

Not all evidence is equal. This ranking is common audit practice, not a table from one standard; use it to choose the strongest evidence you can reasonably obtain.

| Reliability | Source of evidence | Gulf Meridian Bank example |
|---|---|---|
| Strongest | Obtained directly by the auditor: re-performance, observation, data the auditor extracts from the system | The auditor exports the MFA policy from the identity provider during a screen-share |
| Strong | From an independent third party | The cloud provider's independent assurance report; a bank confirmation |
| Good | System-generated records from a system with effective IT general controls | Backup job logs; SIEM alert timestamps; ticket history |
| Moderate | Documents prepared by the auditee, corroborated by other evidence | A signed review report, checked against the account list it reviewed |
| Weak | Summaries prepared by the auditee, not corroborated | A monthly KPI slide saying "98% within target" |
| Weakest | Oral statements | "We always do the review; it's just not written down" |

Two practical rules follow. First, **prefer source data to summaries**: ask for the underlying alert list, not the dashboard. Second, **corroborate**: an interview plus a matching log is far stronger than either alone. If relevant evidence simply cannot be obtained, GIAS requires the auditor to decide whether that absence is itself a finding.

## 3. The population and its completeness

A **population** is the complete set of items from which a sample is drawn, such as every occurrence of a control during the test period. Each item is a **sampling unit**: one review, one alert, one day's backup, one leaver.

Three checks protect the population:

- **Right source.** Take the population from the system of record, ideally extracted by or in front of the auditor, not from a list kept by the person who performs the control. A team's own spreadsheet of "alerts we handled" will not contain the alerts they missed.
- **Complete.** Reconcile the count with another source: number of days in the period, total alerts in the SIEM, leavers in the HR system. If the counts differ, find out why before sampling.
- **Right direction.** Sample from the population where a failure would appear. To test that every leaver lost access, sample from the **HR leaver list** and trace each person to the system. If you sample from the list of disabled accounts, you will only ever see leavers whose access *was* removed.

GIAS adds a documentation rule: when sampling is used, the work programme should include "the sampling methodology, population, sample size, and whether the results can be projected to the population" (Standard 13.6, considerations).

## 4. Selecting the sample

**Sampling** is testing some items from a population to reach a conclusion about the whole population. A **sample** is the set of items selected. The way you select matters as much as the size:

| Method | How it works | When to use |
|---|---|---|
| Random | Every item has an equal chance; use a random number generator | Default for most control tests; easy to defend |
| Systematic | Pick a random start, then every nth item | Long lists in date order; spreads the sample across the period |
| Judgemental (targeted) | The auditor picks items on purpose, such as weekends, month-ends or high-value items | To probe a known risk; results cannot be projected to the whole population |
| Whole population | Test every item, often with data analytics | Small populations, or data that can be tested by a script, such as all sign-ins or all alerts |

GIAS encourages auditors to "consider whether to test a complete data population or a representative sample", and notes that data analysis software makes whole-population testing practical. If a script can check every one of 1,146 alerts against a 15-minute target, that is stronger evidence than any sample.

**Statistical and non-statistical sampling.** Statistical sampling uses probability theory to set the sample size and measure how confident you can be when projecting the result to the population. Non-statistical sampling relies on the auditor's judgement and a methodology's convention. Most control testing at foundation level is non-statistical, which is why the selection must still be unbiased and spread across the period.

## 5. How many items? An illustrative course convention

There is no single official sample-size table for control testing. Audit firms, internal audit functions and regulators each set their own in their methodology. **The table below is this course's illustrative convention**, similar in shape to many organisations' tables, for use in the lab. It is not taken from any standard; in real work, use your organisation's methodology.

| How often the control operates | Occurrences in a year | Course sample size |
|---|---|---|
| Annually | 1 | 1 |
| Quarterly | 4 | 2 |
| Monthly | 12 | 2 |
| Weekly | 52 | 5 |
| Daily | about 250–365 | 20 |
| Many times a day (per event or transaction) | hundreds or more | 25 |
| Automated (system-enforced) | continuous | 1 occurrence, plus evidence the configuration did not change in the period |

Course rules for using the table:

1. **Small populations: test them all.** If the population is not much bigger than the sample (for example three quarterly reviews), test every item.
2. **Higher risk: test more.** For a key control on a high risk, or a control with a previous audit finding, test more items or the whole population.
3. **Spread the sample** across the whole test period.
4. **Exceptions.** An **exception** (in control testing) is an item in the sample where the control did not operate as designed (also called a deviation). Find out why for every exception. Under this course's convention, one exception that is clearly isolated and explained may be followed by testing a further sample of the same size; any further exception, or two or more in the first sample, means the control did not operate effectively.
5. **Units performed separately count separately.** If four system owners each perform the quarterly review, the population is all reviews by all owners in the period.

**Matching evidence to the test.** For each control, write down the population, its source, the sample size, the selection method, the test method (Lesson S09-L03) and the evidence you expect to see. Example for C-070, *the SOC triages every high-severity SIEM alert within 15 minutes*: population = all high-severity alerts from 1 January to 30 September, extracted from the SIEM by the auditor; per-event control, so 25 alerts, selected at random; test = inspect the SIEM alert time and the first triage action time in the ticket; expected evidence = timestamps showing triage within 15 minutes.

## GCC case

Al Noor Health's control library includes: *EMR accounts of leavers are disabled within one working day of the leaving date, triggered by the HR system feed.* The audit covers 1 January to 30 September. The IT service desk sends the auditor a spreadsheet titled "EMR accounts disabled 2026" with 85 rows, each with a name and a disable date. The HR system shows 112 leavers in the same period. The IT manager says: "Pick any ten rows; you'll see we disable them the same day."

Questions:

1. What is wrong with using the service desk spreadsheet as the population? Which population should the auditor use, and why does the direction of testing matter here?
2. Using the course convention, how many items would you test, how would you select them, and would you change the number given that this control protects patient records?
3. For each sampled leaver, what evidence would you inspect, and from which system, to decide whether the control operated?

## Knowledge check

1. Rank these from most to least reliable: the SOC manager's KPI slide; SIEM alert timestamps extracted by the auditor; an analyst's statement that alerts are "always triaged quickly".

Answer: SIEM timestamps extracted by the auditor (obtained directly from the system), then the KPI slide (an auditee summary), then the analyst's statement (oral evidence, weakest).

2. A control runs daily. Using the course convention, how many items would you test, and how would you spread them?

Answer: 20 items, selected at random or systematically across the whole test period, not all from the same month.

3. In a sample of 20 daily backups you find one failed job that was not rerun. What should you do under the course convention?

Answer: Investigate the cause. If it is clearly isolated and explained, you may test a further 20; if any further exception appears, conclude the control did not operate effectively. Either way, the exception is documented.

## Key terms

- **Audit evidence** — Records, statements of fact or other information that are relevant to the audit criteria and can be verified.
- **Evidence** — Information that shows a control operated or a requirement was met, such as a log, a signed approval, a report or a system record.
- **Exception (control testing)** — An item in a sample where the control did not operate as designed; also called a deviation.
- **Population** — The complete set of items from which a sample is drawn, such as every occurrence of a control during the test period.
- **Professional scepticism** — Questioning and critically assessing the reliability of information before accepting it as evidence.
- **Sample** — The set of items selected from a population for testing.
- **Sampling** — Testing some items from a population to reach a conclusion about the whole population.
- **Sampling unit** — One item in a population, such as one review, one alert, one day's backup or one leaver.

## Summary

- Evidence must be relevant, reliable and sufficient; prefer evidence you obtain directly or from the system of record over summaries and statements.
- Define the population from the right source, check it is complete, and sample in the direction where failures would appear.
- Select without bias (random or systematic), use judgemental selection only to probe a known risk, and test whole populations with data analytics when you can.
- Sample sizes come from your methodology; this course uses an illustrative frequency-based convention. Test small populations in full and test more when the risk is higher.
- **Practical takeaway:** before you test, write one line per control: population and source, size, sample size, selection method, test method and expected evidence. If you cannot write it, you are not ready to test.

## References

- *Global Internal Audit Standards*, 2024 (effective 9 January 2025), Standards 13.6 and 14.1, The Institute of Internal Auditors: https://www.theiia.org/en/standards/2024-standards/global-internal-audit-standards/
- ISO 19011:2026 *Guidelines for auditing management systems*, ISO: https://committee.iso.org/standard/88984.html
- NIST SP 800-53A Rev. 5, *Assessing Security and Privacy Controls in Information Systems and Organizations*, January 2022, NIST: https://csrc.nist.gov/pubs/sp/800/53/a/r5/final
