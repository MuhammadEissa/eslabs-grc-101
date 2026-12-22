# S07-L01 — Legal obligations and voluntary frameworks

## Overview

A compliance list that mixes laws, regulator rules, contracts and voluntary standards without saying which is which leads to bad decisions. Teams spend effort on optional items while a legal deadline slips, or they tell the board they are "compliant" with a framework nobody requires. This lesson gives you a simple way to tell a legal obligation from a voluntary framework, and to see how a voluntary framework can still become binding.

## Learning objectives

- **GRC101-S07-O5** Distinguish a legal obligation from a voluntary framework

## 1. Where compliance obligations come from

Session 01 defined **compliance** as meeting the requirements that apply to the organisation: laws, regulations, contracts, and the standards and internal policies it has adopted. Each specific requirement is a **compliance obligation**: a specific requirement the organisation must meet (from law, regulation or contract) or has chosen to meet (from a voluntary standard or its own policy).

That definition already contains the split this lesson is about. Obligations come from five kinds of source:

| Source | What it is | GCC example used in this session |
|---|---|---|
| Law | Legislation passed or issued by the state, such as a federal decree-law | UAE Federal Decree-Law No. 45 of 2021 on the Protection of Personal Data (PDPL) |
| Regulation or regulator's rule | A binding rule issued by a **regulator**, a public body that a law empowers to make rules for a sector and enforce them | Central Bank of the UAE (CBUAE) Outsourcing Regulation for Banks; Department of Health – Abu Dhabi (DoH) ADHICS standard |
| Contract | An agreement the organisation has signed, which can require it to meet a standard | A card acquirer's merchant agreement requiring PCI DSS |
| Voluntary framework or standard | A published framework or standard an organisation chooses to adopt | ISO/IEC 27001:2022, NIST CSF 2.0, CIS Controls v8.1 |
| Internal policy | The organisation's own rules, approved by its leadership | Gulf Meridian Bank's Access Control Policy |

The first three create obligations the organisation **must** meet. The last two create obligations it has **chosen** to meet. The word "standard" on its own tells you nothing: ADHICS is called a standard and is mandatory for the health entities it covers, while ISO/IEC 27001 is a standard that nobody has to adopt unless something else requires it.

## 2. Legal obligation or voluntary framework: four tests

A **legal obligation** is a requirement the organisation must meet because a law, or a rule made under a law, applies to it; failing to meet it can lead to enforcement by a public authority. A **voluntary framework** is a published framework or standard that an organisation chooses to adopt; it becomes binding only through a contract, a regulator's rule or the organisation's own commitment.

To decide which one you are looking at, ask four questions. They are a course tool, not a legal test.

1. **Who issued it, and under what power?** A legislature, a ministry or a regulator acting under a law issues legal obligations. A standards body (ISO), a government agency publishing guidance for anyone to use (NIST), an industry body (the PCI Security Standards Council) or a not-for-profit (the Center for Internet Security) issues voluntary material.
2. **How does it bind us?** By law or regulation; by a contract we signed; or only by our own decision.
3. **Does it apply to us?** Every law and regulation has a scope: who and what it covers, and often what it excludes. A law that exists is not automatically a law that applies.
4. **What happens if we do not comply?** Regulatory sanctions, fines or loss of licence point to a legal obligation. Loss of a certificate, a contract penalty or a lost customer point to a contractual or voluntary one.

| Test | Legal obligation | Voluntary framework |
|---|---|---|
| Issuer | State or regulator acting under a law | Standards body, industry body, agency guidance |
| Binding mechanism | Law or regulation | Choice, unless a contract or rule makes it binding |
| Scope | Set by the law: who, what, where, exclusions | Set by the organisation: what it decides to cover |
| Consequence of failure | Enforcement: sanctions, fines, licence action | Loss of certificate, contract remedies, reputation |
| Can the organisation exclude parts? | Only where the law itself allows it | Often, with a justification (for example in a Statement of Applicability) |

Two examples from earlier sessions show the tests at work. The CBUAE Outsourcing Regulation for Banks (C 14/2021) is issued by the Central Bank under its law, says it applies "to all Banks operating in the UAE", and allows supervisory action and sanctions for violations: a legal obligation for a UAE bank. NIST CSF 2.0 is described by NIST as a voluntary framework: nobody in the UAE is penalised for not using it.

## 3. How a voluntary framework becomes binding

"Voluntary" does not mean "optional for us". A voluntary framework becomes binding in one of four ways.

- **A contract requires it.** The PCI Security Standards Council publishes PCI DSS, but it does not enforce it. Its own website says: "Whether an entity is required to comply with or validate compliance to a PCI SSC standard is at the discretion of organizations that manage compliance programs, such as a payment brand, acquirer, or other entity." A bank or merchant meets PCI DSS because its agreements with the card schemes or its acquirer say so. That is a **contractual obligation**: a requirement the organisation must meet because it has agreed to it in a contract.
- **A regulator refers to it.** A regulation can point to a standard. The CBUAE Outsourcing Regulation, for example, requires outsourcing agreements to establish data protection standards, "including any nationally recognised information assurance standards in the UAE". The standard then matters because the regulation says so.
- **A customer flows it down.** A government agency that must meet a national control set may write those controls into its suppliers' contracts. Saudi Arabia's Essential Cybersecurity Controls (ECC-2:2024), which you will meet in Lesson S07-L05, require covered entities to include clauses "Obligating the third party to apply the entity's cybersecurity requirements and policies" in third-party contracts. For the supplier, those controls arrive as a contract term.
- **The organisation commits to it.** If an organisation seeks ISO/IEC 27001 certification, the standard's requirements become mandatory for the scope it certifies. Session 06 quoted the standard: "Excluding any of the requirements specified in Clauses 4 to 10 is not acceptable when an organization claims conformity to this document." The choice to certify is voluntary; once made, the requirements bind the claim.

In the obligations register, record **both** the framework and the instrument that makes it binding. "PCI DSS v4.0.1 — binding through the acquiring agreement dated …" is useful. "PCI DSS — mandatory" is not, because it hides who can enforce it and what happens if it is not met.

## 4. Why the distinction matters

**Priorities.** When resources are tight, a legal obligation with a deadline normally comes before an improvement against a voluntary framework. That is not because frameworks are unimportant, but because the consequences of missing a legal duty are set by someone else.

**Flexibility.** With a voluntary framework, the organisation can usually tailor what it adopts, as you saw with the Statement of Applicability in Session 06. With a legal obligation, only the law can grant exceptions.

**Language in reports.** Say "compliant with" for obligations that are binding and assessed; say "aligned with" or "uses" for voluntary frameworks you follow without a formal claim. "We are compliant with NIST CSF" means little, because there is nothing to be compliant with; "our Target Profile is based on NIST CSF 2.0" is accurate.

**Who decides.** Whether a law applies, and what it requires of a specific organisation, is a legal question. The GRC analyst gathers the facts, maps the obligation and flags questions; the organisation's legal counsel gives the interpretation.

This course explains legal and regulatory obligations at foundation level so that you can recognise, record and track them. It is not legal advice; how a law applies to a specific organisation is a question for qualified legal counsel.

## 5. Recording the difference

The **compliance obligations register** from Session 01 is a record of the obligations that apply to the organisation, showing what each requires, who owns it, which controls meet it and how compliance is shown. Add three fields to make the legal-or-voluntary distinction visible:

| Field | Example entry |
|---|---|
| Obligation type | Law / Regulation / Regulator's standard / Contract / Voluntary framework / Internal policy |
| Binding mechanism | "CBUAE regulation under the Central Bank law"; "Acquiring agreement clause 12"; "Board decision to certify, 2025" |
| Enforced by | CBUAE; the acquiring bank; the certification body; internal audit |

These fields feed the cross-framework obligation map in Lesson S07-L06.

## GCC case

The Emirates Digital Services Authority (EDSA) is a fictional federal government authority that runs online services for residents. Its new compliance manager has inherited this list, titled "Mandatory requirements":

| Item | Note in the old list |
|---|---|
| UAE Information Assurance Standard (UAE Cyber Security Council) | "Mandatory" |
| ISO/IEC 27001:2022 | "Mandatory — we are certified" |
| NIST CSF 2.0 | "Mandatory — used in board reports" |
| PCI DSS v4.0.1 | "Mandatory — card payments for service fees go through our payment service provider" |
| EDSA Information Security Policy | "Mandatory" |
| Cloud hosting contract, security schedule | Not listed |

1. Apply the four tests to each item. Which are legal obligations, which are contractual, which are voluntary and which are internal?
2. EDSA's director says: "Let's drop ISO/IEC 27001 next year to save money; it is voluntary." What should the compliance manager check before agreeing?
3. Why should the cloud hosting contract's security schedule be on the list, and what type of obligation is it?

## Knowledge check

1. A colleague says, "PCI DSS is a law in the UAE because every bank must follow it." What is wrong with this statement?

Answer: PCI DSS is published by an industry body, the PCI Security Standards Council, which does not enforce it. Banks and merchants must meet it because their agreements with card schemes and acquirers require it, so it is a contractual obligation, not a law.

2. Name the four tests you can use to decide whether something is a legal obligation or a voluntary framework.

Answer: Who issued it and under what power; how it binds the organisation; whether it applies to the organisation (its scope); and what happens if the organisation does not comply.

3. Give two ways in which a voluntary framework can become binding on an organisation.

Answer: Any two of: a contract requires it; a regulator's rule refers to it; a customer flows it down through contract clauses; the organisation commits to it, for example by seeking certification.

## Key terms

- **Compliance** — Meeting the requirements that apply to the organisation: laws, regulations, contracts, and the standards and internal policies it has adopted.
- **Compliance obligation** — A specific requirement the organisation must meet (from law, regulation or contract) or has chosen to meet (from a voluntary standard or its own policy).
- **Compliance obligations register** — A record of the obligations that apply to the organisation, showing what each requires, who owns it, which controls meet it and how compliance is shown.
- **Contractual obligation** — A requirement the organisation must meet because it has agreed to it in a contract, such as meeting PCI DSS under an acquiring agreement.
- **Legal obligation** — A requirement the organisation must meet because a law, or a rule made under a law, applies to it; failing to meet it can lead to enforcement by a public authority.
- **Regulator** — A public body that a law empowers to make rules for a sector and to supervise and enforce them, such as a central bank or a health department.
- **Voluntary framework** — A published framework or standard that an organisation chooses to adopt; it becomes binding only through a contract, a regulator's rule or the organisation's own commitment.

## Summary

- Obligations come from laws, regulators' rules, contracts, voluntary frameworks and internal policy; the first three are must-meet, the last two are chosen.
- Four tests separate them: issuer and power, binding mechanism, scope, and consequence of failure.
- A voluntary framework becomes binding through a contract, a regulator's reference, a customer's flow-down or the organisation's own commitment such as certification.
- The distinction drives priorities, flexibility, the words used in reports and who interprets the requirement. This course is not legal advice.
- **Practical takeaway:** for every entry in your obligations register, record its type, the instrument that makes it binding and who enforces it.

## References

- ISO/IEC 27001:2022 *Information security, cybersecurity and privacy protection — Information security management systems — Requirements*, ISO/IEC: https://www.iso.org/standard/27001
- PCI DSS (overview and applicability), PCI Security Standards Council: https://www.pcisecuritystandards.org/standards/pci-dss/
- Outsourcing Regulation for Banks, C 14/2021, Central Bank of the UAE Rulebook: https://rulebook.centralbank.ae/en/rulebook/outsourcing-regulation-banks
- NIST Cybersecurity Framework (CSF) 2.0, CSWP 29, February 2024, National Institute of Standards and Technology: https://doi.org/10.6028/NIST.CSWP.29
- Essential Cybersecurity Controls (ECC-2:2024), National Cybersecurity Authority (Saudi Arabia): https://nca.gov.sa/en/regulatory-documents/controls-list/ecc
