# S05-L02 — Rating risk with a likelihood × impact matrix

## Overview

Most risk registers in the GCC, and around the world, rate risks on a grid of likelihood against impact. The grid looks simple, and that is the danger: without defined scales and clear rules, two people will rate the same risk differently and the colours on the heat map will mean nothing. This lesson shows you how a well-built matrix works, gives you the course's 5 × 5 scales for Gulf Meridian Bank, and walks through rating a risk from inherent to residual, with a rationale someone else could check.

## Learning objectives

- **GRC101-S05-O2** Rate risks qualitatively with a likelihood × impact matrix

## 1. Scales before ratings

Session 04 taught that risk is rated by two judgements, likelihood and consequence, and that the **risk criteria** must be set before anything is rated. A rating matrix is the most common way of writing those criteria down.

NIST SP 800-30 Rev. 1 describes the choices:

- **Qualitative risk analysis** is rating risks with defined word categories, such as low, medium and high, rather than numbers. NIST notes that this kind of assessment "supports communicating risk results to decision makers", but warns that unless each value is clearly defined, "different experts relying on their individual experiences could produce significantly different assessment results".
- **Semi-quantitative risk analysis** is rating risks with numbered scales or bins, such as 1–5, whose numbers rank risks but do not measure money or probability. NIST describes these as using "bins, scales, or representative numbers whose values and meanings are not maintained in other contexts".
- **Quantitative risk analysis**, covered in Lesson S05-L03, estimates risk in numbers that keep their meaning outside the assessment, such as money per year.

Most organisations use a 5 × 5 matrix with numbers (1–5) and words (Rare to Almost certain). Strictly, that is semi-quantitative, but it is usually called qualitative, because the numbers are labels for defined categories, not measurements.

Whatever you call it, the rule is the same: **each level must be defined well enough that two assessors would pick the same one**.

## 2. The course scales for Gulf Meridian Bank

The scales below are this course's illustrative risk criteria for Gulf Meridian Bank, the fictional UAE bank used throughout. They are not taken from any standard or regulator. You will use them in the lab.

### Likelihood (over the next 12 months)

| Rating | Label | Description | Frequency guide |
|---|---|---|---|
| 1 | Rare | Could happen only in exceptional circumstances | Less than once in 10 years |
| 2 | Unlikely | Could happen, but not expected | Once in 5 to 10 years |
| 3 | Possible | Might well happen | Once in 1 to 5 years |
| 4 | Likely | Expected to happen | About once a year |
| 5 | Almost certain | Expected to happen several times | Several times a year |

### Impact (use the highest area that applies)

| Rating | Label | Financial loss | Customers | Regulatory and legal | Operations |
|---|---|---|---|---|---|
| 1 | Minimal | Below AED 1 million | No noticeable effect | No reportable matter | Disruption under 1 hour, no customer effect |
| 2 | Minor | AED 1–5 million | A few customers affected, put right quickly | Minor reportable matter, no regulatory action | A key service down for 1–4 hours |
| 3 | Moderate | AED 5–25 million | Hundreds of customers affected, or local media coverage | Regulator asks for explanations or opens an inquiry | A key service down for 4–12 hours |
| 4 | Major | AED 25–100 million | Thousands of customers affected, or national media coverage | Regulatory sanction or fine | A key service down for 12–48 hours |
| 5 | Severe | Above AED 100 million | Large-scale customer harm and sustained national coverage | Severe sanction or action affecting the bank's licence | A key service down for more than 48 hours |

Two points about these scales:

- **Impact has several areas.** A risk that costs little money but exposes thousands of customers' data is still a 4. Rate each area that applies and use the highest. This stops financial impact from hiding everything else.
- **The limits have reasons.** "More than 48 hours" is Severe because the bank could not cope without its payment systems for longer than that: it could no longer settle customer payments, and it would expect its regulator to step in. A limit nobody can explain is hard to defend.

## 3. The matrix and its rules

The **risk matrix** is a grid that combines a likelihood rating and an impact rating into a level of risk, using rules set in the organisation's risk criteria. Gulf Meridian Bank's matrix multiplies the two ratings to give a **risk score**, the number produced by combining likelihood and impact ratings on numbered scales, used to sort and band risks, not as a measure of money.

| Likelihood ↓ / Impact → | 1 Minimal | 2 Minor | 3 Moderate | 4 Major | 5 Severe |
|---|---|---|---|---|---|
| **5 Almost certain** | 5 Medium | 10 High | 15 High | 20 Critical | 25 Critical |
| **4 Likely** | 4 Low | 8 Medium | 12 High | 16 High | 20 Critical |
| **3 Possible** | 3 Low | 6 Medium | 9 Medium | 12 High | 15 High |
| **2 Unlikely** | 2 Low | 4 Low | 6 Medium | 8 Medium | 10 High |
| **1 Rare** | 1 Low | 2 Low | 3 Low | 4 Low | 5 High (rule) |

The bands are: **Low** 1–4, **Medium** 5–9, **High** 10–16, **Critical** 20–25, with one override: **an impact of 5 (Severe) is never rated below High**. Without the override, a rare event that could end the bank would score 5 and sit in the same band as a frequent nuisance. The board would not accept that, so the criteria say so explicitly.

The override illustrates a wider point: **a matrix does not have to be a multiplication table**. NIST SP 800-30's example table (Table I-2) is not symmetric. In it, a Very High likelihood with a Very Low impact gives a Very Low risk, while a Very Low likelihood with a Very High impact gives a Low risk. Each organisation decides how the two judgements combine, writes that down in its criteria, and applies it consistently.

A **heat map** is a risk matrix with risks plotted on it and cells coloured by level of risk, used to show many risks at once. Plotting each risk twice, at its inherent and residual position with an arrow between them, shows the board what the controls are doing.

## 4. Rating a risk, step by step

Here is one risk from Gulf Meridian Bank's contact centre.

> Because contact-centre agents can open any customer's full record without recording a reason, an agent could copy customer data and sell it to fraudsters, leading to fraud losses for customers, regulatory action and loss of trust.

**Step 1: check the statement.** It has a cause, an uncertain event and consequences linked to objectives (Session 04's five tests). You can only rate a risk you can picture.

**Step 2: rate inherent risk.** Inherent risk is the level before taking account of existing controls. Imagine no logging, no data loss controls and no vetting.

- Likelihood 4 (Likely): about 300 agents with unrestricted access, and the bank's fraud team has seen agents at other banks sell customer data.
- Impact 4 (Major): thousands of customers' records could be exposed, followed by regulatory sanction. Financially it might be Moderate, but customers and regulatory are Major, and the highest area counts.
- Score 16: **High**.

**Step 3: list the existing controls, and the evidence that they work.**

| Control | Works? | Effect |
|---|---|---|
| Data loss prevention (DLP) tool blocks emails and uploads containing customer ID numbers | Yes: tested last quarter | Reduces likelihood: the easy routes out are blocked |
| Every record view is logged | Partly: logs exist but nobody reviews them | Little effect today: nobody would notice |
| Pre-employment vetting of agents | Yes | Small effect on likelihood |

**Step 4: rate residual risk** using only the controls that operate. The data loss tool closes the easiest routes, but an agent could still photograph the screen.

- Likelihood 3 (Possible). Impact 4 (Major): the controls do not limit how much data one agent could take. Score 12: **High**.

**Step 5: write the rationale.** NIST SP 800-30 says that repeatability improves with "the annotation of assessed values (e.g., this value is high because of the following reasons)". For example:

> Residual likelihood 3: DLP tested and blocking electronic routes; screen photography still possible; access logs not reviewed, so misuse would go undetected. Impact 4: one agent can view thousands of records; regulatory sanction likely.

**Step 6: evaluate.** Analysis says "High". Evaluation compares this with the criteria: at Gulf Meridian Bank, High is outside appetite for customer data risks, so a treatment plan is needed (Lesson S05-L04). One obvious candidate is to start reviewing the logs, which would turn an existing but idle control into a working one.

## 5. Common rating mistakes

| Mistake | What it looks like | Better practice |
|---|---|---|
| Undefined scales | "Likely" means this year to one person and this decade to another | Use the defined scales, with a time frame, every time |
| False precision | "Risk A scores 12, risk B scores 6, so A is twice as bad" | Scores are labels on ordinal scales; use them to sort and band, not to do arithmetic |
| Rating the worst imaginable case | Every risk becomes "the bank fails" | Rate the realistic worst case of the scenario as written; if a catastrophic scenario is credible, write it as its own risk |
| Everything in the middle | Most risks rated 3 × 3 to avoid argument | Ask for the evidence behind each rating; challenge clusters when the register is reviewed |
| Residual equals inherent minus hope | Residual rated Low because a control "exists" | Count only controls with evidence that they operate |
| Rating the control, not the risk | "Firewall: High" | Rate the scenario; controls change its likelihood or impact |
| One person rates alone | Ratings reflect one person's memory | Rate in a short workshop with the risk owner and someone who knows the threats |

A **calibration session**, a short exercise in which assessors rate the same sample risks and discuss the differences until they apply the scales the same way, helps: before a big assessment, give five sample risks to every assessor, and compare. This is the practical meaning of ISO 31000's principle "structured and comprehensive".

## GCC case

Al Noor Health, the fictional hospital group in Abu Dhabi, uses a 5 × 5 matrix similar to the bank's, with an extra impact area for patient safety. Two analysts rate the same risk independently:

> Because the pharmacy dispensing system runs on a single database server with backups that have never been test-restored, a server failure could stop dispensing for more than a day, leading to delayed medication for inpatients and possible patient harm.

- Analyst A rates likelihood 2 (Unlikely: "the server has never failed") and impact 5 (Severe: "patients could be harmed"). Residual: 2 × 5.
- Analyst B rates likelihood 4 (Likely: "hardware fails, and the backups are untested") and impact 2 (Minor: "the wards can use paper for a while"). Residual: 4 × 2.

1. The two scores, 10 and 8, are close. Does that mean the analysts agree? Explain.
2. Which elements of each rating would you challenge, and what evidence would you ask for?
3. What should Al Noor Health change in its process so that this disagreement is caught and resolved before the register is reported?

## Knowledge check

1. Using the Gulf Meridian Bank matrix, what level is a risk with likelihood 1 (Rare) and impact 5 (Severe), and why?

Answer: High. The score is 5, which would normally be Medium, but the bank's criteria say an impact of 5 is never rated below High, because a rare event that could cause severe harm must be visible to senior management.

2. Why is it wrong to say a risk scoring 16 is "twice as risky" as one scoring 8?

Answer: The numbers are labels on ordinal scales with defined categories, not measurements. They sort risks into bands; they do not show how much more loss one risk could cause than another.

3. A control is listed for a risk but there is no evidence that it has operated this year. Should it reduce the residual rating?

Answer: No. Residual risk should reflect only controls with evidence that they operate. Until the control is shown to work, rate the residual risk as if it were absent, and record the gap.

## Key terms

- **Calibration session** — A short exercise in which assessors rate the same sample risks and discuss the differences until they apply the scales the same way.
- **Heat map** — A risk matrix with risks plotted on it and cells coloured by level of risk, used to show many risks at once.
- **Inherent risk** — The level of a risk before taking account of existing controls.
- **Level of risk** — The significance of a risk, expressed as the combination of its consequences and their likelihood.
- **Qualitative risk analysis** — Rating risks with defined word categories, such as low, medium and high, rather than numbers.
- **Residual risk** — The level of risk that remains after existing controls and treatment.
- **Risk criteria** — The terms of reference against which the significance of a risk is evaluated, such as the rating scales and the level at which a risk needs treatment or escalation.
- **Risk matrix** — A grid that combines a likelihood rating and an impact rating into a level of risk, using rules set in the organisation's risk criteria.
- **Risk score** — The number produced by combining likelihood and impact ratings on numbered scales, used to sort and band risks, not as a measure of money.
- **Semi-quantitative risk analysis** — Rating risks with numbered scales or bins, such as 1–5, whose numbers rank risks but do not measure money or probability.

## Summary

- A likelihood × impact matrix only works if every level is defined, with a time frame for likelihood and several areas for impact.
- The organisation's criteria decide how the two ratings combine; a matrix can include rules, such as "Severe impact is never below High", and need not be symmetric.
- Rate inherent risk first, then residual risk using only controls with evidence that they operate, and record a rationale for every rating.
- Scores sort and band risks; they are not measurements, so do not do arithmetic with them.
- **Practical takeaway:** for every rating you give, write one line that starts "because…". If you cannot, the rating is a guess.

## References

- NIST SP 800-30 Rev. 1 *Guide for Conducting Risk Assessments*, September 2012 (Sec. 2.3.2 and Appendices G–I), National Institute of Standards and Technology: https://csrc.nist.gov/pubs/sp/800/30/r1/final
- ISO/IEC 27005:2022 *Information security, cybersecurity and privacy protection — Guidance on managing information security risks*, ISO/IEC: https://www.iso.org/standard/80585.html
- ISO 31000:2018 *Risk management — Guidelines*, International Organization for Standardization (ISO): https://www.iso.org/standard/65694.html
