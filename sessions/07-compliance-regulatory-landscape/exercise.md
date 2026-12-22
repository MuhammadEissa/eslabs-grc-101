# Exercise 07 — Applicability triage and obligation map

## Objectives

By the end of this exercise you will be able to:

- **GRC101-S07-O4** Build a cross-framework obligation map for a sample organisation.
- **GRC101-S07-O5** Distinguish a legal obligation from a voluntary framework, and record how each instrument binds the organisation.
- **GRC101-S07-O3** Identify which GCC sector rules apply to a health sector organisation, and why.

Time: about 45 minutes in class (35 minutes of work and 10 minutes of discussion), or about 1 hour on your own.

## Scenario

Al Noor Health is a fictional private hospital group in Abu Dhabi. Its board's audit committee has asked for "one page that shows every rule we must follow, and how we meet it". The Head of Data Protection has asked you, a GRC analyst in the compliance function, to prepare the first draft.

Everything you need about the organisation is in `S07-al-noor-profile.txt`: its hospitals, the data it holds, how it takes card payments, its contract with a Saudi government hospital, its voluntary certifications and an extract from its control library. Use only the facts in the profile and what Lessons S07-L01 to S07-L06 teach about each instrument. Where applicability depends on a legal question, say so; your draft will go to legal counsel before it goes to the committee.

This exercise is a training activity, not legal advice.

## Instructions

### Part A: Applicability triage (about 15 minutes)

1. Download `S07-al-noor-profile.txt` and `S07-applicability-triage.csv` from this lesson's resources.
2. For each instrument I01–I10, fill in:
   - **obligation_type**: Law / Regulation / Regulator's standard / Contract / Voluntary framework.
   - **binding_mechanism**: how it binds Al Noor Health, in a few words (for example "DoH regulatory requirement", "acquiring agreement with Gulf Meridian Bank", "board decision to certify"). Write "Does not bind" where it does not apply.
   - **applicability**: Yes / Partly / No / Confirm with counsel.
   - **reason**: one sentence that uses a fact from the profile and, where the lesson gave one, the scope article or wording.
3. If an instrument applies only to some of Al Noor's data or activities, use **Partly** and name which.
4. If an instrument reaches Al Noor only through a contract, record it as **Contract** even if it is a law for the other party.

### Part B: Obligation map (about 20 minutes)

1. Download `S07-obligation-map-template.csv`. It has five compliance themes, M1–M5.
2. For each theme, using only the instruments you marked Yes, Partly or Confirm with counsel in Part A:
   - **instruments_that_impose_it**: list the instruments and, where the lesson gave one, the article, control or domain.
   - **key_requirement_as_taught**: the requirement as the lessons describe it, including any time limit. Where the lessons did not give the detail, write "check source".
   - **common_control_id**: the Al Noor control from the profile's control library that should meet the theme.
   - **control_owner** and **evidence**: who owns it and what evidence would show it operates.
   - **notes_or_check_source**: the strictest requirement the control must be designed to, and anything that needs checking.
3. Do not add requirement detail from memory. "Check source" is a correct answer when the lessons did not give the detail.

### Discussion questions

1. For theme M1, which requirement that you could confirm from the lessons sets the tightest clock? What would you do about the rows you marked "check source" before the committee meeting?
2. Choose one instrument you marked **Confirm with counsel**. Write the question you would send to legal counsel in two or three sentences: the facts, then the question.
3. A committee member asks: "Why are ISO/IEC 27001 and NIST CSF in this map if nobody forces us to follow them?" Answer in no more than three sentences.

### Worksheet

| ID | Obligation type | Binding mechanism | Applicability | Reason (one sentence) |
|---|---|---|---|---|
| I01 | | | | |
| I02 | | | | |
| I03 | | | | |
| I04 | | | | |
| I05 | | | | |
| I06 | | | | |
| I07 | | | | |
| I08 | | | | |
| I09 | | | | |
| I10 | | | | |

| Theme | Instruments that impose it | Key requirement as taught | Common control | Owner | Evidence | Notes or check source |
|---|---|---|---|---|---|---|
| M1 Breach and incident notification | | | | | | |
| M2 Supplier and processor security | | | | | | |
| M3 Records of processing | | | | | | |
| M4 Impact assessment | | | | | | |
| M5 Data protection officer | | | | | | |

## Deliverable checklist

Submit everything as text in the **Exercise 07 deliverable** practical.

- All ten instruments given an obligation type, a binding mechanism, an applicability decision and a one-sentence reason.
- Every "Partly" names the data or activity in scope; every "Confirm with counsel" names the fact that makes it uncertain.
- All five themes mapped to instruments, a key requirement or "check source", one common control from the profile, an owner and evidence.
- The strictest requirement noted for theme M1.
- All three discussion questions answered in two to five sentences each.
- No real organisations, employers or internal documents used, and no requirement detail added that the lessons did not teach.

## References

- Lessons S07-L01 (Legal obligations and voluntary frameworks), S07-L02 (The compliance programme lifecycle), S07-L03 (GDPR at foundation level), S07-L04 (The UAE PDPL), S07-L05 (GCC sector rules) and S07-L06 (Building a cross-framework obligation map) in this session.
- Abu Dhabi Healthcare Information and Cyber Security Standard (ADHICS), Version 2, May 2024, Department of Health – Abu Dhabi: https://www.doh.gov.ae/-/media/78A323607B4C4ACAA58D0C9ACCFB3D59.ashx
- Federal Decree by Law No. (45) of 2021 Concerning the Protection of Personal Data, UAE Legislation portal: https://uaelegislation.gov.ae/en/legislations/1972
- Regulation (EU) 2016/679 (General Data Protection Regulation), EUR-Lex: https://eur-lex.europa.eu/eli/reg/2016/679/oj
- PCI DSS (overview and applicability), PCI Security Standards Council: https://www.pcisecuritystandards.org/standards/pci-dss/
- Essential Cybersecurity Controls (ECC-2:2024), National Cybersecurity Authority (Saudi Arabia): https://nca.gov.sa/en/regulatory-documents/controls-list/ecc
- UAE Information Assurance Standard, Version 2.1, November 2025, UAE Cyber Security Council: https://csc.gov.ae/en/w/uae-information-assurance-standard
