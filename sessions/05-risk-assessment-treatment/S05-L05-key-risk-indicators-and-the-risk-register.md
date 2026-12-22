# S05-L05 — Key risk indicators and the risk register

## Overview

A risk register that is updated once a year tells the board what the risks looked like last year. Key risk indicators are how a GRC team sees a risk moving before it turns into a loss, and the risk register is where statements, ratings, treatments and indicators come together so that someone can act on them. This lesson shows you how to design useful KRIs for your top risks and how to build a register entry that is complete, consistent and ready for the lab.

## Learning objectives

- **GRC101-S05-O5** Define key risk indicators for top risks
- **GRC101-S05-O6** Build a risk register for a fictional GCC bank

## 1. What a KRI is, and what it is not

Session 02 introduced the **key risk indicator (KRI)**: a measure that gives early warning that a risk is rising towards or beyond appetite. It also introduced the **key performance indicator (KPI)**: a measure of how well an activity or programme is achieving its objective. Session 04 showed that tolerances turn appetite into measurable limits; KRIs are how you watch those limits.

| | KPI | KRI |
|---|---|---|
| Question | Are we doing what we planned, well? | Is a risk getting bigger? |
| Example | Percentage of staff who completed security training | Number of staff who clicked a simulated phishing link this month |
| Good news looks like | The number rising towards a target | The number staying in the green band |

The same data can serve both. NIST IR 8286r1 notes that measuring the performance of controls through KPIs, "especially metrics that represent key risk indicators (KRIs)", is how organisations oversee their risk tolerance. The difference is the question you ask of the number.

NIST also says that "KRIs should be defined regarding the given risk exposures that have been identified", in other words, each KRI belongs to a specific risk in the register. A dashboard of interesting numbers that are not linked to any risk is not a set of KRIs.

## 2. Leading and lagging indicators

A **leading indicator** is a measure that changes before a loss happens, so it can warn in time to act. A **lagging indicator** is a measure that records what has already happened, such as the number of incidents last quarter.

NIST IR 8286r1 contrasts audit-based checks, which look backward, with KRIs that "provide a leading metric (e.g., detection of increasing external reconnaissance scanning activity)", and notes that leading indicators "are actionable because they provide leading metrics to proactively address risks in contrast to audit-based findings".

| Risk at Gulf Meridian Bank | Lagging indicator | Leading indicator |
|---|---|---|
| Ransomware on core systems | Number of ransomware incidents this year | Share of critical vulnerabilities on internet-facing systems unpatched after 14 days |
| Account takeover in mobile banking | Fraud losses from account takeover this quarter | Account takeover cases per 10,000 active users, by week |
| Privileged access misuse | Incidents involving administrator accounts | Leavers' accounts still active more than one working day after departure |

Lagging indicators still have a place: they show whether the leading ones are working. But a set of KRIs made only of lagging indicators tells the board about losses after they have happened.

Notice the first leading indicator. In Session 04's exercise, Gulf Meridian Bank's metrics pack said that if more than 5% of critical vulnerabilities on internet-facing systems remain unpatched after 14 days, the CISO escalates to the risk committee. That is a KRI with a threshold taken straight from a tolerance.

## 3. Designing a KRI in six steps

Take the contact-centre risk rated in Lesson S05-L02: agents can open any customer's record without recording a reason, and one could copy data and sell it. Residual rating: High.

1. **Start from the risk statement.** Look at the cause and the controls. Here the causes are unrestricted access and unreviewed logs.
2. **Choose a measure that moves before the loss.** For example, the number of agents whose daily record views are far above their normal pattern; or the share of access-log alerts reviewed within two working days.
3. **Check the data exists and can be trusted.** If no system produces the number reliably, the KRI will be estimated by hand, late and wrong. Prefer data that is already collected.
4. **Set thresholds from the tolerance.** A **KRI threshold** is a value of a key risk indicator, usually set from a risk tolerance, at which an agreed action such as review or escalation is triggered. Most organisations use three bands: green (within tolerance), amber (approaching the limit) and red (limit breached).
5. **Name an owner, a frequency and a source.** Someone must collect it, on a schedule, from a named system.
6. **Agree the action for each band.** Amber means the risk owner reviews; red means escalation, as the criteria require. A KRI with no action is decoration.

| Field | Contact-centre example |
|---|---|
| Linked risk | R-CC-03: contact-centre agent copies and sells customer data |
| KRI | Share of access-log alerts (unusual record viewing) reviewed within two working days |
| Type | Leading (shows whether the detective control is working) |
| Thresholds | Green 95% or more; amber 80–94%; red below 80% |
| Source and frequency | Security monitoring platform, weekly |
| Owner | Head of Contact Centre (risk owner); collected by the information security team |
| Action | Amber: risk owner reviews staffing of the alert review; red: escalation to the Chief Risk Officer and report to the risk committee |

*Thresholds are illustrative course values for the fictional bank.*

### Common KRI mistakes

| Mistake | Example | Fix |
|---|---|---|
| Not linked to a risk | "Number of firewall rules" | Ask which risk it warns about; if none, drop it |
| Lagging only | "Number of data breaches" | Add an indicator that moves before the loss |
| No threshold | A trend chart with no limits | Set green, amber and red from the tolerance |
| No action | Red for six months, nothing happens | Write down who does what at amber and at red |
| Too many | 80 KRIs reported to the board | Keep a few per top risk; report only the top risks' KRIs upwards |
| Easy to game | "Percentage of patches applied" when easy patches are applied first | Measure what matters: critical vulnerabilities on exposed systems, by age |
| Unreliable data | Numbers typed in from memory each month | Use system-generated data; check it periodically |

## 4. The risk register, field by field

Session 01 defined a **risk register** as a structured record of identified risks, each with a description, owner, rating, existing controls, treatment decision and status. NIST IR 8286r1 gives a notional template whose fields include an ID, priority, risk description, risk category, likelihood, impact, exposure rating, risk response type, response cost, response description, risk owner and status. NIST calls the combination of likelihood and impact "exposure" and notes that other frameworks call it "level of risk (e.g., ISO 31000, SP 800-30r1)".

The course template for the lab (`S05-risk-register-template.csv`) uses these fields:

| Group | Fields | Comes from |
|---|---|---|
| Identity | Risk ID; risk statement; category; objective affected | Session 04: well-formed risk statement |
| Ownership | Risk owner | Session 04: accountability and authority |
| Controls | Existing controls; evidence that they operate | Lesson S05-L02, step 3 |
| Inherent rating | Likelihood, impact, score, level | Lesson S05-L02 |
| Residual rating | Likelihood, impact, score, level; rating rationale | Lesson S05-L02 |
| Evaluation | Within appetite? | Risk criteria |
| Treatment | Option; justification; actions; action owner; due date | Lesson S05-L04 |
| Target | Target likelihood, impact and level | Lesson S05-L04 |
| Monitoring | KRI; thresholds; source and frequency | This lesson |
| Decision and status | Accepted by and until; status; last review date | Lesson S05-L04 and Session 04 |

A complete entry for the contact-centre risk might read like this (selected fields):

| Field | Entry |
|---|---|
| Risk ID | R-CC-03 |
| Risk statement | Because contact-centre agents can open any customer's full record without recording a reason, an agent could copy customer data and sell it to fraudsters, leading to fraud losses for customers, regulatory action and loss of trust |
| Risk owner | Head of Contact Centre |
| Existing controls (evidence) | DLP blocking ID numbers in email and uploads (tested last quarter); record views logged (not reviewed); pre-employment vetting |
| Inherent / residual | 4 × 4 = 16 High / 3 × 4 = 12 High |
| Within appetite? | No: High customer data risk is outside appetite |
| Treatment | Modify: review access-log alerts every working day; require a reason code to open a record not linked to an active call; restrict bulk screen views |
| Target | 2 × 4 = 8 Medium |
| KRI | Share of access-log alerts reviewed within two working days (green 95% or more, amber 80–94%, red below 80%) |
| Status | Treatment in progress; next review in one quarter |

## 5. Keeping the register alive

- **Review by level.** Gulf Meridian Bank's course criteria set review frequencies: Critical monthly, High quarterly, Medium every six months, Low every year. Most organisations use something similar.
- **Review on triggers, not only on dates.** A new threat, a serious incident, a failed control test or a red KRI should reopen the assessment. ISO/IEC 27005:2022 describes a longer strategic cycle and a shorter operational cycle for exactly this reason.
- **Monitor what you accepted.** ISO/IEC 27005:2022 notes that "Accepted risks are subject to monitoring and review". When an acceptance reaches its expiry date, the owner must renew it, with authority, or treat the risk.
- **Report the top of the register, not the whole of it.** The risk committee wants the top risks against appetite, the trend in their KRIs, the treatment plans that are late and the acceptances about to expire. A heat map of 200 risks answers none of these questions.
- **Close risks properly.** A risk is closed when the activity has been avoided or the cause removed, with a note of why. Do not close a risk just because its treatment plan is complete: re-rate it and keep monitoring.

## GCC case

Al Noor Health's pharmacy dispensing risk (single database server, untested backups, possible delay to inpatient medication) has been rated High. The IT department proposes three KRIs for the quarterly report:

1. "Number of servers in the data centre."
2. "Backup jobs completed successfully: 100% last quarter."
3. "Number of patient complaints about medication delays."

The Director of Pharmacy, who owns the risk, says none of them would have warned her before the last outage.

1. For each proposed KRI, say whether it is linked to the risk, whether it is leading or lagging, and what is wrong with it.
2. Propose two better KRIs, with green, amber and red thresholds, a source and a frequency.
3. Who should own each KRI, and what should happen when one turns red?

## Knowledge check

1. What is the difference between a KPI and a KRI?

Answer: A KPI measures how well an activity or programme is achieving its objective; a KRI gives early warning that a risk is rising towards or beyond appetite. The same data can serve both; the question asked of it differs.

2. Why is "number of data breaches this year" a weak KRI for a data protection risk?

Answer: It is a lagging indicator: it only moves after the loss has happened. A KRI should give early warning, for example unreviewed access alerts or unencrypted devices holding customer data.

3. A KRI has been red for three months and nothing has happened. What is missing?

Answer: An agreed action for each threshold, with an owner. A red KRI should trigger review or escalation as the risk criteria require; otherwise it is decoration.

## Key terms

- **Key performance indicator (KPI)** — A measure of how well an activity or programme is achieving its objective.
- **Key risk indicator (KRI)** — A measure that gives early warning that a risk is rising towards or beyond appetite.
- **KRI threshold** — A value of a key risk indicator, usually set from a risk tolerance, at which an agreed action such as review or escalation is triggered.
- **Lagging indicator** — A measure that records what has already happened, such as the number of incidents last quarter.
- **Leading indicator** — A measure that changes before a loss happens, so it can warn in time to act.
- **Risk register** — A structured record of identified risks, each with a description, owner, rating, existing controls, treatment decision and status.
- **Risk tolerance** — The acceptable variation around a specific objective or risk measure, usually set as a measurable limit within the risk appetite; some standards use the term for the readiness to bear risk after treatment.

## Summary

- A KRI gives early warning that a specific risk is rising towards or beyond appetite; a KPI measures performance. Every KRI belongs to a risk in the register.
- Prefer leading indicators, which move before the loss; use lagging indicators to check that the leading ones work.
- Design KRIs in six steps: start from the risk, choose a measure that moves early, check the data, set thresholds from the tolerance, name an owner and source, and agree the action for each band.
- A complete register entry links the statement, owner, controls and evidence, inherent and residual ratings with a rationale, evaluation, treatment, target, KRI and decision.
- **Practical takeaway:** for each of your top risks, ask "What number would tell us next month that this risk is getting worse?" If nobody can answer, you have found your first KRI to build.

## References

- NIST IR 8286r1 *Integrating Cybersecurity and Enterprise Risk Management (ERM)*, December 2025 (Sec. 2.2 and 3.6.2), National Institute of Standards and Technology: https://doi.org/10.6028/NIST.IR.8286r1
- ISO/IEC 27005:2022 *Information security, cybersecurity and privacy protection — Guidance on managing information security risks*, ISO/IEC: https://www.iso.org/standard/80585.html
- ISO 31000:2018 *Risk management — Guidelines*, International Organization for Standardization (ISO): https://www.iso.org/standard/65694.html
