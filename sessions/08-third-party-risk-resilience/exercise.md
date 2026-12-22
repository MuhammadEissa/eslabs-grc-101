# Exercise 08 — Supplier tiering, due diligence and BIA

## Objectives

By the end of this exercise you will be able to:

- **GRC101-S08-O2** Apply a tiered vendor due-diligence questionnaire.
- **GRC101-S08-O4** Conduct a simple BIA and set RTO and RPO.
- **GRC101-S08-O5** Identify concentration and fourth-party risk.

Time: about 50 minutes in class (40 minutes of work and 10 minutes of discussion), or about 1 hour on your own.

## Scenario

Gulf Meridian Bank is a fictional UAE bank. It plans to move the back end of its mobile banking platform to a fictional cloud software provider, Qamar Ledger Cloud. The Head of Retail Banking, who owns the mobile banking service and its risks, wants a recommendation before the contract is negotiated. At the same time, the bank's business continuity manager is refreshing the BIA for five business processes, and mobile banking is one of them.

You are a GRC analyst in the second-line information security risk team. Your manager has asked you to do three things: tier five suppliers, assess Qamar Ledger Cloud's questionnaire, and complete the BIA so that the bank can compare its own recovery needs with what Qamar Ledger Cloud offers.

All suppliers and providers in this exercise are fictional.

## Instructions

### Part A: Tier the suppliers and assess the questionnaire (about 22 minutes)

**Step 1: Tier five suppliers (about 7 minutes).**

1. Download `S08-supplier-tiering.csv`. It describes suppliers V01–V05.
2. Rate each supplier High, Medium or Low on the four factors from Lesson S08-L02: criticality of the service, data, access and substitutability.
3. Apply the course's tiering rule:
   - **Tier 1:** criticality is High, or both data and access are High.
   - **Tier 2:** not Tier 1, but at least one factor is Medium or High.
   - **Tier 3:** all four factors are Low.
4. Give a one-sentence reason for each tier.

**Step 2: Assess Qamar Ledger Cloud's due diligence questionnaire (about 15 minutes).**

1. Download `S08-due-diligence-questionnaire.csv`. It contains Qamar Ledger Cloud's (V01) answers to questions Q01–Q12, the evidence it provided and the bank's minimum requirement for each question. The `asked_of_tiers` column shows which tiers receive each question.
2. Rate each answer against the bank's requirement using one of: **Satisfactory**, **Partially satisfactory**, **Unsatisfactory** or **Not evidenced**. Rate what the evidence shows, not what the supplier claims.
3. Add a short comment for every rating below Satisfactory.
4. Name every fourth party that appears in the answers, and note any concentration risk you can see. The bank's in-house card authorisation system also runs on Ghayma Cloud, UAE region A.
5. Write a recommendation for the Head of Retail Banking: **Approve**, **Approve with conditions** or **Do not approve**, with a reason of two to four sentences.
6. List up to five conditions or contract clauses you would require, and say for each whether it must be met **before signature** or **by a date after signature**.

### Part B: Complete the BIA (about 18 minutes)

1. Download `S08-bia-worksheet.csv`. It gives the impact of losing each process P01–P05 after 1, 4, 8, 24 and 72 hours, the catch-up time needed after the system is restored, and how much data loss each owner can tolerate.
2. Apply the bank's BIA rules:
   - **MTD:** the bank treats **Severe** impact as unacceptable. Set the maximum tolerable downtime (MTD) to the earliest interval at which impact reaches Severe. If impact never reaches Severe within 72 hours, record "more than 72 hours" and propose a value with a reason.
   - **RTO:** the recovery time objective must be no longer than the MTD minus the catch-up time. You may set it shorter to keep a margin; if you do, say why.
   - **RPO:** set the recovery point objective from the data loss tolerance column.
3. Rank the processes in recovery order (1 = recover first).
4. For P02 (mobile banking), compare your RTO and RPO with Qamar Ledger Cloud's answers to Q09 and Q10. Record the gap in the `supplier_gap` column.
5. Look at the `key_dependencies` column for all five processes and note any provider that appears more than once.

### Discussion questions

1. Your BIA and Qamar Ledger Cloud's resilience answers do not match. Describe two realistic options for closing the gap, and say who at the bank should decide which option to take.
2. Where exactly is the concentration risk in this exercise, and where is the fourth-party risk? Why would a review of Qamar Ledger Cloud on its own not reveal the concentration?
3. Falaj Cooling Services (V04) never sees any bank data. Explain why it can still be a Tier 1 supplier, and name two things its due diligence should focus on.

### Worksheet

| ID | Criticality | Data | Access | Substitutability | Tier | Reason |
|---|---|---|---|---|---|---|
| V01 | | | | | | |
| V02 | | | | | | |
| V03 | | | | | | |
| V04 | | | | | | |
| V05 | | | | | | |

| ID | Rating | Comment |
|---|---|---|
| Q01 | | |
| Q02 | | |
| Q03 | | |
| Q04 | | |
| Q05 | | |
| Q06 | | |
| Q07 | | |
| Q08 | | |
| Q09 | | |
| Q10 | | |
| Q11 | | |
| Q12 | | |

| ID | MTD | RTO | RPO | Recovery priority | Supplier gap or note |
|---|---|---|---|---|---|
| P01 | | | | | |
| P02 | | | | | |
| P03 | | | | | |
| P04 | | | | | |
| P05 | | | | | |

## Deliverable checklist

Submit everything as text in the **Exercise 08 deliverable** practical.

- All five suppliers rated on the four factors and given a tier, each with a reason.
- All twelve questionnaire answers rated, with a comment for every rating below Satisfactory.
- The fourth parties in Qamar Ledger Cloud's answers named, and the concentration risk described.
- A recommendation (approve, approve with conditions or do not approve) with a reason, and up to five conditions, each marked before signature or after signature with a date.
- MTD, RTO, RPO and recovery priority set for all five processes, each consistent with the bank's BIA rules.
- The P02 supplier gap stated in hours and minutes.
- All three discussion questions answered in two to five sentences each.
- No real organisations, employers or internal documents used.

## References

- NIST CSWP 29 *The NIST Cybersecurity Framework (CSF) 2.0*, February 2024, National Institute of Standards and Technology: https://doi.org/10.6028/NIST.CSWP.29
- NIST SP 800-161 Rev. 1 *Cybersecurity Supply Chain Risk Management Practices for Systems and Organizations*, May 2022 (updated November 2024), National Institute of Standards and Technology: https://csrc.nist.gov/pubs/sp/800/161/r1/upd1/final
- NIST SP 800-34 Rev. 1 *Contingency Planning Guide for Federal Information Systems*, May 2010 (updated November 2010), National Institute of Standards and Technology: https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final
- ISO 22301:2019 *Security and resilience — Business continuity management systems — Requirements*, ISO: https://www.iso.org/standard/75106.html
- Lessons S08-L01 (Third parties and the TPRM lifecycle), S08-L02 (Tiering suppliers and running due diligence), S08-L04 (Business impact analysis: setting RTO and RPO) and S08-L05 (Concentration and fourth-party risk) in this session.
