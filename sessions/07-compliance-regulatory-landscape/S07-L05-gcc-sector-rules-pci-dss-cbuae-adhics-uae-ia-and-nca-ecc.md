# S07-L05 — GCC sector rules: PCI DSS, CBUAE, ADHICS, UAE IA and NCA ECC

## Overview

Data protection law is only part of the picture. Banks, hospitals, government bodies and anyone who takes card payments in the Gulf also face sector rules, set by regulators or by industry. This lesson introduces five you will meet in GCC GRC work. For each one you learn what it is, who it applies to, what it broadly requires, and how it is enforced. You do not need requirement-level detail at this stage, but you do need to recognise each rule and know where to find it.

## Learning objectives

- **GRC101-S07-O3** Identify GCC sector rules: PCI DSS, CBUAE, ADHICS, UAE IA Regulation, NCA ECC
- **GRC101-S07-O5** Distinguish a legal obligation from a voluntary framework

## 1. Reading a sector rule in five questions

Use the same five questions for every rule, and record the answers in the obligations register:

1. **What is it?** Full title, version and date.
2. **Who issued it?** And under what power: a law, a regulator's mandate or an industry agreement (Lesson S07-L01).
3. **Who does it apply to?** Its stated scope, and any categories or tiers.
4. **What does it broadly require?** Its main areas or domains, not every requirement.
5. **How is it enforced?** Regulatory supervision and sanctions, contract terms, or assessment and certification.

The table at the end of this lesson puts the five rules side by side using these questions.

## 2. PCI DSS v4.0.1 (card payments)

**What it is.** The **Payment Card Industry Data Security Standard (PCI DSS)** is the card industry's security standard for protecting payment account data, published by the PCI Security Standards Council. The current version is v4.0.1, published in June 2024. It added no new requirements; it clarified v4.0, which was retired on 31 December 2024. Requirements that v4.0 had marked as future-dated became effective on 31 March 2025.

**Who it applies to.** In the Council's words, "Entities that store, process, or transmit cardholder data (CHD) and/or sensitive authentication data (SAD) or could impact the security of the cardholder data environment (CDE)", including merchants, processors, acquirers, issuers and service providers. The **cardholder data environment (CDE)** is the people, processes and technology that store, process or transmit card data, together with the systems that could affect their security. Reducing the size of the CDE, for example by segmenting networks or using a payment provider's hosted page, reduces how much of the organisation PCI DSS reaches.

**What it broadly requires.** In the Council's words, PCI DSS "provides a baseline of technical and operational requirements designed to protect payment account data". The requirements are grouped under a small number of goals; read the standard itself for its structure and detail.

**How it is enforced.** By contract, not by law. The Council says that whether an entity must comply or validate compliance "is at the discretion of organizations that manage compliance programs, such as a payment brand, acquirer, or other entity". A UAE hospital pharmacy that accepts cards meets PCI DSS because its merchant agreement requires it; Gulf Meridian Bank meets it as a card issuer under its agreements with the card schemes.

## 3. CBUAE regulations (UAE banks and financial institutions)

**What it is.** The Central Bank of the UAE (CBUAE) regulates banks and other financial institutions. It issues regulations and accompanying standards, published in the CBUAE Rulebook, which shows each instrument's number, effective date and status (in force or repealed). The 2026 Operational Risk Management Regulation, for example, is issued under Federal Decree-Law No. (6) of 2025 regarding the Central Bank. A **licensed financial institution (LFI)** is a bank or other financial firm licensed and supervised by the CBUAE; many CBUAE regulations use this term to define their scope.

Three CBUAE regulations matter most for this course:

| Regulation | Number and effective date | Applies to | What it broadly requires |
|---|---|---|---|
| Outsourcing Regulation for Banks (with Standards) | C 14/2021, effective 15 July 2021 | "all Banks operating in the UAE" | Banks stay "fully responsible for the risks arising from any process or activity they outsource"; a board-approved materiality policy; an outsourcing register (a record of the bank's outsourcing arrangements with key details such as the service, provider, criticality, location and contract dates; Session 08); data protection terms and CBUAE access rights in contracts; customer confidential data kept in the UAE unless approved; prior non-objection from the CBUAE before outsourcing a material activity |
| Consumer Protection Regulation (with Standards) | C 8/2020, effective 25 December 2020 | Licensed financial institutions | Fair treatment of consumers; Article 6 on protection of consumer data and assets, including a data management and protection function and notifying the CBUAE of significant consumer data breaches |
| Operational Risk Management Regulation | C 1/2026, effective 14 September 2026 | "all Licensed Financial Institutions that are juridical persons" | An operational risk and operational resilience framework, including ICT and cybersecurity management, incident management, business continuity and third-party risk management (managing the risks that come from using suppliers and other third parties; Session 08 covers both); notifying the CBUAE within 4 hours of events significantly affecting critical operations, a summary within 24 hours, and within 72 hours of any high-risk incident |

The 2026 regulation replaces the 2018 Operational Risk Regulation (Circular 163/2018), which the Rulebook now shows as repealed. This is an example of why horizon scanning matters (Lesson S07-L02).

**How it is enforced.** These are legal obligations. The regulations provide for supervisory action and administrative and financial sanctions, which can include fines and action against senior management or board members.

## 4. ADHICS V2 (Abu Dhabi health sector)

**What it is.** The **Abu Dhabi Healthcare Information and Cyber Security Standard (ADHICS)** is the Department of Health – Abu Dhabi's mandatory information and cyber security standard for entities in the emirate's health sector. Version 2 (reference DOH/SD/ICSO/ADHICS/V2/2024) was published in May 2024 and took effect in August 2024. It replaced ADHICS V0.9 (2019) and two earlier DoH standards on medical device security and patient data privacy.

**Who it applies to.** "Any entity Including but not limited to, Healthcare Facility, Payer, Healthcare Technology and Service Provider in the Emirate of Abu Dhabi that generate, access, store, use, process and/or transmit health information."

**What it broadly requires.** Section A sets governance and programme requirements, including a compliance register of applicable laws and circulars and an annual audit programme. Section B sets controls in 11 domains:

| | | |
|---|---|---|
| 1 Human Resource Security | 5 Communications and Operations Management | 9 Information Systems Acquisition, Development, and Maintenance |
| 2 Asset Management | 6 Data Privacy and Protection | 10 Information Security Incident Management |
| 3 Physical and Environmental Security | 7 Cloud Security | 11 Information Systems Continuity Management |
| 4 Access Control | 8 Third Party Security | |

Controls are graded **Basic** (always applicable), **Transitional** and **Advanced**, with the applicable grade depending on the type and size of entity, for example hospital bed capacity. A separate **Service Provider** category applies to healthcare technology and service providers such as EMR, medical device and app providers.

**How it is enforced.** By the health sector regulator. Entities submit compliance status to DoH as part of periodic compliance reporting. For an Abu Dhabi hospital group such as Al Noor Health, ADHICS is a mandatory requirement of its health sector regulator: a legal obligation. For a software company that sells an EMR to Al Noor, the Service Provider controls apply because the standard names such providers, and Al Noor will also put them in the contract.

## 5. National control standards: UAE Information Assurance and NCA ECC

The last two rules are national control sets for government bodies and critical infrastructure: one in the UAE, one in Saudi Arabia.

### UAE Information Assurance: the Regulation v1.1 and the Standard v2.1

**What it is.** The **UAE IA Regulation** v1.1 (March 2020) was developed by the Telecommunications Regulatory Authority, now the Telecommunications and Digital Government Regulatory Authority (TDRA), "to provide requirements to raise the minimum level of protection of information assets and supporting systems across all entities in the UAE". It provides management and technical information security controls, a risk-based approach and phased implementation.

The UAE Cyber Security Council has since revised it. The **UAE Information Assurance Standard**, Version 2.1, November 2025, is the Council's national control standard for government entities and critical information infrastructure. Its foreword says: "We have revised the UAE IA standard". It is organised into six management control families (M1 Strategy and Planning to M6 Performance Evaluation and Improvement, including M5 Compliance) and nine technical families (T1 Information Asset Management to T9 Information Systems Continuity Management). Which version an organisation is assessed against is a question to confirm with its regulator or sector lead; the course refers to both.

**Who it applies to.** The Standard v2.1 applies to "Ministries & Federal Authorities and Non-Government Critical Information Infrastructure (CII) Entities". **Critical information infrastructure (CII)** is the information and communication systems whose disruption would seriously affect national security, the economy, public health or safety, as designated by the national authorities. Where an emirate runs its own CII protection programme, the emirate's lead body handles applicability, enforcement and monitoring for emirate entities.

**What it broadly requires.** Controls are either "Always Applicable" or applicable based on the entity's risk assessment; any exclusion of a risk-based control must be justified and the risk accepted by accountable people. Controls carry priorities from P1 to P4 to phase implementation.

**How it is enforced.** For entities in scope, by the national or emirate authority through compliance assessment. The UAE IA controls are also used as a reference by other regulators: ADHICS V2's control summary maps its controls to UAE IA Regulation references, and the CBUAE Outsourcing Regulation refers to "nationally recognised information assurance standards in the UAE" in outsourcing contracts.

### NCA ECC-2:2024 (Saudi Arabia)

**What it is.** The **Essential Cybersecurity Controls (ECC)** are Saudi Arabia's National Cybersecurity Authority's minimum cybersecurity controls for national entities. The current version, ECC-2:2024, updated ECC-1:2018. It consists of 4 main domains, 28 subdomains, 108 main controls and 92 subcontrols. The four main domains are:

1. Cybersecurity Governance
2. Cybersecurity Defense
3. Cybersecurity Resilience
4. Third-Party and Cloud Computing Cybersecurity

The 2018 edition's fifth domain, on industrial control systems, was removed and moved to the NCA's separate operational technology controls.

**Who it applies to.** "Government agencies in the Kingdom of Saudi Arabia (including ministries, authorities, establishments and others) and their affiliated companies and entities (inside and outside the kingdom), as well as all private sector entities owning, operating, or hosting Critical National Infrastructures (CNIs)". The NCA "strongly encourages" other entities to use them.

**What it broadly requires.** The four domains above, covering strategy, policies, roles, risk management, compliance and audit; asset, identity, network, data and cryptography controls, backup, vulnerability management, logging, incident and threat management, and physical and web application security; the cybersecurity aspects of business continuity; and third-party and cloud security.

**How it is enforced.** Entities in scope must comply under the NCA's statute; the NCA evaluates compliance through self-assessment, compliance tool reports and field audits. A supplier to a Saudi government agency usually meets ECC requirements through its contract: subdomain 4-1 requires covered entities to obligate third parties to apply their cybersecurity requirements, and requires that managed-service monitoring centres using remote access are fully located in the Kingdom.

## 6. The five rules side by side

| Rule | Issued by | Applies to | Binding mechanism |
|---|---|---|---|
| PCI DSS v4.0.1 | PCI Security Standards Council (industry body) | Anyone who stores, processes or transmits card data, or can affect its security | Contract with card schemes or acquirer |
| CBUAE regulations | Central Bank of the UAE | UAE banks and licensed financial institutions (scope varies by regulation) | Law and regulation |
| ADHICS V2 | Department of Health – Abu Dhabi | Health sector entities and healthcare technology providers in Abu Dhabi | Health regulator's mandatory standard; also contract terms for suppliers |
| UAE IA Regulation v1.1 / Standard v2.1 | TDRA (v1.1); UAE Cyber Security Council (v2.1) | Federal entities and designated CII (emirate programmes for emirate entities) | National regulation or standard for entities in scope; used as a reference by other regulators |
| NCA ECC-2:2024 | National Cybersecurity Authority, Saudi Arabia | Saudi government agencies and affiliates; private owners and operators of CNI | Law for entities in scope; contract for their third parties |

Two patterns from Lesson S07-L01 appear again. First, the same rule can be a legal obligation for one organisation and a contractual one for another. Second, a rule that does not apply to you can still be a useful reference: many organisations outside the ECC's scope use it as a benchmark.

## GCC case

Gulf Meridian Bank plans to move its customer-complaints system to a software-as-a-service provider whose data centre is in Ireland. The system will hold customer names, account numbers, complaint details and, in some complaints, full card numbers typed in by customers. The project sponsor wants to sign next month and says: "It's only complaints, not core banking, so there's nothing to approve."

1. Which CBUAE regulations from this lesson are engaged by this plan? For each, name one point the compliance function should check.
2. Why is PCI DSS relevant, and what design change could reduce how much of the new system it reaches?
3. Is any of the obligations you identified voluntary? Explain using the binding mechanism of each.

## Knowledge check

1. Who enforces PCI DSS compliance, and how?

Answer: Not the PCI Security Standards Council and not a government. Payment brands, acquirers and similar organisations that run compliance programmes require it through their contracts, so it is enforced by contract.

2. An Abu Dhabi company sells an EMR system to hospitals in the emirate. Does ADHICS V2 concern it, even though it is not a hospital?

Answer: Yes. ADHICS applies to healthcare technology and service providers that handle health information in Abu Dhabi, and it has a Service Provider control category that names EMR providers. Its hospital customers are also likely to put the requirements in their contracts.

3. Name the four main domains of NCA ECC-2:2024.

Answer: Cybersecurity Governance, Cybersecurity Defense, Cybersecurity Resilience, and Third-Party and Cloud Computing Cybersecurity.

## Key terms

- **Abu Dhabi Healthcare Information and Cyber Security Standard (ADHICS)** — The Department of Health – Abu Dhabi's mandatory information and cyber security standard for entities in the emirate's health sector; the current version is V2 (2024).
- **Cardholder data environment (CDE)** — The people, processes and technology that store, process or transmit card data, together with the systems that could affect their security.
- **Critical information infrastructure (CII)** — The information and communication systems whose disruption would seriously affect national security, the economy, public health or safety, as designated by the national authorities.
- **Essential Cybersecurity Controls (ECC)** — Saudi Arabia's National Cybersecurity Authority's minimum cybersecurity controls for national entities; the current version is ECC-2:2024.
- **Licensed financial institution (LFI)** — A bank or other financial firm licensed and supervised by the Central Bank of the UAE.
- **Payment Card Industry Data Security Standard (PCI DSS)** — The card industry's security standard for protecting payment account data, published by the PCI Security Standards Council; the current version is v4.0.1.
- **UAE Information Assurance Standard** — The UAE Cyber Security Council's national control standard for government entities and critical information infrastructure; Version 2.1 (November 2025) revises the UAE IA Regulation v1.1 (2020).

## Summary

- Read every sector rule with five questions: what it is, who issued it, who it applies to, what it broadly requires and how it is enforced.
- PCI DSS v4.0.1 binds by contract; CBUAE regulations, ADHICS V2, the UAE IA Regulation and Standard, and NCA ECC-2:2024 bind by law or regulation for the entities in their scope.
- The CBUAE Operational Risk Management Regulation (C 1/2026) took effect on 14 September 2026, with incident notification clocks of 4, 24 and 72 hours.
- The same rule can be a legal obligation for one organisation and a contract term for its suppliers.
- **Practical takeaway:** for each sector rule in your register, record its version and effective date, and check the official source for a newer one before each annual review.

## References

- PCI DSS (overview and applicability), PCI Security Standards Council: https://www.pcisecuritystandards.org/standards/pci-dss/
- "Just Published: PCI DSS v4.0.1", PCI Security Standards Council blog, 11 June 2024: https://blog.pcisecuritystandards.org/just-published-pci-dss-v4-0-1
- Outsourcing Regulation for Banks, C 14/2021, CBUAE Rulebook: https://rulebook.centralbank.ae/en/rulebook/outsourcing-regulation-banks
- Consumer Protection Regulation, C 8/2020, CBUAE Rulebook: https://rulebook.centralbank.ae/en/rulebook/consumer-protection-regulation
- Operational Risk Management Regulation, C 1/2026, CBUAE Rulebook: https://rulebook.centralbank.ae/en/rulebook/operational-risk-management-regulation
- Abu Dhabi Healthcare Information and Cyber Security Standard (ADHICS), Version 2, May 2024, Department of Health – Abu Dhabi: https://www.doh.gov.ae/-/media/78A323607B4C4ACAA58D0C9ACCFB3D59.ashx
- UAE Information Assurance Standard, Version 2.1, November 2025, UAE Cyber Security Council: https://csc.gov.ae/en/w/uae-information-assurance-standard
- Essential Cybersecurity Controls (ECC-2:2024), National Cybersecurity Authority (Saudi Arabia): https://nca.gov.sa/en/regulatory-documents/controls-list/ecc
