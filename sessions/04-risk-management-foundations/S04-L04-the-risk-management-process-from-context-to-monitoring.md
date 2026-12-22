# S04-L04 — The risk management process, from context to monitoring

## Overview

Lesson S04-L02 showed the shape of the ISO 31000 process. This lesson walks through it step by step, using one worked example from Al Noor Health, so that you can describe what happens at each step, who does it and what it produces. Session 05 then goes deeper into assessment and treatment methods; here the aim is to understand the whole journey from setting the context to monitoring and reporting.

## Learning objectives

- **GRC101-S04-O4** Describe the risk management process from context to monitoring
- **GRC101-S04-O1** Explain ISO 31000 principles, framework and process

## 1. The worked example

Al Noor Health, a fictional hospital group in Abu Dhabi, plans to launch a **telehealth service**: patients will book and hold video consultations with doctors through the group's mobile app, and doctors will view and update the patient's record during the call. The Chief Medical Officer sponsors the project. Launch is planned in six months.

We will follow the risks of this project through each step of the process in ISO 31000:2018 clause 6.

## 2. Communication and consultation (6.2)

**Communication and consultation** means sharing information about risk with stakeholders and seeking their views, throughout the process, before decisions are made. Communication is telling; consultation is asking and listening.

At Al Noor Health this means involving, from the start:

- doctors and nurses, who know how consultations actually run and what could harm a patient;
- the information security and data protection functions (second-line roles), who know the threats and obligations;
- the app developer and the video platform supplier;
- patient representatives, who know what would destroy trust.

Consultation is not a courtesy. The principle "inclusive" exists because people closest to the work see risks that a risk analyst at a desk will miss. A doctor may point out that a video call dropping in the middle of a mental-health consultation is itself a patient-safety risk.

**Output:** a list of stakeholders and how and when each will be consulted.

## 3. Scope, context and criteria (6.3)

This step sets the boundaries before anyone starts listing risks. ISO 31000:2018 divides it into defining the scope, understanding the external and internal context, and defining risk criteria.

**Scope.** What is in and out? For telehealth: the app, the video platform, the integration with the patient record system, the doctors' home and clinic set-ups, and the supplier. Out of scope: the existing in-person clinics.

**Context.** What is happening outside and inside the organisation that affects the objectives?

- *External context*: health regulation and data protection obligations, patient expectations, the supplier market, the threat landscape for healthcare.
- *Internal context*: Al Noor Health's strategy (grow outpatient services), its governance, its culture, its existing systems and the skills of its IT team.

**Objectives.** The project's objectives must be explicit, because risks are measured against them: safe consultations, patient privacy, availability during clinic hours, a positive patient experience, and launch within budget.

**Risk criteria.** **Risk criteria** are the terms of reference against which the significance of a risk is evaluated, such as the rating scales and the level at which a risk needs treatment or escalation. They come from the organisation's risk appetite and tolerances (Lesson S04-L03). At Al Noor Health they include:

- defined likelihood and consequence scales (for example, what "major" means for patient safety, privacy and money);
- how likelihood and consequence combine into a level of risk;
- what level is acceptable without further action, what needs treatment, and what must be escalated to the executive committee or the board.

Setting criteria before assessing risks is what makes the assessment fair. If you decide what "high" means after you have seen the results, you will bend the scale to fit the answer you want.

**Output:** a short context document with scope, objectives, stakeholders and risk criteria.

## 4. Risk assessment (6.4): identify, analyse, evaluate

**Risk assessment** is the overall process of risk identification, risk analysis and risk evaluation.

**Risk identification (6.4.2).** **Risk identification** means finding, recognising and describing risks, including their sources, events, causes and potential consequences. Techniques include workshops, interviews, checklists, past incidents, threat intelligence and process walkthroughs. The output is a list of risks written as clear statements (Lesson S04-L05). One of Al Noor Health's risks:

> Because doctors may join consultations from home networks and personal devices, an attacker could intercept or record a video consultation, leading to disclosure of patients' health information, harm to patients and regulatory action.

**Risk analysis (6.4.3).** **Risk analysis** means understanding the nature of a risk and determining its level. The analyst looks at causes and sources, existing controls and how well they work, likelihood and consequence, and how confident the analysis is. For the risk above, the team notes that the video platform encrypts calls, but that personal devices are not managed, and rates the risk: likelihood possible, consequence major, level High.

**Risk evaluation (6.4.4).** **Risk evaluation** means comparing the results of risk analysis with the risk criteria to decide whether a risk is acceptable or needs treatment, and with what priority. ISO/IEC 27005:2022 describes this as determining whether the risk "is acceptable or tolerable". Al Noor Health's criteria say a High risk to patient privacy is outside appetite and must be treated before launch.

Notice that analysis and evaluation are different decisions. Analysis says "this is High". Evaluation says "High is not acceptable for this type of risk, so we must act". Two organisations can analyse the same risk identically and evaluate it differently, because their appetites differ.

**Output:** an assessed and prioritised list of risks, recorded in the risk register.

## 5. Risk treatment (6.5)

**Risk treatment** is the choice and action taken to change a risk: reduce (modify) it, avoid it, share it or accept (retain) it. ISO 31000:2018 splits treatment into selecting treatment options (6.5.2) and preparing and implementing risk treatment plans (6.5.3).

For the interception risk, Al Noor Health chooses to **reduce** it:

- doctors may only join consultations from managed devices;
- the app checks the device before allowing a doctor to join;
- doctors receive a short briefing on holding consultations in private spaces.

The treatment plan names an owner, actions, resources, a timeline and how success will be measured. The team then rates the expected residual risk (Medium) and checks it against the criteria. If treatment cannot bring a risk within appetite, the options are further treatment, avoiding the activity, or escalating for a decision by someone with the authority to accept it. ISO/IEC 27005:2022 notes that treatment "can create new risks or modify existing risks". Here, for example, restricting doctors to managed devices creates a risk that consultations are cancelled when a device fails.

Session 05 covers the treatment options and how to justify a choice in detail.

**Output:** treatment plans, approved by the risk owner, and updated register entries.

## 6. Monitoring, recording and reporting (6.6 and 6.7)

### Monitoring and review (6.6)

**Monitoring and review** means continual checking of risks, controls and the process itself so that changes are detected and the management of risk stays effective. It runs alongside every step, not only at the end. At Al Noor Health it includes:

- tracking the treatment actions until they are complete;
- checking that the controls work in practice (for example, sampling consultations to confirm only managed devices joined);
- watching indicators that warn a tolerance is close to being breached (for example, the number of blocked device connections each week);
- reviewing the risks when something changes: a new threat, a new regulation, a serious incident, or the launch of a new service;
- reviewing the process itself, including whether the criteria and methods still fit.

Monitoring is shared. The risk owner and control owners monitor day to day (first line); the risk and security functions monitor and challenge (second-line roles); internal audit gives independent assurance on whether the whole arrangement works (third line).

### Recording and reporting (6.7)

The process and its results are documented and reported, so that decisions can be traced and the right people can act. Records include the context document, the risk register, treatment plans, risk acceptances and monitoring results. Reporting is tailored to its audience:

- the project board sees the project's top risks and treatment progress each month;
- the executive committee sees risks outside appetite and acceptances made under delegated authority;
- the board, through its risk committee, sees the group's top risks against appetite and any breached tolerances.

Good reporting answers the board's question from Session 01: "Are we doing the right things, within appetite?". A report that lists 200 risks in a heat map does not answer it.

### The whole process on one page

| Step (ISO 31000:2018) | Key question | Typical output |
|---|---|---|
| Communication and consultation (6.2) | Who needs to know, and whose views do we need? | Stakeholder and consultation plan |
| Scope, context and criteria (6.3) | What are we assessing, against which objectives, using which yardstick? | Scope, objectives, risk criteria |
| Risk identification (6.4.2) | What could happen, why and with what effect? | Risk statements |
| Risk analysis (6.4.3) | How likely, how severe, how good are current controls? | Ratings, inherent and residual |
| Risk evaluation (6.4.4) | Is it acceptable against our criteria? What comes first? | Prioritised list, treatment decisions needed |
| Risk treatment (6.5) | What will we do about it, and who will do it? | Treatment plans, risk acceptances |
| Monitoring and review (6.6) | Is anything changing? Are controls working? | Monitoring records, updated ratings |
| Recording and reporting (6.7) | Can we show what we decided and why? Who needs to know? | Register, reports to management and board |

## GCC case

Gulf Meridian Bank, a fictional UAE bank, wants to move its customer complaints system to a cloud service. The project manager writes to the risk function: "We held a risk workshop with the IT team yesterday and found 14 risks. We rated them using the 5 × 5 matrix from another bank's methodology, because ours was being updated. Three came out High, so we will mitigate those and accept the rest. Launch is next month, so please sign off the assessment by Friday."

1. Which steps of the ISO 31000 process have been skipped or done poorly? Give at least three.
2. Why is it a problem to use another bank's rating matrix?
3. Who should accept the risks that are not mitigated, and on what basis?

## Knowledge check

1. What is the difference between risk analysis and risk evaluation?

Answer: Risk analysis works out the nature and level of a risk (how likely, how severe, how effective current controls are). Risk evaluation compares that level with the risk criteria to decide whether the risk is acceptable or needs treatment, and with what priority.

2. Why must risk criteria be set before risks are assessed?

Answer: So that ratings are consistent and fair. If criteria are set after seeing the results, people can bend the scales to fit the answer they want, and different assessments cannot be compared.

3. At what point in the process does monitoring and review happen?

Answer: Continually, alongside every step. It covers the risks, the controls, the treatment actions and the process itself, and it is triggered by change as well as by a schedule.

## Key terms

- **Communication and consultation** — Sharing information about risk with stakeholders and seeking their views, throughout the process, before decisions are made.
- **Monitoring and review** — Continual checking of risks, controls and the process itself so that changes are detected and the management of risk stays effective.
- **Risk analysis** — Understanding the nature of a risk and determining its level.
- **Risk assessment** — The overall process of risk identification, risk analysis and risk evaluation.
- **Risk criteria** — The terms of reference against which the significance of a risk is evaluated, such as the rating scales and the level at which a risk needs treatment or escalation.
- **Risk evaluation** — Comparing the results of risk analysis with the risk criteria to decide whether a risk is acceptable or needs treatment, and with what priority.
- **Risk identification** — Finding, recognising and describing risks, including their sources, events, causes and potential consequences.
- **Risk treatment** — The choice and action taken to change a risk: reduce (modify) it, avoid it, share it or accept (retain) it.

## Summary

- The ISO 31000:2018 process is: communication and consultation; scope, context and criteria; risk assessment (identify, analyse, evaluate); risk treatment; monitoring and review; recording and reporting.
- Context and criteria come first: objectives and the yardstick must exist before any risk is rated.
- Analysis rates a risk; evaluation decides whether that rating is acceptable against the criteria.
- Communication, monitoring and recording run throughout, not only at the end.
- **Practical takeaway:** before you sign off any risk assessment, ask four questions: what was the scope, which criteria were used, who was consulted, and who accepted what remains?

## References

- ISO 31000:2018 *Risk management — Guidelines*, International Organization for Standardization (ISO): https://www.iso.org/standard/65694.html
- ISO/IEC 27005:2022 *Information security, cybersecurity and privacy protection — Guidance on managing information security risks*, ISO/IEC: https://www.iso.org/standard/80585.html
- NIST IR 8286r1 *Integrating Cybersecurity and Enterprise Risk Management (ERM)*, December 2025, National Institute of Standards and Technology: https://doi.org/10.6028/NIST.IR.8286r1
