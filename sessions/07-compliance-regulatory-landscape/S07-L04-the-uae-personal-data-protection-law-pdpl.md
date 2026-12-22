# S07-L04 — The UAE Personal Data Protection Law (PDPL)

## Overview

The UAE's federal data protection law has been in force since January 2022. It looks familiar to anyone who knows the GDPR, but its scope, its exclusions and its reliance on Executive Regulations make it different in practice. This lesson gives you the PDPL's structure and main obligations at foundation level, shows where it stops applying, and compares it with the GDPR.

## Learning objectives

- **GRC101-S07-O2** Summarise GDPR and UAE PDPL obligations at foundation level

## 1. What the PDPL is

The **UAE PDPL** is Federal Decree by Law No. (45) of 2021 Concerning the Protection of Personal Data. It was issued on 20 September 2021 and, by its Article 31, came into force on 2 January 2022. A companion law, Federal Decree-Law No. (44) of 2021, established the **UAE Data Office**, the federal data regulator that receives breach reports and complaints and enforces the PDPL. The official English translation calls this body "the Bureau" in most articles; this course uses the name on the UAE government portal, the UAE Data Office.

The PDPL uses the same core vocabulary as the GDPR: personal data, data subject, controller, processor, processing and data breach, defined in its Article 1 in similar terms. Its version of special categories is **sensitive personal data**: the PDPL's term for personal data that directly or indirectly reveals a person's family, ethnic origin, political or philosophical opinions, religious beliefs, criminal record, biometric data, or health and physical, psychological, mental, genetic or sexual condition.

## 2. Scope: who it covers, and what it excludes

Article 2(1) applies the law to processing of personal data, by electronic or other means, by:

- each data subject residing in the UAE or having a place of business in it;
- each controller or processor residing in the UAE, whether the data subjects are inside or outside the UAE;
- each controller or processor outside the UAE processing personal data of data subjects inside the UAE.

So the PDPL, like the GDPR, has extraterritorial scope.

Article 2(2) then lists what the law does **not** apply to. This list is the most important part of the law for a GRC analyst, because it decides whether the PDPL belongs in the obligations register at all:

| Exclusion (Article 2(2)) | Wording in the official English text |
|---|---|
| (a) | Government Data |
| (b) | Governmental entities which control or process Personal Data |
| (c) | Personal Data held by the security and judicial authorities |
| (d) | A Data Subject who processes his/her data for personal purposes |
| (e) | Personal Health Data that has legislation regulating its protection and processing |
| (f) | Personal banking and credit data and information that have legislation regulating their protection and processing |
| (g) | Companies and establishments located in free zones in the Country and have special legislations regarding Personal Data protection |

Three consequences follow for the organisations in this course.

- **A UAE bank.** Customer banking and credit data that is regulated by its own legislation falls outside the PDPL, which is why Session 01 did not list the PDPL among Gulf Meridian Bank's obligations. The bank's customer-data obligations come instead from banking law and CBUAE rules (Lesson S07-L05). Other personal data the bank holds, such as data about job applicants or visitors, needs a separate applicability decision.
- **An Abu Dhabi hospital.** Patient health data that has its own legislation falls outside the PDPL. The UAE government portal lists Federal Law No. 2 of 2019 on the use of information and communication technology in health fields among the UAE's data protection laws, and in Abu Dhabi the Department of Health's ADHICS standard has its own data privacy domain. Staff data and marketing data may still be inside the PDPL.
- **A federal authority such as EDSA.** Governmental entities are excluded. That does not mean "no rules": other government data and security rules apply instead.
- **Free zones.** Some free zones, such as the Dubai International Financial Centre (DIFC), have their own data protection laws.

The pattern is that the PDPL often **partly** applies: to some of an organisation's data but not all. Applying these exclusions to a real organisation is a legal question; record the facts and counsel's conclusion in the applicability assessment.

## 3. Consent and the processing controls

The PDPL starts from consent. Article 4 states: "It is prohibited to process Personal Data without the consent of its owner", and then lists exceptions where consent is not needed. They include processing that is necessary to protect the public interest, for legal claims, for occupational or preventive medicine and health care, for public health, for archiving and research, to protect the data subject's interests, for employment and social protection obligations, to perform a contract with the data subject, and to meet obligations in other UAE laws. The Executive Regulations may add more.

Where consent is used, Article 6 requires that the controller can prove it, that it is clear, simple and unambiguous, and that the data subject can withdraw it easily.

Article 5 sets the "Personal Data Processing Controls", which closely resemble the GDPR principles: processing must be fair, transparent and lawful; for a specific and clear purpose; limited to what is necessary; accurate and kept up to date, with incorrect data corrected or deleted; kept securely; and not kept after the purpose is exhausted, unless the data subject is made anonymous.

## 4. What controllers and processors must do

| Obligation | Article | Foundation-level summary |
|---|---|---|
| General controller obligations | 7 | Technical and organisational measures; protection at design and during processing, including pseudonymisation; limit processing by default; appoint only processors with sufficient guarantees |
| Record of personal data | 7(4) | Keep a special record of personal data (categories, who has access, purpose, retention, cross-border movement, security measures) and give it to the UAE Data Office on request |
| Processor obligations | 8 | Process only on the controller's instructions and contract; protect the data; keep its own record; delete data at the end of processing |
| Breach reporting | 9 | Notify the UAE Data Office of a breach that would prejudice privacy, confidentiality and security, with listed details; notify the data subject in defined cases; processors tell the controller as soon as they become aware |
| Data protection officer | 10–12 | Required where processing creates a high risk through new technology or volume, involves systematic assessment of sensitive personal data, or covers a large volume of sensitive personal data |
| Data subject rights | 13–19 | Information, data transfer (portability), correction or erasure, restriction, stopping processing, objecting to automated decisions, a clear way to contact the controller |
| Security | 20 | Appropriate technical and organisational measures for the level of risk |
| Impact assessment | 21 | Before processing using new technologies that would pose a high risk; required for profiling with legal effects and for large volumes of sensitive personal data |
| Cross-border transfers | 22–23 | Allowed to countries with adequate data protection law or under relevant agreements, approved by the UAE Data Office; otherwise only in listed cases, such as a contract with protective terms or explicit consent |
| Complaints | 24 | Data subjects can complain to the UAE Data Office |

Notice what Article 9 does **not** contain: a number of hours. The controller must notify "within the period and in accordance with the measures and requirements set by the Executive Regulations". That leads to the PDPL's biggest practical issue.

## 5. The Executive Regulations

**Executive Regulations** are the detailed implementing rules for a UAE federal law, issued by the Cabinet, that set the procedures, time limits and thresholds the law leaves open. The PDPL relies on them heavily. It leaves to them, among other things:

- the time limit for breach notification (Article 9);
- the criteria for when a DPO is required (Article 10(4));
- the controls for cross-border transfers (Article 23(2));
- the standards for exempting establishments that do not process a large volume of personal data (Article 3), and any additional consent exceptions (Article 4).

Article 26 leaves the list of violations and administrative penalties to a Cabinet decision. Article 28 required the Executive Regulations to be issued within six months of the law, and Article 29 gives controllers and processors "a period of no more than six (6) months as of the date on which its Executive Regulations are issued" to regularise their position.

At the time of writing, the status of the Executive Regulations could not be confirmed on an official source; reports conflict. The practical approach for a GRC team is:

1. Record the PDPL in the register with the articles that apply now, and mark the items that depend on the Executive Regulations.
2. Design controls that would meet a strict reading (for example, a breach procedure that can notify within days, not weeks).
3. Make the Executive Regulations a named item in horizon scanning, because their publication starts the six-month regularisation clock.

## 6. PDPL and GDPR side by side

| Topic | GDPR | UAE PDPL |
|---|---|---|
| Instrument | EU regulation, applies from 25 May 2018 | Federal decree-law, in force 2 January 2022 |
| Regulator | A supervisory authority in each EU member state | UAE Data Office |
| Extraterritorial reach | Yes, Article 3(2) | Yes, Article 2(1)(c) |
| Major exclusions | Narrow (for example purely personal activity) | Broad: government entities and data, regulated health and banking data, some free zones |
| Basis for processing | Six lawful bases; consent is one of them | Consent is the default, with listed exceptions |
| Extra-protected data | Special categories (Article 9) | Sensitive personal data (Article 1) |
| Record of processing | Article 30 | Article 7(4) and 8 |
| Breach notification to the regulator | Within 72 hours where feasible (Article 33) | Within the period set by the Executive Regulations (Article 9) |
| DPO | Article 37 cases | Article 10 cases |
| Impact assessment | DPIA, Article 35 | Article 21 |
| Penalties | Article 83 maximums | Set by Cabinet decision (Article 26) |

If an organisation must meet both, design one common control for each theme (records, breach notification, impact assessment, DPO, transfers) that satisfies the stricter of the two.

## GCC case

Al Noor Health is a fictional hospital group in Abu Dhabi, licensed by the Department of Health. Its data protection office is building the obligations register and has listed three processing activities:

| Activity | Data |
|---|---|
| A. Electronic medical record | Diagnoses, test results and treatment notes for about 400,000 patients |
| B. Human resources system | Contracts, salaries, Emirates ID copies and sick-leave notes for 3,200 staff |
| C. "Healthy Living" newsletter | Names, email addresses and interests of 25,000 members of the public who signed up at health fairs |

A project manager says: "We are a hospital, so the PDPL doesn't apply to us at all."

1. Using Article 2(2), explain why the project manager's statement is too simple. For each activity, say whether the PDPL is likely to apply, may not apply, or needs counsel's view, and why.
2. The newsletter sign-up form has no wording about how the data will be used. Which PDPL articles does this raise, and what should be fixed?
3. Al Noor plans an AI tool that will score staff sick-leave patterns to predict resignations. Which PDPL obligations should the data protection office raise before the project starts?

## Knowledge check

1. Name three kinds of data or organisation that Article 2(2) of the PDPL excludes from its scope.

Answer: Any three of: government data; governmental entities that control or process personal data; data held by security and judicial authorities; personal use; health data that has its own legislation; banking and credit data that has its own legislation; free-zone companies with their own data protection legislation.

2. How long does a controller have to notify the UAE Data Office of a personal data breach under the PDPL?

Answer: The Decree-Law itself sets no number of hours. Article 9 says the period and requirements are set by the Executive Regulations, so the GRC team must check their status and design a procedure that can notify quickly.

3. What is the main difference between how the GDPR and the PDPL treat consent?

Answer: Under the GDPR, consent is one of six lawful bases. Under the PDPL, processing without consent is prohibited unless one of the listed exceptions in Article 4 applies.

## Key terms

- **Executive Regulations** — The detailed implementing rules for a UAE federal law, issued by the Cabinet, that set the procedures, time limits and thresholds the law leaves open.
- **Sensitive personal data** — The PDPL's term for personal data that directly or indirectly reveals a person's family, ethnic origin, political or philosophical opinions, religious beliefs, criminal record, biometric data, or health and physical, psychological, mental, genetic or sexual condition.
- **UAE Data Office** — The federal data regulator established by Federal Decree-Law No. (44) of 2021, which receives breach reports and complaints and enforces the PDPL; the official English text of the PDPL calls it "the Bureau".
- **UAE PDPL** — Federal Decree by Law No. (45) of 2021 Concerning the Protection of Personal Data, the UAE's federal data protection law, in force since 2 January 2022.

## Summary

- The UAE PDPL (Federal Decree by Law No. 45 of 2021) has been in force since 2 January 2022 and is enforced by the UAE Data Office.
- Its scope reaches controllers outside the UAE, but Article 2(2) excludes government entities and data, health and banking data with their own legislation, and some free zones, so it often applies only to part of an organisation's data.
- Processing needs consent unless an Article 4 exception applies; Article 5 sets processing controls close to the GDPR principles.
- Controllers keep records, secure data, report breaches, appoint a DPO and assess impact in defined cases, and control cross-border transfers; many details depend on the Executive Regulations.
- **Practical takeaway:** run a documented applicability assessment for each processing activity, and keep the Executive Regulations on your horizon-scanning list.

## References

- Federal Decree by Law No. (45) of 2021 Concerning the Protection of Personal Data, UAE Legislation portal: https://uaelegislation.gov.ae/en/legislations/1972
- Data protection laws, The Official Portal of the UAE Government (u.ae): https://u.ae/en/about-the-uae/digital-uae/data/data-protection-laws
- Regulation (EU) 2016/679 (General Data Protection Regulation), EUR-Lex: https://eur-lex.europa.eu/eli/reg/2016/679/oj
