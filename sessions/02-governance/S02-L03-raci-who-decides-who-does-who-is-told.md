# S02-L03 — RACI: who decides, who does, who is told

## Overview

Most governance failures are not caused by a missing control but by a missing decision: everyone assumed someone else would approve, act or tell the regulator. A RACI chart is the simplest tool for preventing that. This lesson teaches you to build one for a security decision, check it for the common faults, and link it to the decision rights and committees from Lesson S02-L02.

## Learning objectives

- **GRC101-S02-O3** Build a RACI chart for a security decision

## 1. Decision rights and why RACI helps

**Decision rights** are the defined authority of a person or body to make a particular decision, including its limits and when it must escalate. The delegation of authority from Lesson S02-L02 sets decision rights at a high level ("the executive risk committee approves policy exceptions with a High residual risk that is within the board's risk appetite"). Real decisions, though, involve many steps and many people: someone prepares the analysis, someone checks it, someone has to be asked, someone has to be told.

A **RACI chart** is a matrix that assigns, for each activity or decision, which roles are Responsible, Accountable, Consulted and Informed. RACI is a widely used management practice rather than a requirement of any one standard, but frameworks expect what it delivers. NIST CSF 2.0 asks that "roles, responsibilities, and authorities related to cybersecurity risk management are established, communicated, understood, and enforced" (GV.RR-02), and one of NIST's implementation examples for that outcome is to "document who is responsible and accountable for cybersecurity risk management activities and how those teams and individuals are to be consulted and informed". That is a RACI.

## 2. The four letters

| Letter | Meaning | Communication | How many per activity |
|---|---|---|---|
| **R** Responsible | Does the work | Does it | At least one; can be several |
| **A** Accountable | Answers for the outcome; approves or decides | Signs off | **Exactly one** |
| **C** Consulted | Gives views before the work is finished or the decision taken | Two-way | As few as needed |
| **I** Informed | Is told about progress or the outcome | One-way | As few as needed |

Formal definitions for this course:

- **Responsible (R)** — In a RACI chart, a role that does the work to complete the activity; there can be more than one.
- **Accountable (A)** — In a RACI chart, the one role that answers for an activity's outcome and has the authority to approve or decide it; each activity has exactly one.
- **Consulted (C)** — In a RACI chart, a role whose views are sought before the activity is completed or the decision is taken: two-way communication.
- **Informed (I)** — In a RACI chart, a role that is told about progress or the outcome after the fact: one-way communication.

The "A" in RACI is a narrower idea than **accountability** in general (being answerable for an outcome, including for work delegated or outsourced to others). The board is always ultimately accountable for oversight, but it is not the "A" for every activity in a security process. The "A" is the role with the decision right for that specific activity.

One role can hold both R and A on the same row, written "A/R", when the same person does the work and answers for it, for example a CISO who personally writes a short report. Use it sparingly for decisions: when the person who prepares a decision also approves it, there is no second pair of eyes.

## 3. Building a RACI step by step

1. **Name the decision and its trigger.** For example: "Annual update of the information security policy".
2. **Break it into activities**, in order, each starting with a verb: draft, assess, consult, recommend, approve, record, communicate, monitor, assure. Six to fifteen rows is usually right.
3. **List the roles as columns.** Use roles or bodies, not people's names, so the chart survives staff changes. Include committees where they decide.
4. **Assign the A first**, using the delegation of authority. If nobody has the decision right, stop and escalate: you have found a governance gap, not a RACI problem.
5. **Assign R, then C, then I.** Ask "who must do it?", "whose input changes the result?", "who needs to know?".
6. **Check rows and columns** (section 5) and get the chart approved by whoever owns the process.

### Worked example: EDSA's annual policy update

The Emirates Digital Services Authority (EDSA), the fictional federal entity from Session 01, updates its information security policy each year. Its board has an audit committee; a management committee chaired by the Director-General handles risk, IT and security; and an information security manager sits in the strategy office.

| Activity | Board | Audit committee | Director-General | Management committee | Information security manager | Legal | Department directors | Internal audit | All staff |
|---|---|---|---|---|---|---|---|---|---|
| 1. Draft the updated policy | | | | | A/R | C | C | | |
| 2. Check the draft against legal and regulatory requirements | | | | | A | R | | | |
| 3. Review the draft and recommend it for approval | | | A | R | C | | C | | |
| 4. Approve the policy | A | | R | | | | | I | |
| 5. Publish and communicate the policy | | | A | | R | | R | | I |
| 6. Confirm staff have read the policy | | | | | A | | R | | R |
| 7. Give independent assurance on policy compliance | | I | | | C | | C | A/R | |

How to read some of the choices:

- **Row 4**: the board approves the top-level policy (governance), so the board is the A. The Director-General is R because the Director-General presents the policy and answers the board's questions.
- **Row 3**: the management committee does the review (R) and the Director-General, as chair, answers for its recommendation (A).
- **Row 7**: internal audit is A/R for its own assurance work and only "I" or nothing on management activities. Internal audit is not the A or R for drafting or approving the policy; otherwise it would later be auditing its own work, a self-review threat.

## 4. RACI and the Three Lines Model

A RACI chart should match the roles from Session 01:

- The **first line** (management) is usually R and A for operating controls and owning risk decisions within its authority.
- **Second-line roles**, such as the CISO's team at Gulf Meridian Bank, are typically R for drafting policy and standards, and C on business risk decisions, where they give expertise and challenge. They should not be the A for accepting a business risk they do not own.
- **Internal audit** is A/R only for its own assurance and advice work; elsewhere it is I, or C for advice without taking the decision.
- The **board and its committees** are the A only for decisions reserved to them, such as policy approval, risk appetite and risks outside appetite. Otherwise they are I.

RACI also supports **segregation of duties**, splitting a task between different people so that no one person can both carry out and approve, or both do and check, the same activity. If the same role is R for a risk assessment and A for accepting the resulting risk, ask whether a second role should challenge or approve it.

## 5. Checking a RACI: common faults

| Check | Fault it catches | Fix |
|---|---|---|
| Every row has exactly one A | Two As ("joint accountability") or no A | Pick the role with the decision right; record the other as C |
| Every row has at least one R | A decision nobody prepares | Assign the doer |
| The A has the decision right | The CISO "accepts" a High business risk the delegation reserves for a committee | Move the A to the body in the delegation of authority |
| Not too many Cs | Everyone consulted, nothing decided | Keep C for roles whose input changes the result; downgrade others to I |
| Columns are balanced | One role is R on every row (bottleneck) or a role has no letters (remove it) | Redistribute work, or remove the column |
| Escalation is visible | The chart ignores what happens when the risk exceeds a threshold | Add a conditional row: "If rated Critical, escalate to the board risk committee" |
| Independent roles stay independent | Internal audit is R or A on a management activity | Change to C or I, and note it as advisory if needed |

**Escalation** means passing a decision or issue to a higher level of authority because it exceeds the current level's decision rights or tolerance. A good RACI makes escalation a row, not an afterthought.

## GCC case

During a ransomware incident last year, Al Noor Health took eight hours to decide whether to disconnect its patient records system from the network. Afterwards, it drafted this RACI for the decision "Isolate a critical clinical system during a cyber incident":

| Activity | CEO | Chief medical officer | CIO | CISO | Incident response lead | Board | Communications |
|---|---|---|---|---|---|---|---|
| Assess the incident and recommend isolation | C | C | C | A | R | C | C |
| Decide to isolate the system | A | A | R | C | | A | |
| Isolate the system | | | A | | R | | |
| Tell clinical staff and switch to downtime procedures | | R | | | | | |
| Report the incident to the board | | | | R | | I | |

1. List at least four faults in this chart, using the checks in section 5.
2. Who should be the single A for "Decide to isolate the system", and why? Who should be consulted?
3. Why does involving the board in the decision during the incident create a problem, and what role should the board have instead?

## Knowledge check

1. Why must each activity have exactly one A?

Answer: So that one role clearly answers for the outcome and has the authority to decide. Two As lead to delay or to each assuming the other decided; no A means nobody decides.

2. Gulf Meridian Bank's draft RACI for "approve the cloud security standard" shows the CISO as R, the CRO as C, the information security steering committee as C, the board as A and all IT staff as C. Name two faults.

Answer: The board is the A for a standard, which the delegation of authority gives to the CISO (after steering committee review), so the board should at most be I. Consulting all IT staff is too broad: consult representatives and inform the rest.

3. What is the difference between C and I?

Answer: C is two-way: the role's views are sought before the work is finished or the decision is taken. I is one-way: the role is told about progress or the outcome.

## Key terms

- **Accountable (A)** — In a RACI chart, the one role that answers for an activity's outcome and has the authority to approve or decide it; each activity has exactly one.
- **Consulted (C)** — In a RACI chart, a role whose views are sought before the activity is completed or the decision is taken: two-way communication.
- **Decision rights** — The defined authority of a person or body to make a particular decision, including its limits and when it must escalate.
- **Escalation** — Passing a decision or issue to a higher level of authority because it exceeds the current level's decision rights or tolerance.
- **Informed (I)** — In a RACI chart, a role that is told about progress or the outcome after the fact: one-way communication.
- **RACI chart** — A matrix that assigns, for each activity or decision, which roles are Responsible, Accountable, Consulted and Informed.
- **Responsible (R)** — In a RACI chart, a role that does the work to complete the activity; there can be more than one.
- **Segregation of duties** — Splitting a task between different people so that no one person can both carry out and approve, or both do and check, the same activity.

## Summary

- A RACI chart turns decision rights into a clear list of who does, who decides, who is asked and who is told for each step of a decision.
- R does the work (one or more); A answers and decides (exactly one); C is two-way; I is one-way.
- Assign the A from the delegation of authority; if no one has the decision right, escalate the gap.
- Keep the chart consistent with the Three Lines Model: the first line owns risk decisions within its authority, second-line roles advise and challenge, internal audit stays independent, and the board is A only for decisions reserved to it.
- **Practical takeaway:** after drawing any RACI, run the seven checks in section 5. Most charts fail at least one, usually two As on the key decision or an A without the authority.

## References

- *The NIST Cybersecurity Framework (CSF) 2.0*, NIST CSWP 29, 26 February 2024, National Institute of Standards and Technology: https://doi.org/10.6028/NIST.CSWP.29
- *NIST Cybersecurity Framework 2.0: Implementation Examples*, February 2024, National Institute of Standards and Technology: https://www.nist.gov/system/files/documents/2024/02/21/CSF%202.0%20Implementation%20Examples.pdf
- *Assurance and Advice in Support of Effective Governance: Three Lines Model*, Statement of Position, 8 July 2026, The Institute of Internal Auditors: https://www.theiia.org/globalassets/site/resources/statements-of-position/tlm_assurance_advice_support_effective_gov_en.pdf
