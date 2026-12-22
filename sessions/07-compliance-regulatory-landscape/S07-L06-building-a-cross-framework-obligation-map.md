# S07-L06 — Building a cross-framework obligation map

## Overview

An organisation in the Gulf can easily face a data protection law, two or three sector regulations, a card industry contract and a voluntary certification at the same time. If each one gets its own project, its own controls and its own evidence, the result is duplicated work and gaps where they disagree. This lesson shows how to build a cross-framework obligation map: one table that links every applicable obligation to the organisation's own common controls. The session exercise asks you to build one.

## Learning objectives

- **GRC101-S07-O4** Build a cross-framework obligation map for a sample organisation
- **GRC101-S07-O5** Distinguish a legal obligation from a voluntary framework

## 1. What an obligation map is

A **cross-framework obligation map** is a table that links each applicable obligation, across laws, regulations, contracts and voluntary frameworks, to the organisation's common controls that meet it, with an owner and the evidence for each. It is often just called an obligation map.

It connects three records you already know:

- the **compliance obligations register** (Session 01): which instruments apply and what they require;
- the **control library** (Session 01): the organisation's own controls, owners and evidence;
- **control mapping** (Session 06): how the organisation's controls relate to framework items such as ISO/IEC 27001 Annex A or NIST CSF 2.0.

The map is many-to-many. One obligation may need several controls, and one control usually serves several obligations. That second direction is the reason to build the map: it shows where one well-designed common control can satisfy a law, a regulation and a contract at once, and where a single control failure would breach several obligations together.

## 2. Five steps to build the map

The steps below are the course method. They follow the compliance programme lifecycle from Lesson S07-L02, applied to one organisation at one point in time.

1. **Profile the organisation.** Record the facts that decide applicability: sector and licences, locations and branches, data held (personal, health, card, government), customers and where they are, major suppliers and contracts, certifications held.
2. **List the candidate instruments and decide applicability.** For each law, regulation, contract and framework that might apply, record its type and binding mechanism (Lesson S07-L01) and an applicability decision: **Yes**, **Partly** (to some activities or data only), **No**, or **Confirm with counsel**. Write the reason, citing the scope article where you have read it.
3. **Break applicable instruments into obligation themes.** A **compliance theme** is a group of related obligations from different instruments that can be met by the same controls, such as breach notification, third-party contracts, records of processing or impact assessment. Themes keep the map readable.
4. **Map each theme to common controls.** For each theme, list which instruments impose it and at what level (for example "within 72 hours where feasible"), then name the common control, its owner and the evidence it produces.
5. **Set the design target and maintain the map.** Where instruments differ, design the common control to meet the strictest requirement, and note any instrument-specific steps that remain, such as a different regulator or form. Review the map when an instrument, the organisation or a contract changes.

Do not map requirement detail you have not read. If a cell needs a figure from a document you do not have, write "check source" and log it, rather than filling it from memory.

## 3. Worked example: Gulf Meridian Bank, breach and incident notification

Gulf Meridian Bank is a fictional UAE bank with a branch in Paris (Lesson S07-L03), card issuing, and outsourced core banking. Its applicability step concluded:

| Instrument | Type | Applicability | Reason |
|---|---|---|---|
| CBUAE Operational Risk Management Regulation, C 1/2026 | Regulation | Yes | The bank is a licensed financial institution |
| CBUAE Consumer Protection Regulation, C 8/2020 | Regulation | Yes | The bank is a licensed financial institution |
| CBUAE Outsourcing Regulation for Banks, C 14/2021 | Regulation | Yes | The bank is a bank operating in the UAE |
| GDPR | Law (EU) | Partly | The Paris branch's processing (Article 3(1)); counsel confirmed |
| UAE PDPL | Law | Partly; confirm with counsel | Banking and credit data with its own legislation excluded (Article 2(2)(f)); other personal data needs a decision |
| PCI DSS v4.0.1 | Contract | Yes | Card scheme agreements as issuer |
| ISO/IEC 27001:2022 | Voluntary, adopted | Yes, for the certified scope | Board decision to certify; certification body audits |

For the theme **incident and breach notification**, the map row looks like this:

| Instrument | What it requires (as read) | Common control | Owner | Evidence |
|---|---|---|---|---|
| CBUAE ORM C 1/2026, Art 15.2–15.3 | Notify the CBUAE within 4 hours of events significantly affecting critical operations; summary within 24 hours; within 72 hours of any high-risk incident | GMB-IR-01 Incident classification and regulatory notification procedure | Chief Operating Officer | Incident register; notification log with timestamps; annual rehearsal report |
| CBUAE Consumer Protection C 8/2020, Art 6.1.2.4 | Notify the CBUAE of significant consumer data breaches; notify consumers without undue delay where a breach may pose a risk to them | GMB-IR-01 | Chief Operating Officer | As above, plus customer notification records |
| GDPR Art 33–34 (Paris branch) | Notify the supervisory authority without undue delay and, where feasible, within 72 hours of awareness; tell data subjects if high risk | GMB-IR-01, with an EU notification step | Data protection officer | Breach log (Art 33(5)); notification copies |
| CBUAE Outsourcing C 14/2021, Art 5.8 | Contracts require providers to notify the bank of data breaches without undue delay | GMB-TP-03 Supplier contract security clauses | Head of Procurement | Contract clause checklist for each material outsourcing |
| PCI DSS v4.0.1 and card scheme agreements | Card data incident reporting as set by the card schemes and agreements | GMB-IR-01, card-incident step | CISO | Check source: scheme rules and agreement clauses |
| ISO/IEC 27001:2022 Annex A 5.24 and 5.26 (voluntary, certified) | Incident management planning and preparation; response to incidents | GMB-IR-01 | CISO | Certification audit results |

What the map shows:

- **One procedure, many clocks.** GMB-IR-01 must classify every incident fast enough to meet the **strictest** clock, the CBUAE's 4 hours, and then follow each instrument's next step.
- **Different owners for different parts.** The COO owns regulatory notification to the CBUAE, the DPO owns the EU notification, procurement owns the supplier clause.
- **A gap.** The PCI DSS row says "check source": nobody has read the scheme rules. That becomes an action, not a guess.
- **Legal versus voluntary is visible.** The ISO/IEC 27001 row supports the same control but carries different consequences if it fails (certificate, not sanctions).

## 4. Handling uncertainty and voluntary frameworks

**"Confirm with counsel" is a valid answer.** Where applicability turns on a legal question, such as whether a free-zone entity has its own data protection law or whether a type of data falls under a PDPL exclusion, record the facts, mark the row "Confirm with counsel", and give it an owner and a date. Do not leave it blank and do not guess.

**Voluntary frameworks belong in the map, labelled as voluntary.** Include ISO/IEC 27001, NIST CSF 2.0 or CIS Controls where the organisation has adopted them, because they share controls with the legal obligations and the same evidence often serves both. Label them so that readers can see the difference (Lesson S07-L01).

**Record versions and dates.** "CBUAE ORM C 1/2026, effective 14 September 2026" ages well; "CBUAE operational risk rules" does not.

## 5. Common mistakes

- **Mapping instruments that do not apply.** A map that lists every law in the region looks thorough but hides the real obligations. Run applicability first.
- **One control per instrument.** Three separate breach procedures for three regulators will contradict each other on the day they are needed.
- **Mapping to frameworks instead of your own controls.** The map's right-hand side must be the organisation's control IDs, owners and evidence, not another framework's clause numbers.
- **Forgetting contracts.** Card scheme agreements, supplier contracts and customer contracts are often the source of the tightest deadlines.
- **Copying detail you have not read.** Quote or cite only what you have checked in the official text.
- **No owner.** An unowned row is an obligation nobody will meet.

## GCC case

The Emirates Digital Services Authority (EDSA) is a fictional federal authority. Its compliance analyst has drafted part of an obligation map for the theme **third-party security**:

| Instrument | Type | Applicability | Common control | Owner |
|---|---|---|---|---|
| UAE Information Assurance Standard v2.1, T6 Third-Party Security | National standard | Yes | EDSA-TP-01 Supplier security requirements and review | Head of Procurement |
| UAE PDPL, Article 7(5) processors with sufficient guarantees | Law | Yes | EDSA-TP-01 | Head of Procurement |
| ISO/IEC 27001:2022 Annex A 5.19–5.20 | Voluntary, certified | Yes, for the certified scope | EDSA-TP-01 | Head of Procurement |
| PCI DSS v4.0.1 | Contract | Yes | EDSA-TP-02 Payment provider oversight | Head of Finance |

1. Which row has an applicability decision that is probably wrong, and why? (Hint: Lesson S07-L04, Article 2(2).)
2. Which rows are legal obligations, which contractual and which voluntary?
3. EDSA-TP-01 serves three rows. What is the advantage, and what is the risk if EDSA-TP-01 fails a test?

## Knowledge check

1. What is a compliance theme, and why does an obligation map use them?

Answer: A group of related obligations from different instruments that can be met by the same controls, such as breach notification. Themes keep the map readable and make it easy to design one common control per theme.

2. When instruments set different deadlines for the same kind of event, what should the common control be designed to meet?

Answer: The strictest requirement, with any instrument-specific steps, such as a different regulator or form, added as extra steps.

3. A row's applicability depends on whether a type of data falls under a legal exclusion. What should the analyst write?

Answer: "Confirm with counsel", with the facts, an owner and a target date. The analyst should not guess or leave the row blank.

## Key terms

- **Compliance theme** — A group of related obligations from different instruments that can be met by the same controls, such as breach notification, third-party contracts or records of processing.
- **Control mapping** — A documented link between a control in one set, such as an organisation's control library, and the related controls or outcomes in other frameworks, with a note of how closely they match; also called a crosswalk.
- **Cross-framework obligation map** — A table that links each applicable obligation, across laws, regulations, contracts and voluntary frameworks, to the organisation's common controls that meet it, with an owner and the evidence for each.
- **Common control** — A single control in the organisation's control library designed to meet requirements from several obligations or frameworks at once.

## Summary

- An obligation map links applicable obligations from laws, regulations, contracts and voluntary frameworks to the organisation's own common controls, owners and evidence.
- Build it in five steps: profile, applicability, themes, map to common controls, design to the strictest requirement and maintain.
- "Partly" and "Confirm with counsel" are legitimate applicability answers; record the reason and an owner.
- Label voluntary frameworks as voluntary, record versions and dates, and never fill cells from memory.
- **Practical takeaway:** start your map with one theme that has hard deadlines, such as incident and breach notification, and make sure one procedure meets the strictest clock.

## References

- Operational Risk Management Regulation, C 1/2026, CBUAE Rulebook: https://rulebook.centralbank.ae/en/rulebook/operational-risk-management-regulation
- Consumer Protection Regulation, C 8/2020, CBUAE Rulebook: https://rulebook.centralbank.ae/en/rulebook/consumer-protection-regulation
- Outsourcing Regulation for Banks, C 14/2021, CBUAE Rulebook: https://rulebook.centralbank.ae/en/rulebook/outsourcing-regulation-banks
- Regulation (EU) 2016/679 (General Data Protection Regulation), EUR-Lex: https://eur-lex.europa.eu/eli/reg/2016/679/oj
- Federal Decree by Law No. (45) of 2021 Concerning the Protection of Personal Data, UAE Legislation portal: https://uaelegislation.gov.ae/en/legislations/1972
- UAE Information Assurance Standard, Version 2.1, November 2025, UAE Cyber Security Council: https://csc.gov.ae/en/w/uae-information-assurance-standard
- ISO 37301:2021 *Compliance management systems — Requirements with guidance for use*, ISO: https://www.iso.org/standard/75080.html
