# S06-L04 — CIS Controls v8.1 and Implementation Groups

## Overview

ISO/IEC 27001 tells you how to run a management system, and NIST CSF 2.0 tells you which outcomes to aim for. Neither tells an IT team which concrete things to do first on Monday morning. The CIS Controls fill that gap with a prioritised list of specific actions. This lesson explains how CIS Controls v8.1 is structured, how Implementation Groups set priorities, and where the CIS Controls fit alongside the other two frameworks.

## Learning objectives

- **GRC101-S06-O4** Explain CIS Controls and implementation groups
- **GRC101-S06-O1** Classify controls by type and category

## 1. What the CIS Controls are

The **CIS Controls** (CIS Critical Security Controls) are a prioritised set of specific defensive actions, called Safeguards, published by the Center for Internet Security (CIS) to defend against the most common cyber attacks. The current version is **v8.1**, which CIS describes as "an iterative update to v8". In CIS's own words, the Controls are "a prioritized set of CIS Safeguards to defend against the most prevalent cyber attacks".

Compared with the other two frameworks:

| | ISO/IEC 27001:2022 Annex A | NIST CSF 2.0 | CIS Controls v8.1 |
|---|---|---|---|
| Expressed as | Controls (what to have in place) | Outcomes (what should be true) | Safeguards (specific actions, often with a frequency) |
| Level of detail | Medium; guidance in ISO/IEC 27002 | High-level | Detailed and technical |
| Prioritisation | By your risk assessment | By your Target Profile | Built in, through Implementation Groups |
| Management system | Yes (clauses 4–10) | Govern function, but no management system | No |
| Certification | Yes (organisations) | No | Not covered in this course |

Version 8.1 changes matter for mapping:

- It added **Govern** as a security function, matching NIST CSF 2.0. CIS says it "Realigned NIST CSF security function mappings to match NIST CSF 2.0."
- It revised asset classes and Safeguard descriptions, and expanded its glossary.

## 2. The 18 Controls

v8.1 has 18 Controls, each a topic containing several Safeguards:

| # | Control | # | Control |
|---|---|---|---|
| 1 | Inventory and Control of Enterprise Assets | 10 | Malware Defenses |
| 2 | Inventory and Control of Software Assets | 11 | Data Recovery |
| 3 | Data Protection | 12 | Network Infrastructure Management |
| 4 | Secure Configuration of Enterprise Assets and Software | 13 | Network Monitoring and Defense |
| 5 | Account Management | 14 | Security Awareness and Skills Training |
| 6 | Access Control Management | 15 | Service Provider Management |
| 7 | Continuous Vulnerability Management | 16 | Application Software Security |
| 8 | Audit Log Management | 17 | Incident Response Management |
| 9 | Email and Web Browser Protections | 18 | Penetration Testing |

The order is deliberate: you cannot protect what you do not know you have, so inventories of assets and software come first.

## 3. Safeguards: the unit you map to

A **CIS Safeguard** is one specific, numbered action within a CIS Control, such as 5.3 "Disable Dormant Accounts". Each has an asset class, a security function and the Implementation Groups it belongs to. There are 153 Safeguards in v8.1.

An example from the CIS Controls Assessment Specification for v8.1:

| Field | Safeguard 5.3 |
|---|---|
| Title | Disable Dormant Accounts |
| Description | "Delete or disable any dormant accounts after a period of 45 days of inactivity, where supported." |
| Asset class | Users |
| Security function | Protect |
| Implementation Groups | IG1, IG2, IG3 |

Points to notice:

- **Safeguards are specific.** Many include a frequency or a threshold: 45 days for dormant accounts, quarterly account validation in 5.1, and quarterly backup recovery tests in 11.5. This makes them easy to test, and easy to fail. If your bank's standard differs, record the difference and the reason.
- **Each Safeguard has a security function.** It uses CSF function names (Govern, Identify, Protect, Detect, Respond, Recover), so 5.1 (inventory of accounts) is Identify, while 6.1 and 6.2 (access granting and revoking processes) are Govern. This is CIS's own classification. It is a useful hint for mapping, but it is not a CSF subcategory.
- **Cite Safeguards as "CIS v8.1 5.3"**, with the title. Safeguard numbers changed between versions (in v7.1, account management was a different Control number), so always state the version.

## 4. Implementation Groups: built-in prioritisation

An **Implementation Group (IG)** is one of three cumulative sets of CIS Safeguards, IG1, IG2 and IG3, that CIS defines to help an organisation prioritise according to its resources, risk and the sensitivity of its data.

| | IG1 | IG2 | IG3 |
|---|---|---|---|
| CIS description | "Essential cyber hygiene", "an emerging minimum standard of information security for all enterprises" | Builds on IG1; for an enterprise that "employs individuals who are responsible for managing and protecting IT infrastructure" | All the Controls and Safeguards; for an enterprise that "commonly employs security experts", where Safeguards "must abate targeted attacks from a sophisticated adversary" |
| Safeguards | 56 | 56 + 74 more = 130 | 130 + 23 more = all 153 |
| Typical fit | Small organisation, limited IT expertise, mainly commodity attacks | Multiple departments with different risk profiles, possibly regulatory burdens | Sensitive data or functions under regulatory oversight; attacks could harm the public |

Three rules to remember:

- **IGs are cumulative.** IG2 includes all of IG1; IG3 includes all of IG2. An organisation never "does IG2 instead of IG1".
- **IG1 is a floor, not a goal for a bank.** CIS calls IG1 the minimum for *all* enterprises. A UAE bank holding customer and card data, under regulatory oversight, will usually aim for IG3 for its critical systems, while making sure IG1 is complete everywhere first.
- **An IG is chosen, then justified.** Like a CSF Target Profile, the IG is a decision. Record who made it and why, in the risk register or the security strategy.

## 5. Where the CIS Controls fit in a GRC programme

GRC teams use the CIS Controls in four ways:

1. **As a baseline for technical controls.** When a control library says "privileged access is restricted", the CIS Safeguards give the concrete expectations: dedicated admin accounts (5.4), MFA for administrative access (6.5).
2. **To prioritise.** IG1 gives a defensible first list for a new or recovering programme.
3. **To test.** Thresholds such as 45 days and quarterly give a clear pass or fail in control testing.
4. **To map.** CIS publishes mappings from v8.1 to other frameworks, including NIST CSF 2.0 and ISO/IEC 27001:2022 (through its CIS Controls Navigator), and a CIS Controls v8.1 Informative Reference appears in NIST's CSF 2.0 resources.

Know the limits, too:

- **There are no physical security Safeguards.** Badge access to a data centre has no direct CIS v8.1 Safeguard; you will meet this gap in the lab.
- **Board-level governance is thin.** Risk appetite, board oversight and the management system come from ISO/IEC 27001 and CSF Govern.
- **Several frequencies are minimums written for typical enterprises.** A regulator's rule may be stricter, and then the stricter rule wins.

### Types and categories in the CIS Controls

Most Safeguards are technical (for example 7.3 automated OS patching) or administrative processes (for example 17.4 incident response process). Their types vary: 13.1 "Centralize Security Event Alerting" is detective; 6.5 "Require MFA for Administrative Access" is preventive; 11.2 "Perform Automated Backups" supports recovery. Don't confuse CIS's security function label with the control type. 14.1, the security awareness programme, is labelled Govern, but as a control it is directive and preventive.

## GCC case

Al Noor Health runs a large main hospital in Abu Dhabi and has just bought three small outpatient clinics. Each clinic has about 20 staff, a shared IT technician and no security staff. The clinics connect to the main hospital's EMR. The hospital's CISO proposes: "The clinics are small, so they only need IG1. The main hospital already does IG3."

Questions:

1. What does IG1 give the clinics, and why is it a sensible first step?
2. The clinics connect to the main EMR, which holds sensitive patient data. Why might IG1 not be enough for the connection points, even if it is acceptable for the clinics' own office IT?
3. Name two IG1 Safeguards you would check first in the clinics, and say what evidence you would ask for.

## Knowledge check

1. How many Controls and Safeguards does CIS Controls v8.1 have, and how many Safeguards are in IG1?

Answer: 18 Controls and 153 Safeguards; IG1 contains 56 Safeguards.

2. An organisation says it has "chosen IG2 instead of IG1 because it is more advanced". What is wrong?

Answer: IGs are cumulative. IG2 includes every IG1 Safeguard plus 74 more, so choosing IG2 means doing all of IG1 as well.

3. Which CIS v8.1 Safeguard would you map to a bank control that disables accounts not used for 45 days, and what is its security function in CIS?

Answer: Safeguard 5.3, Disable Dormant Accounts. CIS gives it the security function Protect.

## Key terms

- **CIS Controls** — The CIS Critical Security Controls: a prioritised set of specific defensive actions, called Safeguards, published by the Center for Internet Security (CIS) to defend against the most common cyber attacks; the current version is v8.1.
- **CIS Safeguard** — One specific, numbered action within a CIS Control, such as 5.3 "Disable Dormant Accounts"; each has an asset class, a security function and the Implementation Groups it belongs to.
- **Implementation Group (IG)** — One of three cumulative sets of CIS Safeguards (IG1, IG2, IG3) that CIS defines to help an organisation prioritise according to its resources, risk and the sensitivity of its data.

## Summary

- CIS Controls v8.1: 18 Controls and 153 Safeguards, each Safeguard with an asset class, a security function (now including Govern) and Implementation Groups.
- Implementation Groups are cumulative: IG1 has 56 Safeguards ("essential cyber hygiene"), IG2 adds 74, and IG3 adds 23 to cover all 153.
- CIS Safeguards are specific and testable, which makes them the most practical of the three frameworks for IT teams.
- CIS has no physical security Safeguards and little board-level governance; pair it with ISO/IEC 27001 and NIST CSF 2.0.
- **Practical takeaway:** when you inherit a programme, check IG1 completeness first. A bank that cannot evidence all 56 IG1 Safeguards has basic gaps, whatever its certificates say.

## References

- CIS Critical Security Controls v8.1, Center for Internet Security: https://www.cisecurity.org/controls/v8-1
- CIS Controls list (v8.1), Center for Internet Security: https://www.cisecurity.org/controls/cis-controls-list
- CIS Critical Security Controls Implementation Groups (v8 and v8.1), Center for Internet Security: https://www.cisecurity.org/controls/implementation-groups
- CIS Controls Assessment Specification for Controls v8.1, Center for Internet Security: https://cas.docs.cisecurity.org/en/latest/
- CIS Controls Navigator (v8.1 mappings), Center for Internet Security: https://www.cisecurity.org/controls/cis-controls-navigator
