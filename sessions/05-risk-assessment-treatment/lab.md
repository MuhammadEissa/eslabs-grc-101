# Lab 05 — Risk register for Gulf Meridian Bank

## Objectives

By the end of this lab you will be able to:

- **GRC101-S05-O6** Build a risk register for a fictional GCC bank, with complete, consistent entries for eight risks.
- **GRC101-S05-O2** Rate each risk's inherent and residual level with Gulf Meridian Bank's likelihood × impact matrix, with a rationale for each rating.
- **GRC101-S05-O4** Choose and justify a treatment option for each risk, and plan the treatment of every risk outside appetite.
- **GRC101-S05-O5** Define key risk indicators, with thresholds, for the top risks.

Time: about 1.5 hours. Allow about 10 minutes for Part A, 20 for Part B, 20 for Part C, 10 for Part D, 5 for Part E and 5 for the second look, and the rest to finish any remaining entries.

## Scenario

Gulf Meridian Bank is a fictional UAE bank with retail, corporate and card businesses, about 80 branches and a mobile banking app used by about 600,000 customers. Its regulator is the Central Bank of the UAE (CBUAE). This lab does not test CBUAE rules; Session 07 covers the regulatory landscape, and nothing in this lab is legal advice.

You are a new analyst in the bank's information security risk team, which is a second-line role reporting to the Chief Risk Officer (CRO). The CRO has asked you to prepare the first eight entries of a refreshed information security risk register for next month's board risk committee. The committee wants to see, for each risk: a clear statement, the owner, inherent and residual ratings with reasons, whether the risk is within appetite, the treatment decision, and how the bank will know whether the risk is getting worse.

You have:

- **`S05-gmb-risk-scenarios.csv`**: eight short scenario notes (SC01–SC08) gathered from interviews with business and IT managers, with the existing controls, the evidence that they operate, the data available for indicators and the manager accountable for each area.
- **`S05-rating-criteria.csv`**: the bank's likelihood and impact scales, the level bands, the Severe-impact rule, the appetite rules for each level and the review frequencies. These are the same course criteria used in Lesson S05-L02.
- **`S05-risk-register-template.csv`**: the register, with one row per scenario (R-01 for SC01, and so on) and the course fields from Lesson S05-L05.

Two facts from earlier sessions also apply:

- The board has a **low appetite for risks that could lead to customers' personal data being disclosed without authorisation**.
- The bank's metrics pack sets a tolerance: if more than **5%** of critical vulnerabilities on internet-facing systems remain unpatched after **14 days**, the CISO escalates to the risk committee. Customer-facing digital channels must be available **99.5%** of the time each month; below **99.0%** is escalated to the risk committee.

All figures in the scenarios are illustrative values for the fictional bank.

## Instructions

Work in the register template, one row per risk. You can use a spreadsheet, but save and submit as text (CSV or a table pasted into the practical). Keep each cell short: one or two sentences.

### Part A: statements and owners (about 10 minutes)

1. For each scenario, write one well-formed risk statement in the course template: "Because <cause>, <event> could happen, leading to <consequence for an objective>." If a scenario contains more than one risk, write the most serious and note the others in `status`.
2. Fill in `risk_category` (for example fraud, cyber attack, third party, availability, data protection, access control), `objective_affected` and `risk_owner`. The owner must be a named role with the accountability and authority to manage the risk, not a team, a committee or the second line.
3. Fill in `existing_controls` and, in `control_evidence`, whether each control operates and how you know.

### Part B: rate the risks (about 20 minutes)

1. Rate **inherent** likelihood and impact (1–5) for each risk, imagining that the existing controls were absent. Calculate the score and look up the level, applying the Severe-impact rule.
2. Rate **residual** likelihood and impact, counting only controls with evidence that they operate. Calculate the score and level.
3. In `rating_rationale`, write one or two lines starting "because" that explain the residual ratings: which controls you counted, which you did not, and why.
4. In `within_appetite`, write Yes or No using the appetite rules.

### Part C: treatment (about 20 minutes)

1. For **every** risk, choose `treatment_option`: Modify, Avoid, Share or Retain, or a combination (for example "Modify + Share").
2. In `treatment_justification`, use the Lesson S05-L04 format in brief: why this option, why not the main alternative, and what residual remains.
3. For every risk whose residual level is **High or Critical**, complete the treatment plan: `treatment_actions`, `action_owner`, `due_date` and the target rating (`target_likelihood`, `target_impact`, `target_level`).
4. For every risk you retain, fill in `accepted_by_until` with the role entitled to accept it under the appetite rules and an expiry date. For a risk you avoid, explain in `status` what must stop or not start.

### Part D: key risk indicators (about 10 minutes)

For the **three highest-rated residual risks that you are not avoiding**, define one KRI each: `kri` (what is measured), `kri_thresholds` (green, amber and red), and `kri_source_frequency` (where the data comes from and how often). Prefer leading indicators, use the data the scenarios say is available, and set thresholds from a tolerance where one exists.

### Part E: summary for the risk committee (about 5 minutes)

Write a short cover note of no more than 150 words for the CRO: the top three risks by residual level, any risk where the current register is wrong (look carefully at SC05), the decisions the committee must take (acceptances it must approve, risks to avoid), and one KRI the committee should watch.

### Second look (about 5 minutes)

Take a break, then read your register as if someone else wrote it. Pick two risks and check: is the statement well formed, is the owner right, does the residual rating count only operating controls, and does the justification say why not the alternatives? Make one improvement to each.

## Deliverable checklist

Submit everything as text in the **Lab 05 deliverable** practical.

- Eight register rows (R-01 to R-08), each with a well-formed risk statement, category, objective, a named risk owner and existing controls with evidence.
- Inherent and residual likelihood, impact, score and level for every risk, consistent with the bank's matrix and the Severe-impact rule.
- A rating rationale for every residual rating that names the controls counted and not counted.
- "Within appetite" answered for every risk according to the appetite rules.
- A treatment option and justification for every risk; a treatment plan with actions, owners, due dates and target rating for every High or Critical residual risk.
- An acceptance by the correct role, with an expiry date, for every retained risk.
- Three KRIs with green, amber and red thresholds, a source and a frequency.
- A cover note of no more than 150 words for the CRO.
- Only the fictional bank used; no real employer names, systems or data.

## References

- ISO/IEC 27005:2022 *Information security, cybersecurity and privacy protection — Guidance on managing information security risks*, ISO/IEC: https://www.iso.org/standard/80585.html
- NIST SP 800-30 Rev. 1 *Guide for Conducting Risk Assessments*, September 2012, National Institute of Standards and Technology: https://csrc.nist.gov/pubs/sp/800/30/r1/final
- NIST IR 8286r1 *Integrating Cybersecurity and Enterprise Risk Management (ERM)*, December 2025, National Institute of Standards and Technology: https://doi.org/10.6028/NIST.IR.8286r1
- Lessons S05-L02 (rating), S05-L04 (treatment) and S05-L05 (KRIs and the register) in this session, and Lesson S04-L05 (risk statements) in Session 04.
