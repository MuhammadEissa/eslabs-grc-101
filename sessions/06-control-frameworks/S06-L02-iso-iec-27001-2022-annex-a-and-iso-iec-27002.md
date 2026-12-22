# S06-L02 — ISO/IEC 27001:2022 Annex A and ISO/IEC 27002

## Overview

ISO/IEC 27001 is the information security standard most often named in GCC tenders, regulator questionnaires and board reports. Its Annex A is the control list that everyone refers to as "the 93 controls". This lesson explains how Annex A is structured, how it relates to ISO/IEC 27002, and where it fits in the ISO/IEC 27001 risk treatment process, which ends in the Statement of Applicability you will draft in the lab.

## Learning objectives

- **GRC101-S06-O2** Describe the structure of ISO/IEC 27001:2022 Annex A
- **GRC101-S06-O1** Classify controls by type and category
- **GRC101-S06-O6** Draft Statement of Applicability entries with justification

## 1. Two standards, two jobs

Session 01 introduced the **information security management system (ISMS)**: the policies, processes, people, roles and controls an organisation uses to manage information security risk, as specified by ISO/IEC 27001. Two standards work together:

| | ISO/IEC 27001:2022 | ISO/IEC 27002:2022 |
|---|---|---|
| What it is | Requirements for an ISMS | Guidance on a reference set of controls |
| Language | "Shall" (mandatory for conformity) | "Should" (recommended practice) |
| Can you be certified against it? | Yes, by a certification body | No; it is guidance |
| Controls | Annex A: a list of 93 controls, each with a short statement | The same 93 controls, each with a purpose, implementation guidance and attributes |

ISO/IEC 27001:2022 has two parts that behave very differently:

- **Clauses 4 to 10** set the management system requirements: context, leadership, planning (including risk assessment and risk treatment), support, operation, performance evaluation and improvement. They cannot be dropped. The standard says: "Excluding any of the requirements specified in Clauses 4 to 10 is not acceptable when an organization claims conformity to this document."
- **Annex A**, titled "Information security controls reference", is a reference list of controls. The organisation decides which Annex A controls it needs through risk treatment. A control can be excluded with a justification.

This difference is the most common source of confusion for beginners. "We are ISO 27001 compliant, so we have all 93 controls" is wrong in two ways. Certification is about the whole ISMS (clauses 4–10), and the organisation may justifiably exclude controls it does not need.

The current edition is **ISO/IEC 27001:2022**, with Amendment 1:2024 (climate action changes). The 2013 edition is withdrawn. ISO/IEC 27002:2022 replaced the 2013 edition of ISO/IEC 27002 at the same time.

## 2. The structure of Annex A: four themes, 93 controls

**Annex A (ISO/IEC 27001)** is the normative annex of ISO/IEC 27001:2022 that lists 93 information security controls, grouped into four themes, which organisations compare their own controls against. A **theme (ISO/IEC 27002)** is one of the four groups into which ISO/IEC 27002:2022 and ISO/IEC 27001:2022 Annex A arrange their controls: organizational, people, physical and technological.

| Theme | Numbering | Number of controls | What it covers | Examples |
|---|---|---|---|---|
| Organizational controls | 5.1–5.37 | 37 | Governance, policies, roles, assets, access rules, suppliers, incidents, continuity, legal and compliance | 5.1 Policies for information security; 5.15 Access control; 5.20 Addressing information security within supplier agreements; 5.24 Information security incident management planning and preparation |
| People controls | 6.1–6.8 | 8 | Before, during and after employment | 6.1 Screening; 6.3 Information security awareness, education and training; 6.5 Responsibilities after termination or change of employment |
| Physical controls | 7.1–7.14 | 14 | Sites, rooms, equipment and media | 7.1 Physical security perimeters; 7.2 Physical entry; 7.4 Physical security monitoring |
| Technological controls | 8.1–8.34 | 34 | Endpoints, identity and authentication, malware, vulnerabilities, logging, networks, cryptography, development | 8.2 Privileged access rights; 8.5 Secure authentication; 8.8 Management of technical vulnerabilities; 8.13 Information backup; 8.16 Monitoring activities |
| **Total** | | **93** | | |

How to read and write the references:

- The numbers are the same in ISO/IEC 27001 Annex A and ISO/IEC 27002 clauses 5–8. Annex A control 8.13 is ISO/IEC 27002 control 8.13.
- In documents, write "A.8.13" or "Annex A 8.13 Information backup". Always include the title the first time: numbers alone are easy to mistype and hard to review.
- Older documents use the withdrawn 2013 numbering (for example references beginning A.9 or A.12). These do not match the 2022 numbers. When you inherit an old SoA or control mapping, re-map it; do not just relabel it.

### Themes are not departments

The theme tells you what a control is about, not who owns it. Control 5.20 (supplier agreements) sits in the organizational theme, but at Gulf Meridian Bank it is operated by Procurement with input from Legal and the CISO's team. Control 8.13 (backup) is technological, but the decision about how often to back up each system comes from the business owner's recovery requirements. Assign owners by role, as in Session 01, not by theme.

## 3. Inside a control: what ISO/IEC 27002 adds

Annex A gives each control a number, a title and a short control statement. ISO/IEC 27002:2022 expands each one into a fuller entry: the control itself, its **purpose** (why it exists), **guidance** on implementing it, and **attributes**.

Lesson S06-L01 introduced attributes. The 2022 edition describes its controls "using a simple taxonomy and associated attributes". One attribute is control type, with the values preventive, detective and corrective. Others include views such as operational capabilities and security domains. Attributes are optional. They exist so that you can filter the 93 controls in different ways, for example "show me all detective controls", and they are useful when building a control library.

Two habits help when you work with ISO/IEC 27002:

- **Read the purpose before the guidance.** The purpose tells you what risk the control is meant to address. If your organisation meets that purpose another way, that may be acceptable.
- **The guidance is not a checklist.** It uses "should" and is written for organisations of all types and sizes. The introduction is clear that not all of the controls and guidance can apply to every organisation.

## 4. Where Annex A sits in the ISMS risk process

Annex A is not a starting point that you copy. It is a cross-check inside the risk treatment process. In outline, ISO/IEC 27001:2022 expects the organisation to:

1. **Assess risk** (clause 6.1.2): identify information security risks, analyse them and evaluate them against risk criteria.
2. **Choose treatment options** (clause 6.1.3) for each risk, such as modify, avoid, share or retain, as covered in Sessions 04 and 05.
3. **Determine the controls** needed to implement the chosen treatment. They can come from any source: ISO/IEC 27002, the CIS Controls, a regulator's standard, or the organisation's own design. ISO/IEC 27002 says the organisation "can design controls as required or identify them from any source".
4. **Compare the controls with Annex A** to check that no necessary control has been overlooked.
5. **Produce a Statement of Applicability** that records the necessary controls and why they are included, whether they are implemented, and why any Annex A controls are excluded.
6. **Write a risk treatment plan** and obtain the risk owners' approval of the plan and their acceptance of the residual risks.

A **Statement of Applicability (SoA)** is the ISO/IEC 27001 document that lists, for every Annex A control, whether it is applicable, the justification for including or excluding it, and whether it is implemented, together with any other controls the organisation has found necessary. Clause 6.1.3 d) sets out what it must contain. You will draft entries in the lab, and Lesson S06-L05 shows how to write them.

Why does an auditor care so much about the SoA? Because it is the bridge between the risk assessment and the controls. A certification auditor typically picks an applicable control in the SoA, asks which risks it treats, and then asks for evidence that it operates. An excluded control is checked the other way: is the justification true?

## GCC case

The Emirates Digital Services Authority (EDSA), a fictional UAE government entity, runs citizen-facing digital services. Its new ISMS manager prepares a first draft of the SoA and shows it to the steering committee:

- All 37 organizational controls: "Applicable, implemented."
- All 8 people controls: "Not applicable. HR is provided by the shared government HR service, so people controls are not our responsibility."
- Physical controls: "Not applicable. All systems are hosted by a government cloud provider."
- Technological controls 8.25–8.31 (development): "Applicable" with no justification, because "they are in Annex A".

Questions:

1. What is wrong with excluding all people controls because HR is a shared service? Which controls would you expect EDSA still to need, and who should operate them?
2. Is it reasonable to exclude every physical control because the systems are in a provider's cloud? Think about EDSA's own offices, laptops and paper records.
3. What is missing from the entries for 8.25–8.31, and why will an auditor challenge "Applicable, implemented" for all 37 organizational controls in a first-year ISMS?

## Knowledge check

1. How many controls does ISO/IEC 27001:2022 Annex A list, and in how many themes?

Answer: 93 controls in four themes: organizational (37), people (8), physical (14) and technological (34).

2. Can an organisation certified to ISO/IEC 27001:2022 decide not to apply clause 9.2 (internal audit)? Can it decide not to apply Annex A control 8.28 (secure coding)?

Answer: It cannot exclude clause 9.2: requirements in clauses 4 to 10 cannot be excluded when claiming conformity. It can exclude Annex A 8.28 if its risk treatment shows the control is not necessary (for example, no software is developed in scope), with the justification recorded in the SoA.

3. A colleague's spreadsheet maps a control to "A.9.2.3". What should you do?

Answer: Treat it as a reference to the withdrawn 2013 edition. Re-map the control to the ISO/IEC 27001:2022 Annex A control that fits (for example 8.2 Privileged access rights), and check the title, because the 2013 and 2022 numbers do not correspond.

## Key terms

- **Annex A (ISO/IEC 27001)** — The normative annex of ISO/IEC 27001:2022 that lists 93 information security controls, grouped into four themes, which organisations compare their own controls against.
- **Control attribute** — A label that ISO/IEC 27002:2022 attaches to each control, such as its control type, so that controls can be sorted and viewed in different ways.
- **Information security management system (ISMS)** — The policies, processes, people, roles and controls an organisation uses to manage information security risk, as specified by ISO/IEC 27001.
- **ISO/IEC 27002** — The ISO/IEC standard that gives guidance on a reference set of information security controls; its 2022 edition contains the same 93 controls listed in ISO/IEC 27001:2022 Annex A.
- **Statement of Applicability (SoA)** — The ISO/IEC 27001 document that lists, for every Annex A control, whether it is applicable, the justification for including or excluding it, and whether it is implemented, together with any other controls the organisation has found necessary.
- **Theme (ISO/IEC 27002)** — One of the four groups into which ISO/IEC 27002:2022 and ISO/IEC 27001:2022 Annex A arrange their controls: organizational, people, physical and technological.

## Summary

- ISO/IEC 27001:2022 sets ISMS requirements (clauses 4–10, which cannot be excluded). Annex A is a reference list of 93 controls; ISO/IEC 27002:2022 gives guidance on the same controls.
- Annex A has four themes: organizational 5.1–5.37 (37), people 6.1–6.8 (8), physical 7.1–7.14 (14) and technological 8.1–8.34 (34).
- Controls are chosen through risk treatment, from any source, then compared with Annex A. The result is recorded in the Statement of Applicability.
- Themes describe what a control is about, not who owns it; older A.9-style numbers come from the withdrawn 2013 edition.
- **Practical takeaway:** never start an ISMS by copying all 93 controls. Start from the risks, choose controls, then use Annex A as a checklist of what you might have missed.

## References

- ISO/IEC 27001:2022 *Information security, cybersecurity and privacy protection — Information security management systems — Requirements*, with Amd 1:2024, ISO/IEC: https://www.iso.org/standard/27001
- ISO/IEC 27002:2022 *Information security, cybersecurity and privacy protection — Information security controls*, ISO/IEC: https://www.iso.org/standard/75652.html
- ISO Online Browsing Platform (preview of ISO/IEC 27002:2022, foreword, introduction and terms), ISO: https://www.iso.org/obp/ui/en/#iso:std:iso-iec:27002:ed-3:v2:en
