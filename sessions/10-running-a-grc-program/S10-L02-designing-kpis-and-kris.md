# S10-L02 — Designing KPIs and KRIs

## Overview

A board cannot oversee what it cannot see, and a GRC team cannot improve what it does not measure. But most security dashboards are full of numbers that nobody acts on. This lesson shows you how to design indicators that are linked to an objective or a risk, defined precisely enough to be trusted, and given thresholds that tell someone when to act.

## Learning objectives

- **GRC101-S10-O1** Design KPIs and KRIs for a GRC programme

## 1. Three kinds of indicator

Session 02 introduced two kinds of measure:

- a **key performance indicator (KPI)** is a measure of how well an activity or programme is achieving its objective;
- a **key risk indicator (KRI)** is a measure that gives early warning that a risk is rising towards or beyond appetite.

Many organisations add a third:

- a **key control indicator (KCI)** is a measure of whether a specific key control is operating as designed, such as the share of quarterly access reviews completed on time.

The same number can play different roles depending on what it is linked to. "Percentage of laptops with full-disk encryption" is a KPI if it tracks a rollout project's progress, a KCI if it checks that an existing encryption control is working, and only becomes useful as a KRI if a threshold links it to the risk of patient data being lost from stolen devices. So the question is never "Is this a KPI or a KRI?" in the abstract. It is "What is this number linked to, and who acts when it moves?"

| Indicator | Linked to | Question it answers | Example (Gulf Meridian Bank) |
|---|---|---|---|
| KPI | An objective of the programme or an activity | Are we delivering what we planned? | Percentage of the year's planned control tests completed |
| KCI | A key control | Is this control working? | Percentage of privileged accounts reviewed in the last 90 days |
| KRI | A risk in the register, and the appetite | Is this risk getting closer to, or beyond, what we accept? | Number of critical vulnerabilities on internet-facing systems open longer than 14 days |

## 2. Leading and lagging

Session 05 introduced both terms. A **lagging indicator** is a measure that records what has already happened, such as the number of incidents last quarter. A **leading indicator** is a measure that changes before a loss happens, so it can warn in time to act, such as the number of unpatched critical vulnerabilities.

Both are needed. Lagging indicators show whether the risk is actually happening. Leading indicators give the warning that makes KRIs useful. A KRI set made only of incident counts tells the board about problems after they have arrived.

| Risk | Lagging indicator | Leading indicator |
|---|---|---|
| Ransomware stops clinical systems | Hours of clinical system outage caused by malware | Critical vulnerabilities open longer than 14 days; backups not restore-tested this quarter |
| Patient data disclosed by staff | Confirmed privacy incidents | Leavers whose access was not removed within one working day |
| Supplier failure disrupts a service | Hours of service lost because of supplier incidents | Critical suppliers without a current assessment |

## 3. Anatomy of a good indicator

An indicator that is not defined precisely gets measured differently every quarter, and then the trend means nothing. A **metric definition card** is a one-page record that defines an indicator: its purpose, link to an objective or risk, formula, data source, frequency, owner, thresholds and the action expected when a threshold is crossed. It is the course's template. Every capstone indicator needs one.

| Field | What to write | Example: KRI-02 at Gulf Meridian Bank |
|---|---|---|
| ID and name | Short, unique, plain words | KRI-02 Privileged accounts not reviewed |
| Type | KPI, KCI or KRI; leading or lagging | KRI, leading |
| Linked to | Objective, risk ID or control ID | Risk R-03 (misuse of privileged access to the card platform); control C-12 |
| Purpose | Which decision it supports | Shows when access review is slipping, before misuse happens |
| Formula | Numerator, denominator, scope, period | Privileged accounts on in-scope systems with no completed review in the last 90 days, at month end |
| Unit and direction | Count, %, hours; is higher better or worse? | Count; lower is better |
| Data source | System or record, not "IT" | Identity governance export and review sign-off records |
| Frequency | How often it is measured and reported | Measured monthly; reported quarterly |
| Owner | Role accountable for the measure | Head of Card Operations (control owner); collected by the GRC analyst |
| Thresholds | Green / amber / red boundaries, tied to appetite or tolerance | Green 0; Amber 1–5; Red more than 5 |
| Action on breach | Who does what when amber or red | Amber: owner explains at the monthly risk meeting. Red: escalate to the CRO; reported to the board risk committee |

Five tests for a good indicator, which the course calls **LIMIT**:

1. **Linked**: tied to a named objective, risk or control, not just "security".
2. **Interpretable**: someone who did not build it can read it and know whether it is good or bad.
3. **Measurable reliably**: from a defined data source, the same way every period, ideally automatically.
4. **Influenceable**: the owner can change it through their own decisions.
5. **Triggers action**: thresholds say when to act and who acts.

A **vanity metric** is a number that looks impressive but does not support a decision, such as "2.3 million attacks blocked this month". The firewall blocked them; the number would be just as high if the organisation were about to be breached through an unpatched server. Ask of any indicator: "If this number doubled, what would we do differently?" If the answer is "nothing", it is a vanity metric.

## 4. Thresholds: where indicators meet appetite

Thresholds turn a number into a signal. A **RAG status** is a red, amber or green rating that shows whether an indicator or item is within its target or tolerance (green), approaching a limit (amber) or beyond it (red). Session 04 taught that **risk appetite** is the types and amount of risk an organisation is willing to accept in pursuit of its objectives, set by the board, and that **risk tolerance** is the acceptable variation around a specific objective or risk measure, usually set as a measurable limit within the risk appetite. KRI thresholds are where those words become operational:

```text
GREEN                      AMBER                          RED
within appetite     |  approaching tolerance limit  |  beyond tolerance: escalate
                    ^                               ^
            early-warning trigger            tolerance limit (from the
            (set by management)              risk appetite statement)
```

Practical rules:

- **The red line comes from the appetite statement**, not from the GRC analyst's preference. If the board's tolerance for internet-facing critical vulnerabilities is "fixed within 14 days", the red boundary is set on that basis.
- **The amber line is an early warning**, set so that the owner has time to act before red.
- **Every boundary has an owner and an action**: an indicator that is red for three quarters with no action is a governance failure, not a measurement problem.
- **Thresholds change only with approval**: moving a red line to make a dashboard look green is a decision about appetite, so it goes back to whoever set the appetite.

KPIs work the same way, but against a **target** (what the programme plans to achieve, for example "95% of planned control tests completed") rather than a tolerance.

## 5. Choosing a small set, and where the standards fit

Good programmes report few indicators. A board can follow perhaps eight to twelve. Managers may follow more. A practical approach:

1. Start from the top risks in the register and the objectives in the GRC plan, not from the data you happen to have.
2. For each top risk, pick one or two KRIs, at least one of them leading.
3. For each programme objective, pick one KPI.
4. Add KCIs only for the key controls that the top risks rely on most, typically those with a large gap between inherent and residual risk.
5. Write a metric definition card for each, and agree thresholds with the owners and, for KRIs, with the risk function.
6. Review the set once a year. Retire indicators that never move or never trigger action.

Several published sources support this work:

- **ISO/IEC 27001:2022** requires the organisation to decide what needs to be monitored and measured to evaluate information security performance and the effectiveness of the ISMS. This sits in clause 9.1, *Monitoring, measurement, analysis and evaluation*.
- **ISO/IEC 27004** gives guidance on that measurement. The current published edition is from 2016, and a new edition is in development.
- **NIST SP 800-55 Vol. 1** (December 2024), *Measurement Guide for Information Security: Identifying and Selecting Measures*, replaced the 2008 guide and helps organisations develop measures of how adequate their policies, procedures and controls are.
- **NIST CSF 2.0**: under the Govern function, the Oversight category (GV.OV) expects results and performance to be used to adjust the risk management strategy. GV.OV-03 reads "Organizational cybersecurity risk management performance is evaluated and reviewed for adjustments needed".

None of these gives you a ready list of indicators. They give you the discipline; the indicators must come from your own risks and objectives.

## GCC case

Al Noor Health, the course's fictional Abu Dhabi hospital group, sends this "security KPI dashboard" to its executive committee each quarter:

| Indicator | Q2 | Q3 |
|---|---|---|
| Emails scanned | 4.1 million | 4.4 million |
| Attacks blocked by the firewall | 2.3 million | 2.9 million |
| Security awareness e-learning completion | 61% | 88% |
| Number of security policies | 22 | 24 |
| Patching | Good | Good |

The executive committee has never asked a question about it. The group's risk register lists, among its top risks, ransomware stopping clinical systems and unauthorised access to patient records by staff.

1. Apply the LIMIT tests. Which indicators fail, and why? Is any worth keeping?
2. Design two KRIs, one for each of the two top risks, at least one of them leading. For each, give the formula, the owner role and green / amber / red thresholds.
3. "Patching: Good" is not a measure. Rewrite it as a KCI with a formula.

## Knowledge check

1. The share of planned control tests completed this year is 70% against a target of 95%. Is this a KPI, a KCI or a KRI?

Answer: A KPI. It measures how well the GRC programme is achieving its own plan, against a target. It does not measure a specific control's operation or the level of a specific risk.

2. Why should a set of KRIs include leading indicators?

Answer: Lagging indicators, such as incident counts, report a risk after it has happened. Leading indicators move before the outcome, so they give the risk owner time to act while the risk is still within tolerance.

3. A manager asks to move a KRI's red threshold from "more than 5" to "more than 15" because the indicator has been red for two quarters. What should happen?

Answer: The threshold is linked to the risk tolerance, so changing it is a decision about appetite. It should go to whoever set the tolerance, normally through the risk function to the risk committee, with the reason. Meanwhile the red status stays and the action on breach applies.

## Key terms

- **Key control indicator (KCI)** — A measure of whether a specific key control is operating as designed, such as the share of quarterly access reviews completed on time.
- **Key performance indicator (KPI)** — A measure of how well an activity or programme is achieving its objective.
- **Key risk indicator (KRI)** — A measure that gives early warning that a risk is rising towards or beyond appetite.
- **Lagging indicator** — A measure that records what has already happened, such as the number of incidents last quarter.
- **Leading indicator** — A measure that changes before a loss happens, so it can warn in time to act.
- **Metric definition card** — A one-page record that defines an indicator: its purpose, link to an objective or risk, formula, data source, frequency, owner, thresholds and the action expected when a threshold is crossed.
- **RAG status** — A red, amber or green rating that shows whether an indicator or item is within its target or tolerance (green), approaching a limit (amber) or beyond it (red).
- **Risk appetite** — The types and amount of risk an organisation is willing to accept in pursuit of its objectives; the board sets it.
- **Risk tolerance** — The acceptable variation around a specific objective or risk measure, usually set as a measurable limit within the risk appetite; some standards use the term for the readiness to bear risk after treatment.
- **Vanity metric** — A number that looks impressive but does not support a decision, such as a count of attacks blocked.

## Summary

- KPIs measure progress against objectives, KCIs measure whether key controls operate, and KRIs warn that a risk is moving towards or beyond appetite. The same number can play different roles depending on its link.
- Use both leading and lagging indicators; leading ones are what make KRIs an early warning.
- Define every indicator on a metric definition card and apply the LIMIT tests: linked, interpretable, measurable reliably, influenceable, triggers action.
- KRI red thresholds come from the board's tolerances, and changing them is an appetite decision.
- **Practical takeaway:** for each top risk you know, ask "Which number would warn us a month before this happens, and who would act?" That is your first KRI.

## References

- ISO/IEC 27001:2022 *Information security, cybersecurity and privacy protection — Information security management systems — Requirements*, ISO/IEC: https://www.iso.org/standard/27001
- ISO/IEC 27004:2016 *Information security management — Monitoring, measurement, analysis and evaluation*, ISO/IEC: https://www.iso.org/standard/64120.html
- NIST SP 800-55 Vol. 1 *Measurement Guide for Information Security: Volume 1 — Identifying and Selecting Measures*, December 2024, National Institute of Standards and Technology: https://csrc.nist.gov/pubs/sp/800/55/v1/final
- NIST CSWP 29 *The NIST Cybersecurity Framework (CSF) 2.0*, 26 February 2024, National Institute of Standards and Technology: https://doi.org/10.6028/NIST.CSWP.29
- NIST IR 8286r1 *Integrating Cybersecurity and Enterprise Risk Management (ERM)*, December 2025, National Institute of Standards and Technology: https://doi.org/10.6028/NIST.IR.8286r1
