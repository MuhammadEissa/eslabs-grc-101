# S02-L05 — The security governance charter

## Overview

Everything in this session, from the governance and management split to committees, decision rights and strategy, has to be written down somewhere that the board has approved, or it is only a habit. That document is the security governance charter. This lesson lists what a good charter contains, links each part to the frameworks you have met, and shows the mistakes that make a charter useless.

## Learning objectives

- **GRC101-S02-O5** Outline the contents of a security governance charter
- **GRC101-S02-O2** Describe board and committee structures for security oversight

## 1. What a security governance charter is

A **security governance charter** is a board- or committee-approved document that sets the purpose, authority, scope, structures, roles, decision rights, reporting and review of an organisation's information security governance. It answers one question for anyone who reads it: *who is allowed to decide what about security here, and how will the board know it is working?*

It is easy to confuse with three other documents:

| Document | What it does | Approved by |
|---|---|---|
| **Security governance charter** | Sets up the governance arrangements for security: structures, mandates, decision rights, reporting | Board or board risk committee |
| **Information security policy** | States management's intent and rules on security that everyone in scope must follow | Board or senior management, per the delegation of authority |
| **Committee charter** | Sets one committee's purpose, authority, membership, duties, meeting rules and reporting | The body that creates the committee |
| **Internal audit charter** | Sets internal audit's mandate, independence and reporting lines | Board, usually through the audit committee |

A **policy** is a short, formal statement of management's intent and rules on a topic, approved at a senior level, that everyone in scope must follow. The charter is one level above: it says who may write, approve and enforce that policy. Some organisations put the security governance charter and the information security policy in one document; that works if the governance sections are clearly marked and approved at board level.

A **committee charter**, the approved document that sets out a committee's purpose, authority, membership, duties, meeting rules and reporting (also called terms of reference), is often attached to the security governance charter for each security committee it sets up, such as the information security steering committee.

## 2. What goes in it

No standard prescribes a fixed list of charter contents. The twelve elements below are the course's checklist, built from the governance outcomes in NIST CSF 2.0 and COBIT 2019. A good charter for a mid-sized organisation fits in four to eight pages.

| # | Element | What to write | Example (Gulf Meridian Bank) |
|---|---|---|---|
| 1 | Purpose | Why security governance exists here, linked to business objectives | "To make sure information security supports the bank's strategy within the board's risk appetite" |
| 2 | Authority and mandate | Who approved the charter and under what power | "Approved by the board on the risk committee's recommendation" |
| 3 | Scope | Organisation units, subsidiaries, information, systems and third parties covered | All entities, including outsourced and cloud services |
| 4 | Principles | A few guiding rules | "Risk owners are in the business"; "Security is designed in, not added on" |
| 5 | Governance structure | Bodies involved and how they relate, with a diagram | Board, risk committee, audit committee, executive risk committee, information security steering committee |
| 6 | Roles and responsibilities | What each key role does | Board, CEO, CRO, CISO, CIO, COO, business heads, internal audit |
| 7 | Decision rights and escalation | Who approves what, with thresholds; a RACI for key decisions | Delegation-of-authority table; RACI for risk acceptance |
| 8 | Reporting and information | Who reports what, to whom, how often, with which measures | CISO reports to the risk committee quarterly with KRIs |
| 9 | Independence and access | Safeguards for objective challenge | CISO's direct access to the risk committee chair |
| 10 | Links to other frameworks | Policy set, risk management framework, internal audit charter | "Security risks are managed under the enterprise risk management framework" |
| 11 | Performance and review of governance | How the governance arrangements themselves are evaluated | Annual self-assessment by the steering committee |
| 12 | Charter review and approval | Owner, review frequency, version history | CISO owns; reviewed annually; board approves changes |

## 3. Anchoring the charter in frameworks

Each element supports a governance outcome you have already met. Citing the frameworks shows auditors and regulators that the charter is not improvised.

| Framework outcome | Charter elements that address it |
|---|---|
| NIST CSF 2.0 GV.RR-01: leadership "is responsible and accountable for cybersecurity risk" | 2 Authority, 6 Roles |
| NIST CSF 2.0 GV.RR-02: roles, responsibilities and authorities "established, communicated, understood, and enforced" | 6 Roles, 7 Decision rights |
| NIST CSF 2.0 GV.RR-03: adequate resources | 6 Roles (the board's duty to resource) |
| NIST CSF 2.0 GV.PO: policy established, communicated and enforced | 10 Links to the policy set |
| NIST CSF 2.0 GV.OV-01: strategy outcomes "reviewed to inform and adjust strategy and direction" | 8 Reporting, 11 Performance review |
| COBIT 2019 EDM domain: evaluate, direct, monitor | 5 Structure, 7 Decision rights, 8 Reporting |
| ISO/IEC 27001:2022 clause 5 (Leadership): top management leadership, policy, roles and authorities | 2, 6, 7 and 10 |

## 4. Writing, approving and maintaining it

- **Draft:** usually the CISO's team, as a second-line role, with the CRO, legal and the company secretary (the officer who supports the board and keeps its records).
- **Consult:** business heads, the CIO and COO, and internal audit for advice (not approval, to keep internal audit independent).
- **Approve:** the board or the board committee to which the board has delegated it. A charter approved only by the CISO's own management line gives the CISO no authority over anyone else.
- **Communicate:** to all executives and managers named in it; publish the summary internally.
- **Review:** at least annually and after any major change, such as a reorganisation, a merger or a new regulator requirement.

## 5. Common mistakes

1. **No decision rights.** The charter lists committees but never says what each one may approve. Fix: include the delegation-of-authority table and the RACI for key decisions.
2. **The CISO accountable for everything.** "The CISO is responsible for information security" makes security an IT problem and lets risk owners off the hook. Fix: state that business heads own their risks and the CISO provides expertise, standards, monitoring and challenge.
3. **Management overseeing itself.** The only body named is a steering committee chaired by the CIO. Fix: name the board committee that oversees security.
4. **No reporting cycle.** The charter says the board "will be kept informed". Fix: state who reports, what, to whom and how often.
5. **Never reviewed.** The charter still names roles that no longer exist. Fix: an owner, an annual review date and version control.
6. **A copy of a framework.** Long extracts from COBIT or ISO standards, with nothing specific to the organisation. Fix: cite frameworks briefly; write the organisation's own arrangements.

## GCC case

EDSA's information security manager has drafted a "Security Governance Charter". It contains these sections, in full:

```text
1. Purpose: To protect EDSA's information assets.
2. Responsibility: The Information Security Manager is responsible for all
   aspects of information security at EDSA.
3. Committee: An IT Security Committee, chaired by the Head of IT, meets
   when required.
4. Standards: EDSA follows ISO/IEC 27001 and NIST CSF 2.0.
5. Approval: Approved by the Head of IT.
```

1. Which of the twelve elements in section 2 are missing or weak?
2. Rewrite section 2 so that it reflects the Three Lines Model and puts risk ownership in the right place.
3. Who should approve the charter, and which body should oversee security at EDSA?

## Knowledge check

1. Name five elements a security governance charter should contain.

Answer: Any five of: purpose; authority and mandate; scope; principles; governance structure; roles and responsibilities; decision rights and escalation; reporting and information; independence and access; links to other frameworks; performance and review of governance; charter review and approval.

2. What is the difference between a security governance charter and an information security policy?

Answer: The charter sets up who governs security: structures, mandates, decision rights and reporting. The policy states the rules on security that everyone in scope must follow.

3. Why should internal audit be consulted on the charter but not approve it?

Answer: Internal audit can advise on control and governance design, but approving the charter would make it part of management's decision and create a self-review threat when it later audits security governance.

## Key terms

- **Committee charter** — The approved document that sets out a committee's purpose, authority, membership, duties, meeting rules and reporting; also called terms of reference.
- **Delegation of authority** — A board-approved document that sets which roles or bodies may approve which decisions, and up to what limits.
- **Policy** — A short, formal statement of management's intent and rules on a topic, approved at a senior level, that everyone in scope must follow.
- **Security governance charter** — A board- or committee-approved document that sets the purpose, authority, scope, structures, roles, decision rights, reporting and review of an organisation's information security governance.

## Summary

- A security governance charter, approved by the board or a board committee, sets out who may decide what about security and how the board will know it is working.
- It differs from the information security policy (the rules), committee charters (one committee each) and the internal audit charter (internal audit's mandate).
- The course's twelve elements: purpose, authority, scope, principles, structure, roles, decision rights and escalation, reporting, independence and access, links, performance review, and charter review.
- Each element supports governance outcomes in NIST CSF 2.0 Govern (GV.RR, GV.PO, GV.OV), COBIT 2019 EDM and ISO/IEC 27001:2022 clause 5.
- **Practical takeaway:** test any charter with three questions: who decides, who reports what to whom and how often, and who approved this document? If any answer is vague, the charter needs work.

## References

- *The NIST Cybersecurity Framework (CSF) 2.0*, NIST CSWP 29, 26 February 2024, National Institute of Standards and Technology: https://doi.org/10.6028/NIST.CSWP.29
- COBIT (framework hub), ISACA: https://www.isaca.org/resources/cobit
- ISO/IEC 27001:2022 *Information security, cybersecurity and privacy protection — Information security management systems — Requirements*, ISO: https://www.iso.org/standard/27001
- ISO/IEC 27014:2020 *Information security, cybersecurity and privacy protection — Governance of information security*, ISO: https://www.iso.org/standard/74046.html
