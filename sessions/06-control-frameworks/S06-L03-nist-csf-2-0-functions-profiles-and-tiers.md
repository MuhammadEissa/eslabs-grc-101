# S06-L03 — NIST CSF 2.0: functions, Profiles and Tiers

## Overview

The NIST Cybersecurity Framework (CSF) is the framework boards and regulators most often use as a common language for cybersecurity. Version 2.0 added a sixth function, Govern, which puts the board's and executives' responsibilities at the centre. This lesson explains how the CSF Core is built, what each function covers, and how Profiles and Tiers are used. These are the tools that turn the CSF from a list into a plan.

## Learning objectives

- **GRC101-S06-O3** Describe the NIST CSF 2.0 functions including Govern
- **GRC101-S06-O5** Map controls across frameworks

## 1. What the CSF is, and what it is not

The **NIST Cybersecurity Framework (CSF) 2.0** is a voluntary framework from the US National Institute of Standards and Technology (NIST), published on 26 February 2024 as CSWP 29. It describes cybersecurity outcomes, organised into six functions, that help any organisation understand, assess, prioritise and communicate its cybersecurity risks.

Four features make it different from ISO/IEC 27001:

- **It describes outcomes, not controls.** NIST is explicit: the outcomes "are not a checklist of actions to perform". A subcategory says *what* should be true ("Users, services, and hardware are authenticated"), not *how* to achieve it.
- **There is no certification.** No one is "CSF certified". Organisations use the CSF to describe and improve their posture, and regulators sometimes use it to structure their expectations.
- **It is for any organisation.** It is "designed to be used by organizations of all sizes and sectors", and it is not specific to any country. It "may be adopted voluntarily and through governmental policies and mandates".
- **It points to other standards.** The CSF links to standards such as ISO/IEC 27001, NIST SP 800-53 and the CIS Controls through Informative References (section 5).

## 2. The Core: functions, categories and subcategories

The **CSF Core** is the hierarchy of cybersecurity outcomes in NIST CSF 2.0: six functions, divided into categories and then subcategories. In CSF 2.0 that means:

- a **CSF Function**: one of the six highest-level groupings of cybersecurity outcomes in NIST CSF 2.0 (Govern, Identify, Protect, Detect, Respond and Recover);
- a **CSF Category**: a group of related cybersecurity outcomes that together make up a function, such as Policy (GV.PO) or Data Security (PR.DS); there are 22;
- a **CSF Subcategory**: a specific outcome of technical or management activity within a category, identified by a code such as PR.AA-05; there are 106.

| Function | What it is about (NIST's wording, shortened) | Categories |
|---|---|---|
| **Govern (GV)** | Strategy, expectations and policy are "established, communicated, and monitored" | Organizational Context (GV.OC), Risk Management Strategy (GV.RM), Roles, Responsibilities, and Authorities (GV.RR), Policy (GV.PO), Oversight (GV.OV), Cybersecurity Supply Chain Risk Management (GV.SC) |
| **Identify (ID)** | "The organization's current cybersecurity risks are understood" | Asset Management (ID.AM), Risk Assessment (ID.RA), Improvement (ID.IM) |
| **Protect (PR)** | "Safeguards to manage the organization's cybersecurity risks are used" | Identity Management, Authentication, and Access Control (PR.AA), Awareness and Training (PR.AT), Data Security (PR.DS), Platform Security (PR.PS), Technology Infrastructure Resilience (PR.IR) |
| **Detect (DE)** | "Possible cybersecurity attacks and compromises are found and analyzed" | Continuous Monitoring (DE.CM), Adverse Event Analysis (DE.AE) |
| **Respond (RS)** | "Actions regarding a detected cybersecurity incident are taken" | Incident Management (RS.MA), Incident Analysis (RS.AN), Incident Response Reporting and Communication (RS.CO), Incident Mitigation (RS.MI) |
| **Recover (RC)** | "Assets and operations affected by a cybersecurity incident are restored" | Incident Recovery Plan Execution (RC.RP), Incident Recovery Communication (RC.CO) |

### Reading a subcategory ID

`PR.AA-05` reads as: function **PR** (Protect), category **AA** (Identity Management, Authentication, and Access Control), outcome **05**: "Access permissions, entitlements, and authorizations are defined in a policy, managed, enforced, and reviewed, and incorporate the principles of least privilege and separation of duties."

Two practical warnings:

- **Gaps in the numbering are normal.** For example, the published Core goes from ID.AM-05 to ID.AM-07, and Data Security jumps from PR.DS-02 to PR.DS-10. Never "fill in" a missing number; always copy IDs from the official Core.
- **CSF 1.1 IDs are different.** Version 1.1 had five functions and categories such as PR.AC. If a document cites PR.AC-1, it is using the old version, and it needs re-mapping, just like 2013-numbered ISO controls.

### The functions work together

NIST draws the functions as a wheel with Govern in the middle, because Govern "informs how an organization will implement the other five Functions". The functions are not steps in a sequence: "The Functions should be addressed concurrently." Govern, Identify, Protect and Detect run continuously; Respond and Recover must be ready at all times.

The functions also echo the control types from Lesson S06-L01. Protect outcomes are mostly achieved by preventive controls, Detect by detective controls, and Respond and Recover by corrective and recovery controls. The echo is loose, though. A detective access review supports PR.AA-05, because the subcategory says permissions are "reviewed".

## 3. Govern: what changed in 2.0

Session 02 introduced Govern as the function under which an organisation's cybersecurity risk management strategy, expectations and policy are established, communicated and monitored. Version 2.0 gathered governance outcomes that were scattered in version 1.1, and added new ones, into one function. For a GRC professional, Govern is where most of your own work maps:

- **Organizational Context (GV.OC):** mission, stakeholders, and "legal, regulatory, and contractual requirements" (GV.OC-03). This is the compliance obligations register from Session 01.
- **Risk Management Strategy (GV.RM):** objectives, risk appetite and tolerance statements (GV.RM-02), and a standard method for rating risks (GV.RM-06). Sessions 04 and 05 cover these.
- **Roles, Responsibilities, and Authorities (GV.RR):** leadership accountability, defined roles and resources, and cybersecurity in human resources practices (GV.RR-04). These are the RACI and charter work from Session 02.
- **Policy (GV.PO):** policy established, communicated, enforced, reviewed and updated. Session 03 covered this.
- **Oversight (GV.OV):** results used to review and adjust the strategy. Session 10 covers board reporting.
- **Cybersecurity Supply Chain Risk Management (GV.SC):** supplier programme, contract requirements (GV.SC-05), due diligence and monitoring. Session 08 covers third parties.

## 4. Profiles and Tiers: turning the Core into a plan

The Core is a menu. Profiles and Tiers are how an organisation decides what to order and how carefully to cook it.

### Profiles

A **CSF Organizational Profile** describes an organisation's current and/or target cybersecurity posture in terms of the CSF Core outcomes. It has two parts, which Session 02 introduced:

- the **Current Profile (NIST CSF 2.0)**: the cybersecurity outcomes an organisation is currently achieving, or attempting to achieve, and how far each is achieved;
- the **Target Profile (NIST CSF 2.0)**: the cybersecurity outcomes an organisation has selected and prioritised to achieve its risk management objectives, compared with the Current Profile to find gaps.

NIST describes five steps: scope the Profile, gather information, create the Profile, analyse gaps and create an action plan, then implement the plan and update the Profile. Even the action plan connects to GRC artefacts: NIST's examples include a risk register.

A **CSF Community Profile** is a baseline of CSF outcomes published for a sector, technology, threat type or other shared use case, which an organisation can use as the starting point for its own Target Profile.

### Tiers

A **CSF Tier** is one of four levels that describe how rigorous an organisation's cybersecurity risk governance and management practices are: Partial (Tier 1), Risk Informed (Tier 2), Repeatable (Tier 3) and Adaptive (Tier 4).

| Tier | In short (from NIST's notional illustration) |
|---|---|
| 1 Partial | Strategy applied ad hoc; limited awareness of cybersecurity risk; unaware of supplier risks |
| 2 Risk Informed | Practices approved by management but not organisation-wide policy; awareness exists, approach not organisation-wide |
| 3 Repeatable | Practices formally approved as policy and regularly updated; organisation-wide approach; consistent monitoring |
| 4 Adaptive | Organisation-wide approach that adapts from lessons learned and indicators; risk management part of the culture |

### Profiles versus Tiers: do not mix them up

| | Profiles | Tiers |
|---|---|---|
| Question answered | *Which* outcomes do we achieve now, and which do we want? | *How rigorous* is our governance and management of cybersecurity risk? |
| Granularity | Per subcategory (or category) | Whole organisation, or a scoped part of it |
| Output | A gap list and an action plan | A characterisation that sets the tone; can inform both Profiles |
| Common misuse | Treating the Target Profile as "all 106 outcomes" | Treating Tier 4 as a certificate or a target for everyone |

NIST says organisations "can choose to use the Tiers to inform its Current and Target Profiles", and that Tiers "should complement an organization's cybersecurity risk management methodology rather than replace it". Moving to a higher Tier is encouraged when risks or mandates are greater, or when a cost-benefit analysis supports it. Tier 4 is not automatically the right target.

## 5. The online resources: where mapping starts

CSF 2.0 is supported by online resources that NIST updates more often than the framework itself:

- **Informative Reference (NIST CSF)**: a mapping that shows a relationship between a CSF Core outcome and an existing standard, guideline, regulation or other content, such as a CIS Safeguard or an ISO/IEC 27001 Annex A control. Informative References can be produced by NIST or by other organisations, and NIST hosts them through its Online Informative References (OLIR) programme. The current list includes references for ISO/IEC 27001:2022 and CIS Controls v8.1.
- **Implementation Examples:** short, action-oriented examples of how an outcome might be achieved; they are notional, not a required baseline.
- **Quick-Start Guides:** short guides for specific audiences and topics.
- The **CSF 2.0 Reference Tool** lets you browse the Core with these resources and export them.

Lesson S06-L05 uses Informative References as the starting point for mapping, and explains why you still need judgement.

## GCC case

Gulf Meridian Bank's CISO presents to the board risk committee. Her slides say:

- "We are a Tier 3 bank and will be Tier 4 by next year."
- "Our Target Profile is all 106 CSF subcategories at full achievement."
- "Govern is the risk team's job, so the security programme covers Identify to Recover."

A committee member, who chairs another bank's audit committee, asks three questions:

1. What does a Tier describe, and why might Tier 4 not be the right target for every part of the bank?
2. What is wrong with a Target Profile of "all 106 subcategories at full achievement"? How should the bank build its Target Profile instead?
3. Why is it a mistake to treat Govern as someone else's job? Give two Govern outcomes the CISO's team is likely to own or support.

## Knowledge check

1. Name the six CSF 2.0 functions and the one added in version 2.0.

Answer: Govern, Identify, Protect, Detect, Respond and Recover. Govern was added in CSF 2.0.

2. In which function and category is GV.SC-05, and what does it concern?

Answer: The Govern function, Cybersecurity Supply Chain Risk Management category (GV.SC). GV.SC-05 is about establishing, prioritising and integrating requirements to address cybersecurity risks in supply chains into contracts and other agreements with suppliers.

3. A consultant tells your bank, "Your Current Profile is Tier 2." What is confused in this sentence?

Answer: Profiles and Tiers are different things. A Current Profile lists which CSF outcomes the bank achieves and how far. A Tier describes how rigorous its overall risk governance and management practices are. Tiers can inform Profiles, but a Profile is not "a Tier".

## Key terms

- **CSF Category** — A group of related cybersecurity outcomes that together make up a NIST CSF 2.0 function, such as Policy (GV.PO) or Data Security (PR.DS); CSF 2.0 has 22.
- **CSF Community Profile** — A baseline of CSF outcomes published for a sector, technology, threat type or other shared use case, which an organisation can use as the starting point for its own Target Profile.
- **CSF Core** — The hierarchy of cybersecurity outcomes in NIST CSF 2.0: six functions, divided into categories and then subcategories.
- **CSF Function** — One of the six highest-level groupings of cybersecurity outcomes in NIST CSF 2.0: Govern, Identify, Protect, Detect, Respond and Recover.
- **CSF Organizational Profile** — A description of an organisation's current and/or target cybersecurity posture in terms of the CSF Core outcomes.
- **CSF Subcategory** — A specific outcome of technical or management activity within a NIST CSF 2.0 category, identified by a code such as PR.AA-05; CSF 2.0 has 106.
- **CSF Tier** — One of four levels that describe how rigorous an organisation's cybersecurity risk governance and management practices are: Partial (Tier 1), Risk Informed (Tier 2), Repeatable (Tier 3) and Adaptive (Tier 4).
- **Current Profile (NIST CSF 2.0)** — The cybersecurity outcomes an organisation is currently achieving, or attempting to achieve, and how far each is achieved.
- **Govern function (NIST CSF 2.0)** — The CSF 2.0 function under which the organisation's cybersecurity risk management strategy, expectations and policy are established, communicated and monitored.
- **Informative Reference (NIST CSF)** — A mapping that shows a relationship between a CSF Core outcome and an existing standard, guideline, regulation or other content, such as a CIS Safeguard or an ISO/IEC 27001 Annex A control.
- **NIST Cybersecurity Framework (CSF) 2.0** — A voluntary framework from the US National Institute of Standards and Technology, published in February 2024, that describes cybersecurity outcomes in six functions to help organisations understand, assess, prioritise and communicate cybersecurity risk.
- **Target Profile (NIST CSF 2.0)** — The cybersecurity outcomes an organisation has selected and prioritised to achieve its risk management objectives; compared with the Current Profile to find gaps.

## Summary

- NIST CSF 2.0 (CSWP 29, February 2024) describes outcomes, not controls: 6 functions, 22 categories and 106 subcategories. There is no certification.
- Govern (GV) is new in 2.0 and sits at the centre: context, risk strategy, roles, policy, oversight and supply chain. Most GRC work maps here.
- Profiles say *which* outcomes you achieve now and want to achieve; Tiers say *how rigorous* your risk governance and management are. Do not mix them.
- Informative References map CSF outcomes to other standards, including ISO/IEC 27001:2022 and CIS Controls v8.1.
- **Practical takeaway:** always cite subcategory IDs copied from the official CSF 2.0 Core, with their text. Many errors come from CSF 1.1 IDs or invented numbers.

## References

- NIST CSWP 29, *The NIST Cybersecurity Framework (CSF) 2.0*, 26 February 2024, NIST: https://doi.org/10.6028/NIST.CSWP.29
- NIST, CSF 2.0 Informative References: https://www.nist.gov/cyberframework/csf-20-informative-references
- NIST, CSF 2.0 Reference Tool: https://csrc.nist.gov/projects/cybersecurity-framework/filters
- NIST, National Online Informative References (OLIR) Program, Informative Reference Catalog: https://csrc.nist.gov/projects/olir/informative-reference-catalog
