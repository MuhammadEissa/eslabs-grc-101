# S08-L05 — Concentration and fourth-party risk

## Overview

Assessing each supplier one at a time can miss the biggest risks. Ten suppliers that each pass due diligence may all run on the same cloud platform, in the same region, so one outage stops all ten at once. A well-run supplier may quietly hand your data to a subcontractor you have never heard of. This lesson explains concentration risk and fourth-party risk, how to find them, and what organisations can realistically do about them.

## Learning objectives

- **GRC101-S08-O5** Identify concentration and fourth-party risk
- **GRC101-S08-O1** Describe the third-party risk management lifecycle

## 1. Concentration risk

**Concentration risk** is risk that arises when many critical services depend on the same third party, location or technology, so that one failure disrupts them all at once. It is a portfolio risk: you see it only when you look across suppliers and services, not at one supplier on its own.

Concentration takes several forms:

- **Supplier concentration**: several critical services rely on one provider. Gulf Meridian Bank's mobile banking, card authorisation and customer email all run on one cloud provider.
- **Location concentration**: services from different suppliers run in the same data centre, region or city, so a flood or power failure affects them all.
- **Technology concentration**: many services depend on the same software product or component, so one faulty update or one exploited vulnerability affects them together.
- **Market concentration**: only a handful of providers offer a service at all, so if one fails, the others may not have capacity to take on its customers quickly. NIST SP 800-161 Rev. 1 suggests that, during due diligence, an organisation "may consider the market concentration for the sought-after product or service as a means of identifying interdependencies within the supply chain".

Concentration is not always bad. Using one large provider can be cheaper, simpler and more secure than spreading services across many small ones. The problem is **unrecognised** concentration: when nobody has measured it, nobody has decided whether it is within appetite, and nobody has planned for the shared failure.

## 2. Fourth parties and sub-tier suppliers

A **fourth party** is a supplier of your supplier: a subcontractor or provider that your third party relies on to deliver its service to you. NIST SP 800-161 Rev. 1 calls these **sub-tier** suppliers; "fourth party" is the common industry name. Beyond fourth parties there are fifth, sixth and further tiers.

**Fourth-party risk** is risk that arises from a third party's own suppliers and subcontractors, which the organisation does not contract with directly and often cannot see. Examples:

- A software-as-a-service provider hosts its platform on a cloud provider and uses an offshore support centre with administrator access. Both are fourth parties holding or reaching your data.
- A payroll bureau uses a print-and-post firm to mail payslips.
- A medical device supplier uses a component maker whose firmware contains a vulnerability.

NIST SP 800-161 Rev. 1 gives an example of a manufacturer that suffers "a supply disruption for critical manufacturing components due to a ransomware attack at a supplier three tiers down in the supply chain". The organisation had no contract with that supplier and probably did not know it existed.

The core difficulty is **visibility**. NIST notes that "Acquirers often lack visibility and understanding" of how acquired technology is built and how services are delivered. You cannot send a questionnaire to a company you do not know about, and you usually have no contractual right to audit it.

## 3. Finding concentration and fourth parties

You cannot manage what you cannot see, so the first step is mapping. Four sources help:

1. **The supplier inventory and outsourcing register.** NIST CSF 2.0 ID.AM-04 expects that "Inventories of services provided by suppliers are maintained". An **outsourcing register** is a record of an organisation's outsourcing arrangements with key details such as the service, provider, criticality, location and contract dates. Add two columns that most registers lack: the **hosting provider and location**, and the **key subcontractors**. Concentration then shows up as repeated entries.
2. **The BIA.** The dependency step (Lesson S08-L04) lists the suppliers behind each priority activity. If the same provider appears behind several activities with short MTDs, that is concentration.
3. **Due diligence questions.** Ask Tier 1 and Tier 2 suppliers which subcontractors store, process or access your data, where, and how the supplier assesses them. Refusal to name them is itself a finding.
4. **Contract notice duties.** Require suppliers to tell you before they add or change a subcontractor that handles your data or supports a critical service, so that the map stays current (monitoring, stage 5 of the lifecycle).

A simple concentration view for Gulf Meridian Bank might look like this:

| Critical service | Direct supplier | Hosting provider and region | MTD |
|---|---|---|---|
| Mobile banking | Qamar Ledger Cloud (fictional) | Ghayma Cloud (fictional), UAE region A | 8 hours |
| Card authorisation | In-house | Ghayma Cloud (fictional), UAE region A | 4 hours |
| Customer email notifications | Tanbeeh Messaging (fictional) | Ghayma Cloud (fictional), UAE region A | 24 hours |
| Corporate salary payments | In-house | Bank's own data centre | 24 hours |

Three of the four critical services depend on one provider in one region, including the two with the shortest MTDs. One of those dependencies arrives through a third party, so it would not appear if the bank looked only at its direct contracts.

## 4. Responding to concentration and fourth-party risk

These are risks like any other: they need a risk statement, an owner and a treatment decision (Session 04 and Session 05). Typical responses:

| Risk | Responses |
|---|---|
| Concentration | Measure it and report it to the risk committee; set a tolerance (for example a limit on how many critical services may share one region); use a second region or provider for the most critical services; keep and test an exit plan; agree in advance which services are restored first |
| Fourth party | Require disclosure of material subcontractors; require notice or approval before changes; include **flow-down clauses** so subcontractors meet the same obligations; ask the supplier for evidence of how it assesses its own suppliers; extend the right to audit where it matters |
| Both | Include critical suppliers and their key fourth parties in continuity exercises (CSF GV.SC-08); monitor news and threat intelligence about them; review at least annually and on change |

Some concentration cannot be removed at a sensible cost, especially market concentration. Then the honest answer is to make it visible, have the risk owner accept it within appetite, and strengthen continuity plans for the shared failure.

**Exit plans** are the last line of defence. CSF 2.0 GV.SC-10 asks that plans "include provisions for activities that occur after the conclusion of a partnership or service agreement". A tested exit plan for a concentrated provider answers: where would the data go, how long would the move take, who would do it, and what manual workaround runs in the meantime?

A **single point of failure** is a component whose failure alone stops a service, because nothing else can take over. Concentration risk is a single point of failure at the level of the whole organisation.

## GCC case

EDSA, a fictional UAE government entity, has moved three services to software-as-a-service suppliers over two years: the business licence portal (supplier A), the digital identity check (supplier B) and the payments gateway for government fees (supplier C). Each passed Tier 1 due diligence separately. In a new questionnaire round, all three suppliers name the same fictional cloud provider, Ghayma Cloud, in the same region. Supplier B also reveals that its identity-matching engine is licensed from a smaller fictional company, Ufuq Biometrics, which hosts it in a different country. B's contract does not mention subcontractors.

1. Identify the concentration risk and the fourth-party risk in this case. Write one risk statement for each using the course template from Session 04.
2. Why did three separate due diligence reviews not reveal the concentration?
3. Recommend two actions for each risk, and say who in EDSA should own the decision.

## Knowledge check

1. What is the difference between a third party and a fourth party?

Answer: A third party is an organisation you have a direct business relationship with, such as a supplier. A fourth party is a supplier of that third party, which you usually have no contract with and may not know about.

2. Why can concentration risk not be found by assessing each supplier on its own?

Answer: Concentration is a portfolio property: it appears only when several services or suppliers are compared and found to share a provider, location or technology. Each supplier on its own may be well controlled.

3. Name two contract clauses that help manage fourth-party risk.

Answer: Any two of: disclosure of material subcontractors; notice of, or approval for, changes of subcontractor; flow-down clauses; a right to audit that extends to subcontractors where needed.

## Key terms

- **Concentration risk** — Risk that arises when many critical services depend on the same third party, location or technology, so that one failure disrupts them all at once.
- **Fourth party** — A supplier of your supplier: a subcontractor or provider that your third party relies on to deliver its service to you.
- **Fourth-party risk** — Risk that arises from a third party's own suppliers and subcontractors, which the organisation does not contract with directly and often cannot see.
- **Flow-down clause** — A contract clause requiring a supplier to impose the same security and other obligations on its own subcontractors.
- **Outsourcing register** — A record of an organisation's outsourcing arrangements with key details such as the service, provider, criticality, location and contract dates.
- **Single point of failure** — A component whose failure alone stops a service, because nothing else can take over.

## Summary

- Concentration risk arises when many critical services share one supplier, location or technology; it is visible only across the portfolio.
- Fourth parties are your suppliers' suppliers; fourth-party risk is hard to see and hard to control because you have no direct contract.
- Find both by adding hosting and subcontractor columns to the supplier inventory or outsourcing register, using BIA dependencies and asking due diligence questions.
- Respond with disclosure, notice and flow-down clauses, diversification where justified, tested exit plans, and formal acceptance where concentration cannot sensibly be removed.
- **Practical takeaway:** for your most critical services, write down the provider and region underneath each supplier; if the same name appears more than once, take it to the risk owner.

## References

- NIST SP 800-161 Rev. 1 *Cybersecurity Supply Chain Risk Management Practices for Systems and Organizations*, May 2022 (updated November 2024), National Institute of Standards and Technology: https://csrc.nist.gov/pubs/sp/800/161/r1/upd1/final
- NIST CSWP 29 *The NIST Cybersecurity Framework (CSF) 2.0*, February 2024, National Institute of Standards and Technology: https://doi.org/10.6028/NIST.CSWP.29
- ISO/IEC 27036-3:2023 *Cybersecurity — Supplier relationships — Part 3: Guidelines for hardware, software, and services supply chain security*, ISO/IEC: https://www.iso.org/standard/82890.html
- Central Bank of the UAE, *Outsourcing Regulation for Banks*, Circular No. 14/2021: https://www.centralbank.ae/media/vvcmsuph/2021-05-31-outsourcing-reg-final_1.pdf
