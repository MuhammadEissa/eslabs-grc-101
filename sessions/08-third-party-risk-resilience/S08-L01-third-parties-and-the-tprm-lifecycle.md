# S08-L01 — Third parties and the TPRM lifecycle

## Overview

Few organisations run every service themselves. Banks rent cloud platforms, hospitals buy clinical software as a service, and government entities hire contractors to build and run their portals. Each of these suppliers can cause a breach or an outage that lands on your customers, your regulator and your board. This lesson explains what third-party risk is, why accountability does not move when work is outsourced, and the lifecycle that a third-party risk management programme follows from the first idea to the end of the relationship.

## Learning objectives

- **GRC101-S08-O1** Describe the third-party risk management lifecycle

## 1. Third parties, suppliers and the supply chain

A **third party** is any organisation or person outside the organisation that it has a business relationship with, such as a supplier, outsourcing provider, partner or contractor. Most third parties are suppliers. A **supplier** is a third party that provides products or services to the organisation: software, cloud hosting, card printing, cleaning, legal advice or data centre cooling.

Some supplier relationships are **outsourcing**: an arrangement in which a third party performs an activity that the organisation would otherwise perform itself. When Gulf Meridian Bank, a fictional UAE bank, hands its call-centre overflow to an external contact centre, that is outsourcing. When it buys printer paper, it is a purchase, not outsourcing. Regulators often have their own, more precise definition of outsourcing, so always check the one that applies to you.

Every supplier has its own suppliers. The **supply chain** is the linked set of organisations, people, processes and resources involved in providing a product or service, from the original source to the organisation that uses it. NIST CSF 2.0 describes technology supply chains as "complex, globally distributed" with "multiple levels of outsourcing". Lesson S08-L05 deals with the suppliers of your suppliers; this lesson stays with the third parties you contract with directly.

| Relationship | Example at Gulf Meridian Bank | Outsourcing? |
|---|---|---|
| Cloud hosting of the mobile banking platform | A cloud provider runs the servers and databases | Yes |
| Card personalisation and posting | A bureau prints and mails new debit cards | Yes |
| Office stationery | A supplier delivers paper and pens | No: a purchase |
| External legal counsel | A law firm advises on a contract dispute | Usually no: specialist advice |
| Data centre cooling maintenance | Engineers service the chillers twice a year | Yes, and often critical even though it is not IT |

The last row matters. A supplier does not need to touch data to be critical. If the chillers fail, every system in the data centre stops.

## 2. Why third-party risk is your risk

NIST SP 800-161 Rev. 1 describes cybersecurity risk in the supply chain as "the potential for harm or compromise that may arise from suppliers, their supply chains, their products, or their services". In practice, third parties bring risk in four ways:

- **Access**: the supplier connects to your network or holds administrator accounts on your systems.
- **Data**: the supplier stores or processes your customers' or patients' information.
- **Dependency**: your service stops if the supplier's service stops.
- **Conduct and compliance**: the supplier's behaviour, or its failure to meet a law, becomes your problem with a regulator or the public.

Session 01 introduced **accountability**: being answerable for an outcome, including for work delegated or outsourced to others; it stays with the person or body that holds it. Outsourcing moves the work, not the accountability. If a cloud provider loses Gulf Meridian Bank's customer data, customers and the regulator will hold the bank to account. The supplier is responsible for running the controls it has agreed to operate; the bank remains accountable for choosing the supplier, setting its requirements and checking that they are met.

The same applies to risk ownership (Session 04). The **risk owner** for "mobile banking unavailable because the hosting provider fails" is the bank manager whose objective is affected, typically the Head of Retail Banking, not the supplier and not the procurement team.

**Third-party risk management (TPRM)** is the process of identifying, assessing, treating and monitoring the risks that arise from an organisation's use of third parties, across the whole relationship from planning to exit. In cybersecurity frameworks you will also see the narrower term **cybersecurity supply chain risk management (C-SCRM)**: in NIST CSF 2.0's words, "a systematic process for managing exposure to cybersecurity risk throughout supply chains and developing appropriate response strategies, policies, processes, and procedures". TPRM is the broader programme; C-SCRM is its cybersecurity part.

## 3. The TPRM lifecycle

The **TPRM lifecycle** is the sequence of stages a third-party relationship passes through, from planning and due diligence to contracting, monitoring and exit, with risk activities at each stage. Organisations draw it with between five and eight boxes. This course uses six stages.

```text
1. PLAN AND TIER  -->  2. DUE DILIGENCE  -->  3. CONTRACT  -->  4. ONBOARD
                                                                    |
6. EXIT  <--------------------  5. MONITOR AND REVIEW  <-------------+
```

1. **Plan and tier.** Before talking to suppliers, the business owner defines the need, and the risk and security teams estimate the inherent risk: how critical is the service, what data and access will the supplier have, and how easily could it be replaced? The answer sets the supplier's tier (Lesson S08-L02).
2. **Due diligence.** **Due diligence** means the checks an organisation carries out on a proposed third party before entering a relationship, to understand the risks it brings and whether they can be managed. The depth depends on the tier: a short screening for low-risk suppliers, a full questionnaire with evidence for critical ones.
3. **Contract.** Requirements found in due diligence become contract clauses: security obligations, incident notification, service levels, recovery times, subcontracting rules, the right to audit, data return and exit support. If it is not in the contract, it is hard to enforce later.
4. **Onboard.** Access is granted on a least-privilege basis, the supplier is added to the supplier inventory, and the supplier's contacts are added to incident and continuity plans.
5. **Monitor and review.** Risk does not stand still. The organisation reviews performance and security on a schedule set by the tier, and also when something changes: a breach at the supplier, a new subcontractor, a merger, a move of data to another country.
6. **Exit.** Relationships end: by plan, by contract expiry or suddenly. Exit covers removing access, getting data back or securely deleted, and moving the service elsewhere without unacceptable disruption.

Notice that two stages, due diligence and contract, happen **before** the organisation is committed. That is when its leverage is greatest. After signature, a supplier has little reason to accept new obligations.

## 4. The lifecycle in NIST CSF 2.0 and other frameworks

You do not have to invent this lifecycle. NIST CSF 2.0's Govern function contains the category **Cybersecurity Supply Chain Risk Management (GV.SC)**, and its subcategories follow the same journey. Session 02 placed GV.SC in the Govern function; here are the outcomes that map most directly to the stages:

| Stage | NIST CSF 2.0 outcome (verbatim) |
|---|---|
| Plan and tier | GV.SC-04 "Suppliers are known and prioritized by criticality" |
| Due diligence | GV.SC-06 "Planning and due diligence are performed to reduce risks before entering into formal supplier or other third-party relationships" |
| Contract | GV.SC-05 Requirements to address supply chain risks are "integrated into contracts and other types of agreements" |
| Onboard | GV.SC-08 "Relevant suppliers and other third parties are included in incident planning, response, and recovery activities" |
| Monitor and review | GV.SC-07 Risks are "understood, recorded, prioritized, assessed, responded to, and monitored over the course of the relationship" |
| Exit | GV.SC-10 Plans "include provisions for activities that occur after the conclusion of a partnership or service agreement" |

The other GV.SC outcomes set up the programme around the lifecycle: a C-SCRM strategy and policy agreed by stakeholders (GV.SC-01), roles for suppliers and partners (GV.SC-02), and integration with enterprise risk management (GV.SC-03 and GV.SC-09).

Other references you will meet:

- **ISO/IEC 27001:2022 Annex A** (Session 06) has a group of supplier controls: 5.19 Information security in supplier relationships; 5.20 Addressing information security within supplier agreements; 5.21 Managing information security in the ICT supply chain; 5.22 Monitoring, review and change management of supplier services; and 5.23 Information security for use of cloud services.
- **ISO/IEC 27036**, *Cybersecurity — Supplier relationships*, a multi-part series: Part 1 (2021) overview and concepts, Part 2 (2022) requirements, Part 3 (2023) guidelines for hardware, software and services supply chain security, and Part 4 (2016) guidelines for security of cloud services.
- **NIST SP 800-161 Rev. 1** (May 2022, updated November 2024), the in-depth NIST guide to C-SCRM that CSF 2.0 points to.

## 5. Regulators and roles

In the GCC, regulators expect banks and other regulated firms to manage outsourcing formally. For example, the Central Bank of the UAE (CBUAE) issued the **Outsourcing Regulation for Banks** (Circular No. 14/2021), with accompanying Standards. Its introduction says that outsourcing arrangements "must be subject to appropriate due diligence, approval and ongoing monitoring, in order to identify and mitigate risks inherent in Outsourcing". Its articles cover topics such as governance and risk management, an outsourcing register, data protection and outsourcing agreements. Session 07 places rules like this in the wider regulatory landscape.

This course explains legal and regulatory obligations at foundation level. It is not legal advice; how a regulation applies to a specific organisation is a question for its compliance function and qualified legal counsel.

TPRM touches many roles. A typical split, using the Three Lines Model from Session 01:

| Role | Line | Typical TPRM responsibility |
|---|---|---|
| Business owner of the service (for example Head of Retail Banking) | First | Defines the need; owns the risk; approves or rejects the supplier within appetite |
| Procurement | First | Runs sourcing and contracting; keeps the supplier inventory |
| IT and information security operations | First | Assesses technical controls; manages supplier access |
| Information security risk (CISO), third-party risk and compliance | Second-line roles | Set the TPRM policy and tiering method; review and challenge assessments; check regulatory requirements |
| Internal audit | Third | Gives independent assurance that the TPRM programme works |

The NICE Framework (Session 01) has a work role for this area: **Cybersecurity Supply Chain Risk Management** (OG-WRL-017).

## GCC case

Gulf Meridian Bank wants to launch a new card-dispute service within six weeks. The Head of Cards has already chosen a fictional software-as-a-service provider, Nizaa Dispute Cloud, because "the demo was excellent". Procurement has been told to "sign their standard contract by Friday". The contract has no security requirements, no incident notification period and no right to audit. Nobody has asked where customers' card data will be stored. The CISO's team hears about the project from the supplier's onboarding email asking for VPN accounts.

1. Which stages of the TPRM lifecycle have been skipped or compressed? Name them and say what should have happened in each.
2. The Head of Cards says: "Once Nizaa runs the service, card data risk is their problem." Explain why this is wrong.
3. Which NIST CSF 2.0 GV.SC outcomes would the bank fail to meet if it signs on Friday? Name two.

## Knowledge check

1. A hospital buys printer toner from a supplier and separately pays an external company to run its patient-records archive. Which of these is outsourcing, and why does the difference matter for TPRM?

Answer: The archive is outsourcing, because the company performs an activity the hospital would otherwise do itself and holds patient data. The toner is a simple purchase. Outsourcing of a sensitive activity needs deeper due diligence, stronger contract terms and closer monitoring.

2. Why are due diligence and contracting the stages where the organisation has the most leverage?

Answer: Both happen before the organisation is committed. The supplier wants the contract, so it is willing to answer questions, provide evidence and accept obligations. After signature, new requirements need renegotiation.

3. Which stage of the lifecycle deals with removing a supplier's access and getting data back, and which CSF 2.0 subcategory supports it?

Answer: Exit. GV.SC-10 says plans include provisions for activities after a partnership or service agreement ends.

## Key terms

- **Accountability** — Being answerable for an outcome, including for work delegated or outsourced to others; it stays with the person or body that holds it.
- **Cybersecurity supply chain risk management (C-SCRM)** — A systematic process for managing exposure to cybersecurity risk throughout supply chains and developing appropriate response strategies, policies, processes and procedures.
- **Due diligence** — The checks an organisation carries out on a proposed third party before entering a relationship, to understand the risks it brings and whether they can be managed.
- **Outsourcing** — An arrangement in which a third party performs an activity that the organisation would otherwise perform itself.
- **Supplier** — A third party that provides products or services to the organisation.
- **Supply chain** — The linked set of organisations, people, processes and resources involved in providing a product or service, from the original source to the organisation that uses it.
- **Third party** — Any organisation or person outside the organisation that it has a business relationship with, such as a supplier, outsourcing provider, partner or contractor.
- **Third-party risk management (TPRM)** — The process of identifying, assessing, treating and monitoring the risks that arise from an organisation's use of third parties, across the whole relationship from planning to exit.
- **TPRM lifecycle** — The sequence of stages a third-party relationship passes through, from planning and due diligence to contracting, monitoring and exit, with risk activities at each stage.

## Summary

- Third parties bring risk through access, data, dependency and conduct; a supplier can be critical without touching any data.
- Outsourcing moves the work, not the accountability: the organisation stays answerable, and its own manager owns the risk.
- The course's TPRM lifecycle has six stages: plan and tier, due diligence, contract, onboard, monitor and review, exit.
- NIST CSF 2.0 GV.SC, ISO/IEC 27001:2022 Annex A 5.19–5.23, ISO/IEC 27036 and NIST SP 800-161 Rev. 1 support each stage; regulators such as the CBUAE expect due diligence, approval and ongoing monitoring.
- **Practical takeaway:** for any new supplier, ask two questions before anyone signs: "What tier is it?" and "Which of our requirements are in the contract?"

## References

- NIST CSWP 29 *The NIST Cybersecurity Framework (CSF) 2.0*, February 2024, National Institute of Standards and Technology: https://doi.org/10.6028/NIST.CSWP.29
- NIST SP 800-161 Rev. 1 *Cybersecurity Supply Chain Risk Management Practices for Systems and Organizations*, May 2022 (updated November 2024), National Institute of Standards and Technology: https://csrc.nist.gov/pubs/sp/800/161/r1/upd1/final
- ISO/IEC 27001:2022 *Information security, cybersecurity and privacy protection — Information security management systems — Requirements*, ISO/IEC: https://www.iso.org/standard/27001
- ISO/IEC 27036-1:2021 *Cybersecurity — Supplier relationships — Part 1: Overview and concepts*, ISO/IEC: https://www.iso.org/standard/82905.html
- Central Bank of the UAE, *Outsourcing Regulation for Banks*, Circular No. 14/2021: https://www.centralbank.ae/media/vvcmsuph/2021-05-31-outsourcing-reg-final_1.pdf
- CBUAE Rulebook, Central Bank of the UAE: https://rulebook.centralbank.ae/en
