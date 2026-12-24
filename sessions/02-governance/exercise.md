# Exercise 02 — RACI chart for a cloud encryption exception

## Objectives

By the end of this exercise you will be able to:

- **GRC101-S02-O3** Build a RACI chart for a security decision.
- **GRC101-S02-O2** Place board and management committees correctly in a security decision, using a delegation of authority.
- **GRC101-S02-O1** Justify which steps of the decision are governance and which are management.

Time: about 1 hour.

## Scenario

Gulf Meridian Bank is the fictional UAE bank you met in Session 01. Its structure:

- The **board** has a **board risk committee** and an **audit committee**.
- The **executive risk committee** is a management committee chaired by the chief executive. The CRO is its secretary.
- The **CISO** reports to the CRO. The CISO's team includes the information security risk team and owns the bank's security standards, including the cryptography standard.
- The **Head of IT Security Operations** reports to the COO and runs the security tools and the SOC.
- The **cloud project team** sits in IT, under the COO.
- The **Head of Compliance** maintains the compliance obligations register.
- **Internal audit**, led by the chief audit executive (CAE), reports functionally to the audit committee.

**The decision.** The Head of Digital Banking sponsors a project to move the bank's customer analytics platform to a cloud provider's analytics service. The bank's cryptography standard requires customer data in the cloud to be encrypted with keys that the bank manages in its own key management system. The provider's analytics service will support bank-managed keys only in a later release. Until then it can use only keys managed by the provider.

The Head of Digital Banking is the risk owner. She asks for a **three-month exception** to the cryptography standard so that the project can go live on time. She proposes compensating controls: extra monitoring of the provider's key access logs by the SOC, and a contract clause requiring the provider to support bank-managed keys within three months. After compensating controls, the information security risk team expects to rate the residual risk **High, within the board's risk appetite**.

**The bank's delegation of authority** (extract, fictional):

| Decision | Approved by |
|---|---|
| Exception to a security standard, residual risk Low, up to 12 months | The business head who owns the risk, after CISO review |
| Exception to a security standard, residual risk Medium, up to 6 months | The business head who owns the risk, after CISO review |
| Exception to a security standard, residual risk High, up to 3 months | Executive risk committee |
| Any exception longer than the limits above, and any exception or risk acceptance outside the board's risk appetite | Board risk committee |
| Material risk exceptions | Reported to the board risk committee quarterly by the CRO |

**Note:** In this exercise, treat this High risk as within the board's risk appetite. In Session 05, Gulf Meridian Bank uses stricter rules: every High risk is outside appetite, so only the board risk committee can accept it. You do not need that rule here.

The CRO asks you, a GRC analyst in the CISO's team, to prepare the RACI chart for this decision so that it can be attached to the bank's security governance charter as the model for future cloud exceptions.

## Instructions

1. Download the template (`S02-raci-template.csv`) from this lesson's resources. It lists 13 activities (A01–A13) in the order they happen and 10 roles as columns.
2. For each activity, assign the **A first**, using the delegation of authority above. Then assign R, C and I. Leave a cell blank if the role has no part.
3. Follow the rules from Lesson S02-L03: exactly one A per row, at least one R per row, C only where the role's input changes the result, and I where the role only needs to know.
4. Keep the chart consistent with the Three Lines Model from Session 01: the risk owner owns the risk, second-line roles advise and challenge, and internal audit stays independent.
5. Run the seven checks from Lesson S02-L03, section 5, on your finished chart, and write one line per check saying whether it passes.
6. For each activity, note in one word whether it is a **governance** or a **management** activity (Lesson S02-L01). If an activity is independent assurance, which is neither, say so and justify the label you choose.
7. Answer the five discussion questions below.
8. Copy the template from this session's practical ("Exercise 02 deliverable"), fill it in and submit it.

Write your own chart, check results and discussion answers.

### Worksheet

Roles: BRC = Board risk committee; AC = Audit committee; ERC = Executive risk committee; HDB = Head of Digital Banking; CRO; CISO; HITSO = Head of IT Security Operations; CPT = Cloud project team; HoC = Head of Compliance; IA = Internal audit (CAE).

| ID | Activity | BRC | AC | ERC | HDB | CRO | CISO | HITSO | CPT | HoC | IA |
|---|---|---|---|---|---|---|---|---|---|---|---|
| A01 | Raise the exception request with business justification and proposed expiry | | | | | | | | | | |
| A02 | Assess the risk of the exception and propose compensating controls | | | | | | | | | | |
| A03 | Challenge the risk assessment and rating, independently of the project | | | | | | | | | | |
| A04 | Check the regulatory and contractual obligations affected | | | | | | | | | | |
| A05 | Confirm that the compensating controls can be operated | | | | | | | | | | |
| A06 | Recommend approval or rejection to the decision body | | | | | | | | | | |
| A07 | Approve or reject the three-month exception | | | | | | | | | | |
| A08 | Record the exception in the exception register and the risk register | | | | | | | | | | |
| A09 | Implement and operate the compensating controls | | | | | | | | | | |
| A10 | Monitor the exception's conditions and expiry date; report status monthly | | | | | | | | | | |
| A11 | Report material risk exceptions, including this one, to the board quarterly | | | | | | | | | | |
| A12 | Give independent assurance on the exception process | | | | | | | | | | |
| A13 | At expiry, close the exception or decide whether to renew it | | | | | | | | | | |

### Discussion questions

1. Why is the Head of Digital Banking, the risk owner, not the A for approving this exception (A07)? Which document decides that?
2. The Head of Digital Banking first wanted a nine-month exception. Using the delegation of authority, who would have had to approve it, and which rows of your chart would change?
3. The cloud provider is not a column. Should it appear in the chart at all? Could it ever be the A for a row? Explain.
4. Which rows test segregation of duties? Show how your chart stops the same role from both assessing the risk and approving the exception.
5. Which elements of a security governance charter (Lesson S02-L05) should contain this RACI and the delegation-of-authority table?

## Deliverable checklist

Submit everything as text in the **Exercise 02 deliverable** practical.

- All 13 activities have exactly one A and at least one R.
- C and I assigned where needed, with no role consulted on every row without reason.
- Each activity labelled governance or management.
- The seven RACI checks run, with one line per check.
- All five discussion questions answered in two to five sentences each.
- No real employer names or real internal documents used.

## References

- Lessons S02-L01 (Governance versus management), S02-L02 (Boards and committees), S02-L03 (RACI) and S02-L05 (The security governance charter) in this session.
- *The NIST Cybersecurity Framework (CSF) 2.0*, NIST CSWP 29, 26 February 2024, National Institute of Standards and Technology: https://doi.org/10.6028/NIST.CSWP.29
- *Assurance and Advice in Support of Effective Governance: Three Lines Model*, Statement of Position, 8 July 2026, The Institute of Internal Auditors: https://www.theiia.org/globalassets/site/resources/statements-of-position/tlm_assurance_advice_support_effective_gov_en.pdf
