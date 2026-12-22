# S08-L03 — Business continuity management and ISO 22301

## Overview

Risk management asks "what might go wrong, and how do we make it less likely or less harmful?". Business continuity asks a harder question: "when it does go wrong, how do we keep delivering what matters?". Floods, power cuts, ransomware and supplier failures all end up as the same problem: a service that customers, patients or citizens rely on has stopped. This lesson explains business continuity management, how it differs from disaster recovery and incident response, and the structure of ISO 22301, the international standard for business continuity management systems.

## Learning objectives

- **GRC101-S08-O3** Explain business continuity management and ISO 22301 basics

## 1. Business continuity and disruption

ISO 22301:2019 defines **business continuity** as the "capability of an organization to continue the delivery of products and services within acceptable time frames at predefined capacity during a disruption" (3.3). Three phrases in that definition do the work:

- **"Continue the delivery of products and services"**: the focus is what the organisation delivers to others, not its IT systems as such.
- **"Within acceptable time frames"**: continuity is not "never stop"; it is "stop for no longer than we can accept".
- **"At predefined capacity"**: during a disruption, a reduced service may be enough. A hospital might run its pharmacy on paper at half its normal speed for a day.

A **disruption** is an incident, anticipated or not, that causes an unplanned, negative deviation from the expected delivery of products and services according to the organisation's objectives (ISO 22301:2019, 3.10). The cause does not matter to the definition. A fire, a cyber attack, a strike, a pandemic and a supplier collapse are all disruptions if they stop delivery.

**Business continuity management (BCM)** is the ongoing management of an organisation's ability to keep delivering its products and services during and after a disruption: understanding impacts, choosing strategies, writing plans, exercising them and improving. It complements risk management (Session 04). Risk treatment tries to reduce the likelihood and consequence of specific events; BCM prepares for the consequence (a stopped service) whatever the cause, including causes nobody predicted.

## 2. Continuity, disaster recovery, incident response and crisis management

These four terms are often mixed up. They overlap, but each answers a different question.

| Discipline | Question it answers | Typical owner | Example at Al Noor Health |
|---|---|---|---|
| Incident response | How do we detect, contain and eradicate this incident? | Security operations | Isolate infected servers during a ransomware attack |
| Disaster recovery (DR) | How do we restore the technology? | IT | Rebuild the pharmacy system and restore its data from backup |
| Business continuity | How do we keep delivering the service until the technology is back? | Business owners, coordinated by a BCM function | Pharmacists dispense from printed medication lists using paper forms |
| Crisis management | How do leaders steer the organisation, its decisions and its communications? | Executive crisis team | The CEO informs the regulator, patients and the media |

**Disaster recovery (DR)** is the technical part of continuity: restoring IT systems, data and infrastructure after a disruption, within the recovery time and recovery point objectives. Lesson S08-L04 defines those objectives.

A common failure is to treat DR as the whole of continuity. IT may restore the pharmacy system in 30 hours, exactly as planned, but if nobody planned how to dispense medicines during those 30 hours, patients are still harmed.

Frameworks reflect the same split. NIST CSF 2.0 has a Respond function for incidents and a Recover function for restoring operations. ISO/IEC 27001:2022 Annex A includes 5.29 Information security during disruption, 5.30 ICT readiness for business continuity, 8.13 Information backup and 8.14 Redundancy of information processing facilities.

## 3. ISO 22301 at a glance

**ISO 22301** is the international standard that specifies requirements for a business continuity management system; the current edition is ISO 22301:2019, amended in 2024, and a new edition is in development. Its full title is *Security and resilience — Business continuity management systems — Requirements*.

A **business continuity management system (BCMS)** is a management system (policy, people, processes and documented information) for planning, operating, checking and improving an organisation's business continuity, as specified in ISO 22301. ISO 22301's introduction states that "The purpose of a BCMS is to prepare for, provide and maintain controls and capabilities" for managing the organisation's ability to continue to operate during disruptions.

Key facts about the standard:

- **It contains requirements**, written as "shall" statements, so an organisation can be **certified** against it by an external certification body. It can also self-declare conformity or ask customers to confirm it. This is different from ISO 31000, which is a guideline and cannot be certified.
- **It uses the same high-level structure** as other ISO management system standards, including ISO/IEC 27001 (Session 06). Clauses 4 to 10 follow the Plan-Do-Check-Act cycle, so an organisation can run its ISMS and BCMS together.
- **It is current, with change coming.** ISO 22301:2019 was amended in 2024 (Amendment 1, *Climate action changes*). ISO's systematic review decided in December 2025 that the standard should be revised, and a committee draft of a third edition (ISO/CD 22301) is in development. Learn the 2019 edition; check for changes when the new edition is published.
- **It has companions.** ISO 22313:2020 gives guidance on using ISO 22301, and ISO/TS 22317:2021 gives guidelines for business impact analysis.

## 4. The structure of ISO 22301:2019

| Clause | Title | In plain words |
|---|---|---|
| 4 | Context of the organization | Understand the organisation, its interested parties, legal and regulatory requirements, and set the BCMS scope |
| 5 | Leadership | Top management commitment, a business continuity policy, roles and authorities |
| 6 | Planning | Address risks and opportunities to the BCMS; set business continuity objectives |
| 7 | Support | Resources, competence, awareness, communication, documented information |
| 8 | Operation | The business continuity work itself (below) |
| 9 | Performance evaluation | Monitoring and measurement, internal audit, management review |
| 10 | Improvement | Nonconformity, corrective action and continual improvement |

ISO 22301's introduction says that "Clause 8 defines business continuity needs, determines how to address them and develops procedures to manage the organization during a disruption." Its subclauses form the core BCM cycle:

```text
8.2 Business impact analysis    8.3 Business continuity      8.4 Business continuity
    and risk assessment    -->      strategies and      -->      plans and procedures
         ^                          solutions                          |
         |                                                             v
8.6 Evaluation of business continuity  <------------------  8.5 Exercise programme
    documentation and capabilities
```

- **8.2 Business impact analysis and risk assessment**: work out which activities matter most, how fast the impact of losing them grows, and which risks could disrupt them (Lesson S08-L04).
- **8.3 Strategies and solutions**: choose how to keep or restore each priority activity: a second site, manual workarounds, a standby supplier, extra stock, cloud failover.
- **8.4 Plans and procedures**: a response structure, warning and communication arrangements, business continuity plans and recovery procedures.
- **8.5 Exercise programme**: test the plans and the people.
- **8.6 Evaluation**: check that documentation and capabilities still work, and fix what does not.

A **business continuity plan (BCP)** is documented information that guides an organisation to respond to a disruption and resume, recover and restore the delivery of products and services in line with its business continuity objectives (ISO 22301:2019, 3.4). A BCP is written for the people who will use it under pressure: short, role-based, with contact lists and checklists.

An **exercise**, in business continuity, is a planned activity, such as a tabletop walk-through or a live failover test, that checks whether continuity plans and people work as intended. A plan that has never been exercised is an assumption, not a capability.

## 5. Suppliers in business continuity

Suppliers appear throughout ISO 22301's operational cycle. The BIA identifies which suppliers each priority activity depends on. Strategies may include a second supplier or a supplier's own continuity arrangements. Plans include supplier contacts and escalation routes. NIST CSF 2.0 makes the same point in GV.SC-08: "Relevant suppliers and other third parties are included in incident planning, response, and recovery activities".

In practice, for each critical supplier, the continuity team asks:

- Does the supplier have its own continuity and DR plans, and has it tested them?
- Are its recovery commitments in the contract, and do they meet our needs?
- Will it take part in our exercises?
- What do we do if it fails completely?

The last question links continuity back to TPRM: it is the exit plan, used in an emergency.

## GCC case

The Emirates Digital Services Authority (EDSA), a fictional UAE government entity, runs an online portal for business licence renewals. Last month a power failure in its primary data centre stopped the portal for 19 hours. The IT team restored the servers from backup, following its DR runbook. During the outage:

- the customer service centre had no script and told callers "the system is down, try tomorrow";
- nobody decided whether to extend licence deadlines, so some businesses were fined for late renewal;
- the communications team learned about the outage from social media.

The Director-General now asks whether EDSA should "get ISO 22301 certified".

1. Which parts of what went wrong are disaster recovery, and which are business continuity or crisis management?
2. Using the ISO 22301 clause 8 cycle, name three things EDSA was missing.
3. Would certification by itself have prevented these problems? Explain what certification shows and what it does not.

## Knowledge check

1. In ISO 22301's definition of business continuity, what does "at predefined capacity" allow an organisation to do?

Answer: Run a reduced but acceptable level of service during a disruption, for example a slower manual process, instead of promising full normal service.

2. Is ISO 22301 a guideline like ISO 31000? Explain.

Answer: No. ISO 22301 contains requirements ("shall" statements) for a business continuity management system, so organisations can be certified against it. ISO 31000 is a guideline and cannot be certified.

3. IT restored a system within its target time, but patients still waited hours for medicines. Which discipline failed?

Answer: Business continuity: there was no workable plan for delivering the service while the technology was down. Disaster recovery worked as designed.

## Key terms

- **Business continuity** — The capability of an organisation to continue delivering products and services within acceptable time frames at predefined capacity during a disruption.
- **Business continuity management (BCM)** — The ongoing management of an organisation's ability to keep delivering its products and services during and after a disruption: understanding impacts, choosing strategies, writing plans, exercising them and improving.
- **Business continuity management system (BCMS)** — A management system (policy, people, processes and documented information) for planning, operating, checking and improving an organisation's business continuity, as specified in ISO 22301.
- **Business continuity plan (BCP)** — Documented information that guides an organisation to respond to a disruption and resume, recover and restore the delivery of products and services in line with its business continuity objectives.
- **Disaster recovery (DR)** — The technical part of continuity: restoring IT systems, data and infrastructure after a disruption, within the recovery time and recovery point objectives.
- **Disruption** — An incident, anticipated or not, that causes an unplanned, negative deviation from the expected delivery of products and services according to the organisation's objectives.
- **Exercise (business continuity)** — A planned activity, such as a tabletop walk-through or a live failover test, that checks whether continuity plans and people work as intended.
- **ISO 22301** — The international standard that specifies requirements for a business continuity management system; the current edition is ISO 22301:2019, amended in 2024, and a new edition is in development.

## Summary

- Business continuity is the capability to keep delivering products and services within acceptable time frames, at a predefined capacity, during a disruption, whatever its cause.
- Incident response contains the incident, disaster recovery restores technology, business continuity keeps the service going, and crisis management steers leadership decisions and communication.
- ISO 22301:2019 (amended 2024; new edition in development) specifies certifiable requirements for a BCMS, in the same clause 4–10 structure as ISO/IEC 27001.
- Clause 8 is the core: BIA and risk assessment, strategies and solutions, plans and procedures, exercises and evaluation.
- **Practical takeaway:** for any critical service, check that there is a plan for operating during the outage, not only a plan for restoring the system, and that both have been exercised.

## References

- ISO 22301:2019 *Security and resilience — Business continuity management systems — Requirements*, ISO: https://www.iso.org/standard/75106.html
- ISO 22301:2019/Amd 1:2024 *Climate action changes*, ISO: https://www.iso.org/standard/88412.html
- ISO/CD 22301 (third edition, under development), ISO/TC 292: https://www.iso.org/standard/93606.html
- ISO 22313:2020 *Security and resilience — Business continuity management systems — Guidance on the use of ISO 22301*, ISO: https://www.iso.org/standard/75107.html
- NIST CSWP 29 *The NIST Cybersecurity Framework (CSF) 2.0*, February 2024, National Institute of Standards and Technology: https://doi.org/10.6028/NIST.CSWP.29
- ISO/IEC 27002:2022 *Information security, cybersecurity and privacy protection — Information security controls*, ISO/IEC: https://www.iso.org/standard/75652.html
