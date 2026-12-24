# S02-L02 — Boards and committees for security oversight

## Overview

A board cannot oversee security by reading firewall logs, and a CISO cannot get a risk accepted by sending an email to a director. Between the two sits a set of committees, each with its own job and authority. This lesson shows you the typical structure in a GCC bank, hospital group or government entity, what each body should and should not do for security, and how information and decisions move between them.

## Learning objectives

- **GRC101-S02-O2** Describe board and committee structures for security oversight

## 1. What the board does for security

The board's job is oversight, not operation. For information security, that means the board, or a committee acting for it:

- **sets direction and appetite**: approves the information security risk appetite and the security strategy, and makes sure they support the business strategy;
- **approves the top-level policy** and the structures that carry it out, such as the security governance charter (Lesson S02-L05);
- **assigns authority and resources**: decides who in management is accountable for security and makes sure the programme is resourced;
- **monitors and challenges**: receives regular, reliable reports on security risk and performance, asks questions, and directs management to act when risk is outside appetite;
- **holds to account**: follows up whether agreed actions were delivered.

NIST CSF 2.0 expresses the same idea in its Govern function: "Organizational leadership is responsible and accountable for cybersecurity risk and fosters a culture that is risk-aware, ethical, and continually improving" (GV.RR-01). ISO/IEC 27001:2022, the international standard for an information security management system (ISMS), makes a similar demand of **top management** in its leadership clause (clause 5): leadership and commitment, an information security policy, and assigned roles, responsibilities and authorities.

**Accountability**, being answerable for an outcome, including for work delegated or outsourced to others, stays with the board. The board can delegate work to committees and authority to management, but it cannot delegate away its accountability for oversight.

## 2. Board committees

A **board committee** is a group of board members to which the board delegates part of its oversight work under a written charter, such as the audit committee or the risk committee; the board stays accountable. Committees exist because a full board meeting has no time to examine every topic in depth.

Each committee works under a **committee charter**: the approved document that sets out a committee's purpose, authority, membership, duties, meeting rules and reporting; also called terms of reference.

| Board committee | Main purpose | Typical security role |
|---|---|---|
| **Audit committee** | Oversees financial reporting, internal control and the internal audit function | Receives internal audit's reports on security controls; tracks overdue audit actions; oversees the relationship with the external auditor |
| **Risk committee** | Oversees the risk appetite, the risk management framework and the main risks | Recommends the security risk appetite to the board; reviews the top security risks, KRIs and material exceptions; receives the CISO's regular report |
| **Nomination and remuneration committee** (names vary) | Board and executive appointments and pay | Can link executive incentives to security and risk objectives |
| **Technology or cyber committee** (some organisations) | Deeper oversight of technology strategy and cyber risk | Reviews the security strategy and major programmes in more detail than the risk committee can |

Two design points matter:

- **Separate audit and risk oversight.** The audit committee oversees independent assurance; the risk committee oversees how risk is managed. Banking regulators typically expect banks to have both, for example under the Basel Committee's 2015 corporate governance principles for banks. If the same committee does both, its charter must make the two duties clear.
- **Members are directors.** Executives such as the CISO or the CRO attend to report and answer questions; they are not members of a board committee and do not vote.

This course explains legal and regulatory requirements at foundation level. It is not legal advice; check your regulator's current corporate governance rules for the committees your organisation must have.

## 3. Management committees

A **management committee** is a committee of executives and managers, not board members, that makes or recommends management decisions within delegated authority. Management committees sit below the board and its committees.

| Management committee | Typical chair | Typical security role |
|---|---|---|
| **Executive committee** | Chief executive | Approves management-level security decisions above individual executives' authority; agrees the security budget proposal before it goes to the board |
| **Executive (or management) risk committee** | Chief executive or CRO | Reviews risks across the organisation; approves risk acceptances above business heads' authority, within the board's risk appetite; prepares reports for the board risk committee |
| **Information security steering committee** | CRO, CIO, COO or a senior business executive | Coordinates security priorities across business and IT; resolves conflicts; tracks the security programme; recommends decisions upwards |
| **IT or technology steering committee** | CIO or COO | Prioritises IT projects; makes sure security requirements are built into them |

The **executive committee** is a management committee of the chief executive and senior executives that runs the organisation day to day within the authority the board has delegated. The **information security steering committee** is a management committee of senior business, IT, risk and security leaders that coordinates security priorities, resolves conflicts and recommends decisions to executives or the board.

Smaller organisations merge these. A 400-person government entity may have one management committee that covers risk, IT and security, which is fine provided its charter says what it decides and what it escalates.

The key difference between a board committee and a management committee is **who is overseeing whom**. A board committee oversees management; a management committee is management. A steering committee chaired by the CIO cannot give the board independent oversight of the CIO's own programme.

## 4. Who decides what: delegation of authority

The link between the board and management is the **delegation of authority**: a board-approved document that sets which roles or bodies may approve which decisions, and up to what limits. For security, it typically says who can approve policies and standards, budgets, risk acceptances and exceptions at each level of risk.

A simplified example from Gulf Meridian Bank:

| Decision | Approved by |
|---|---|
| Information security policy and risk appetite | Board, on the risk committee's recommendation |
| Security standards (for example the cloud security standard) | CISO, after the information security steering committee has reviewed them |
| Policy exception with a Low residual risk, up to 12 months | The business head who owns the risk |
| Policy exception with a Medium residual risk, up to 6 months | The business head who owns the risk |
| Policy exception with a High residual risk, up to 3 months | Executive risk committee |
| Any risk outside the board's risk appetite | Board risk committee only |

The thresholds above are the course's fictional example. Each organisation sets its own.

**Video correction:** The video for this lesson says that the executive risk committee accepts a High residual risk. That is true only for a policy exception within the board's risk appetite, for up to 3 months. Any risk outside the appetite goes to the board risk committee only. Where the video and this table differ, follow the table.

A delegation of authority does two jobs. It lets management act quickly within limits, and it guarantees that the decisions that matter most reach the board. Session 03 builds on this with the policy exception process, and Sessions 04 and 05 with risk acceptance.

## 5. Where the CISO sits and how security reaches the board

There is no single correct reporting line for the **chief information security officer (CISO)**, the senior manager who leads an organisation's information security programme. Each option has a trade-off:

| CISO reports to | Strength | Watch-out |
|---|---|---|
| Chief information officer (CIO) | Close to IT; quick to act | The CISO may be reluctant to challenge their own boss's projects |
| **Chief risk officer (CRO)**, the senior manager who leads the organisation's risk management function | Independent challenge of IT; security risk sits with other risks | Can be distant from operations; needs strong working ties with IT |
| Chief executive | High visibility and authority | The chief executive's time is limited |
| Chief operating officer (COO) | Close to operations | The same challenge problem as the CIO line, if IT also reports to the COO |

At Gulf Meridian Bank, as in Session 01, the CISO reports to the CRO, and the Head of IT Security Operations, who runs the security tools, reports to the COO. The CISO also has **direct access to the chair of the board risk committee**, which means the CISO can raise a concern with the board without the CRO's permission. That safeguard matters whatever the reporting line.

Security information then flows upwards in a predictable chain:

```text
SOC and control owners  ->  CISO  ->  Information security steering committee
        ->  Executive risk committee  ->  Board risk committee  ->  Board
Internal audit reports on security  ->  Audit committee  ->  Board
```

Decisions and direction flow back down the same chain. Lesson S02-L04 covers what the information should contain.

## GCC case

Al Noor Health's board has nine directors and an audit committee, but no risk committee. Security matters are handled by an information security steering committee chaired by the chief information officer (CIO). The CISO reports to the CIO. The steering committee approves security risk acceptances of any size, including one last month that left a critical patient-records risk outside the board's appetite for a year. The board receives an annual security presentation from the CIO.

1. Which oversight problems can you see in this structure?
2. Propose two changes to the committee structure and one change to the CISO's position.
3. Which body should have decided last month's risk acceptance, and why?

## Knowledge check

1. What is the main difference between a board risk committee and an executive risk committee?

Answer: The board risk committee is made up of directors and oversees management on the board's behalf. The executive risk committee is a management committee of executives that manages risk within delegated authority and reports to the board risk committee.

2. Gulf Meridian Bank's CRO wants to join the board risk committee as a voting member "so that the committee hears the risk view directly". Is that good practice?

Answer: No. Board committee members are directors; the CRO should attend and report but not vote, because the committee oversees the CRO's own function.

3. What does a delegation of authority achieve for security decisions?

Answer: It sets which role or body may approve which security decisions and up to what limit, so management can act quickly within limits and the most serious decisions, such as accepting risk outside appetite, reach the board.

## Key terms

- **Accountability** — Being answerable for an outcome, including for work delegated or outsourced to others; it stays with the person or body that holds it.
- **Audit committee** — A board committee that carries out set governance duties, including oversight of the internal audit function.
- **Board committee** — A group of board members to which the board delegates part of its oversight work under a written charter, such as the audit committee or the risk committee; the board stays accountable.
- **Chief information security officer (CISO)** — The senior manager who leads an organisation's information security programme.
- **Chief risk officer (CRO)** — The senior manager who leads the organisation's risk management function.
- **Committee charter** — The approved document that sets out a committee's purpose, authority, membership, duties, meeting rules and reporting; also called terms of reference.
- **Delegation of authority** — A board-approved document that sets which roles or bodies may approve which decisions, and up to what limits.
- **Executive committee** — A management committee of the chief executive and senior executives that runs the organisation day to day within the authority the board has delegated.
- **Information security steering committee** — A management committee of senior business, IT, risk and security leaders that coordinates security priorities, resolves conflicts and recommends decisions to executives or the board.
- **Management committee** — A committee of executives and managers, not board members, that makes or recommends management decisions within delegated authority.

## Summary

- The board oversees security: it sets direction and appetite, approves top-level policy and structures, assigns authority and resources, and monitors and challenges. It keeps accountability even when it delegates.
- Board committees (audit, risk and sometimes technology) do the detailed oversight under written charters; executives attend but are not members.
- Management committees (executive, executive risk, information security steering) are management: they decide or recommend within delegated authority.
- A delegation of authority sets who approves which security decisions and makes sure risk outside appetite reaches the board.
- **Practical takeaway:** for any security decision, find the body named in the delegation of authority; if nobody is named, or a management committee is overseeing itself, you have found a governance gap.

## References

- *The NIST Cybersecurity Framework (CSF) 2.0*, NIST CSWP 29, 26 February 2024, National Institute of Standards and Technology: https://doi.org/10.6028/NIST.CSWP.29
- ISO/IEC 27001:2022 *Information security, cybersecurity and privacy protection — Information security management systems — Requirements*, ISO: https://www.iso.org/standard/27001
- *Corporate governance principles for banks*, Guidelines, July 2015, Basel Committee on Banking Supervision: https://www.bis.org/bcbs/publ/d328.htm
- *Assurance and Advice in Support of Effective Governance: Three Lines Model*, Statement of Position, 8 July 2026, The Institute of Internal Auditors: https://www.theiia.org/globalassets/site/resources/statements-of-position/tlm_assurance_advice_support_effective_gov_en.pdf
