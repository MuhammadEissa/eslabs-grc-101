# S10-L03 — Reporting to the board on one page

## Overview

The board is where GRC information turns into decisions about appetite, money and priorities. Board members are busy, often not technical, and receive many reports. If your report does not tell them in two minutes what has changed, what it means and what you need from them, it will be skimmed. This lesson shows you how to write a one-page board report that board members actually use.

## Learning objectives

- **GRC101-S10-O2** Prepare a one-page board report

## 1. What the board needs, and why one page

Session 02 described the board's governance role with COBIT 2019's **Evaluate, Direct and Monitor (EDM)**: the board evaluates strategic options, directs management on the chosen options and monitors achievement. Board reporting serves the "monitor" part, and it feeds the next round of "evaluate" and "direct". NIST CSF 2.0 says the same thing in its Oversight category (GV.OV): results of risk management activities and performance "are used to inform, improve, and adjust the risk management strategy".

So a board report must help the board do three things:

1. **Understand the position**: are our top risks within appetite, and is the programme on track?
2. **Notice what has changed**: what is new, worse or better since last time, and why?
3. **Decide**: what decisions, approvals or support does management need from the board?

A **board report**, in GRC, is a short, decision-focused summary for the board or a board committee of the organisation's risk and compliance position against appetite, the programme's progress, significant issues and the decisions required. Detail belongs in the annexes and the management committee packs. The course standard is one page. The page limit is a discipline: it forces the writer to decide what matters. A 45-page report hands that decision to the reader, who usually decides to skim.

## 2. Structure of a one-page report

The course template, which you will use in the capstone, has seven blocks in a fixed order. The fixed order matters: board members learn where to look.

| # | Block | What to write | Length |
|---|---|---|---|
| 1 | Header | Organisation, committee, period, author role, date, classification | 1 line |
| 2 | Overall position | One or two sentences: the headline judgement and its direction of travel | 2 sentences |
| 3 | Decisions requested | Each decision in one line, with the recommendation and the deadline | 1–3 lines |
| 4 | Top risks against appetite | The top three to five risks: RAG against appetite, trend arrow, one-line reason, owner | Small table |
| 5 | Key indicators | Four to six KRIs and KPIs: value, threshold status, trend, short "so what" | Small table |
| 6 | Programme, compliance and assurance | Progress on the plan; significant audit findings and overdue actions; regulatory matters | 3–4 bullets |
| 7 | Outlook | What is coming next quarter: new obligations, major changes, planned tests | 1–2 bullets |

**Decisions come before detail.** If you need the board to approve a budget, accept a risk outside appetite or change a tolerance, say so at the top. Board members who read only the first five lines should still know what you are asking.

## 3. Writing it: from data to "so what"

Board members do not need the data; they need your judgement about the data, with enough evidence to trust it. Three habits make the difference.

**Every number gets a "so what".** Compare these two lines:

- Weak: "Critical vulnerabilities over 14 days: 11."
- Strong: "Critical vulnerabilities over 14 days: 11 (red, up from 4). Above tolerance because the cloud migration delayed patch windows; owner has a recovery plan to reach green by 15 December."

**Show trend and threshold, not only the value.** "88%" means nothing alone. "88% against a target of 95%, up from 61%" tells the board whether to worry.

**Use the board's language, not the tool's.** Talk about patients, customers, services, money, regulators and reputation. Replace "EDR coverage" with "laptops protected by our malware detection tool". Translate each risk into its consequence for an objective, the same cause, event and consequence logic as the risk statements from Session 04.

| Avoid | Prefer |
|---|---|
| Vanity metrics ("2.9 million attacks blocked") | KRIs and KPIs with thresholds and trends |
| Everything green, every quarter | An honest mix; explain amber and red |
| Lists of activities ("we ran 14 workshops") | Outcomes and their effect on risk |
| Acronyms and product names | Plain words about services and consequences |
| New bad news hidden in an annex | Bad news early, with the action and the date |
| "Security is improving" | "Two of five top risks are now within appetite, up from none in Q1" |

## 4. Honesty, independence and the three lines

A board report is an assurance document of a kind: the board relies on it. That brings responsibilities.

- **Do not soften the message.** If a top risk is beyond tolerance, the report says red, even when the risk owner is senior and uncomfortable. The CISO or Head of GRC should have the direct access to the committee chair that the governance charter from Session 02 provides.
- **Separate management's view from assurance.** Management's report says what management believes. Internal audit reports separately to the audit committee. A good management report quotes significant audit findings and the status of the agreed actions; it does not mark its own homework as "assured".
- **Be consistent.** Indicators, thresholds and risk ratings must match the risk register and the metric definition cards. A board member who finds a different number in an annex stops trusting the front page.
- **Be clear about data quality.** If an indicator's data is incomplete this quarter, say so in a short note. That is better than reporting a false green.

## 5. A worked example

Gulf Meridian Bank's Head of GRC reports to the board risk committee each quarter. An extract from the Q3 report:

```text
GULF MERIDIAN BANK - Board Risk Committee - Information and technology risk - Q3 2026
Prepared by: Head of GRC | Date: 14 Oct 2026 | Classification: Board confidential

OVERALL POSITION: Two of five top technology risks are within appetite (Q2: one).
Third-party risk has worsened and is now outside tolerance; recovery plan below.

DECISIONS REQUESTED
1. Approve funding for a second data centre link (recommended; needed by 30 Nov).
2. Note a time-limited risk acceptance for the treasury system MFA gap until 31 Mar 2027.

TOP RISKS vs APPETITE        Status  Trend  Why / owner
R-03 Privileged misuse, cards  Amber   Up     Reviews back on schedule; Head of Card Ops
R-07 Critical supplier outage  Red     Down   Cloud provider incident 2 Sep; COO
R-11 Ransomware, core banking  Amber   Same   Restore test passed; 2 servers unpatched; CIO
...
```

Notice what the extract does: the headline and the decisions are at the top; each risk has a status, a trend, a reason and an owner; and bad news (R-07) is visible on the front page with its owner.

## GCC case

The Emirates Digital Services Authority (EDSA), the course's fictional government entity, sends this "board update" on information security to its board's audit and risk committee. The full update is 38 slides. Slide 1 says:

> "Q3 was a very productive quarter for the Information Security Department. We completed 14 awareness workshops, deployed a new SIEM, blocked 3.4 million threats and updated 6 policies. Our ISO/IEC 27001 surveillance audit is planned for Q4. Overall security posture: GREEN."

Slide 31 notes that the national ID login service missed its availability tolerance twice in the quarter. Slide 36 notes that internal audit raised a high-rated finding on supplier access, with the action now 60 days overdue. The update asks for no decisions. A budget request for a second identity provider has been waiting for six months.

1. Using the seven-block structure, list four things wrong with slide 1 as the front page.
2. Rewrite the "overall position" and "decisions requested" blocks in no more than five lines.
3. The Director of Information Security says that reporting the overdue audit action as red "will embarrass the IT director". How should the report handle it, and why?

## Knowledge check

1. Why do decisions requested come near the top of the one-page report, before the detail?

Answer: Board members may read only the first few lines. Putting decisions first makes sure the board knows what it is being asked to approve or note, and by when, even if it skims the rest.

2. A report says "Patching compliance 92%". What two things would make this line useful to a board?

Answer: Any two of: the threshold or target and the RAG status; the trend since the last period; and a short "so what" with the owner and action if it is off target.

3. Should a management board report describe a control as "assured" because the GRC team checked it?

Answer: No. The GRC team is part of the second line, so its checks are management monitoring, not independent assurance. The report can quote internal audit's findings and the status of actions, but independent assurance comes from the internal audit function, which reports separately to the audit committee.

## Key terms

- **Board report** — A short, decision-focused summary for the board or a board committee of the organisation's risk and compliance position against appetite, the programme's progress, significant issues and the decisions required.
- **Evaluate, Direct and Monitor (EDM)** — The COBIT 2019 governance domain: the board evaluates strategic options, directs management on the chosen options and monitors achievement.
- **RAG status** — A red, amber or green rating that shows whether an indicator or item is within its target or tolerance (green), approaching a limit (amber) or beyond it (red).

## Summary

- The board report supports the board's monitor, evaluate and direct roles: position, change and decisions.
- Use one page and the seven blocks in a fixed order, with the overall position and the decisions requested at the top.
- Give every number a threshold, a trend and a "so what", in the language of services, patients, customers, money and regulators.
- Report honestly, keep management's view separate from internal audit's assurance, and keep numbers consistent with the register and metric cards.
- **Practical takeaway:** before you send any report upwards, read only its first five lines. If they do not say the position, what changed and what you need, rewrite them.

## References

- NIST CSWP 29 *The NIST Cybersecurity Framework (CSF) 2.0*, 26 February 2024, National Institute of Standards and Technology: https://doi.org/10.6028/NIST.CSWP.29
- NIST IR 8286r1 *Integrating Cybersecurity and Enterprise Risk Management (ERM)*, December 2025, National Institute of Standards and Technology: https://doi.org/10.6028/NIST.IR.8286r1
- COBIT 2019 Framework, ISACA: https://www.isaca.org/resources/cobit
- *Assurance and Advice in Support of Effective Governance: Three Lines Model*, IIA Statement of Position, July 2026, The Institute of Internal Auditors: https://www.theiia.org/en/resources/statements-of-position/
