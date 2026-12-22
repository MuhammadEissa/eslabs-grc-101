# S02-L04 — Aligning security strategy with business objectives

## Overview

A security strategy that lists tools ("buy a new SIEM, deploy EDR") will not win a board's support or survive a budget round. One that shows how security lets the organisation reach its own objectives, within the risk it has agreed to take, usually will. This lesson shows how to start from the business, using the NIST CSF 2.0 Govern function and COBIT's goals cascade, and how to keep the strategy aligned once it is running.

## Learning objectives

- **GRC101-S02-O4** Explain how security strategy aligns with business objectives

## 1. What a security strategy is

A **security strategy** is a plan, approved by leadership, that sets the security objectives, priorities, resources and roadmap needed to support the organisation's business objectives within its risk appetite. **Risk appetite** is the types and amount of risk an organisation is willing to accept in pursuit of its objectives; the board sets it.

A strategy usually covers three to five years and answers four questions:

1. **Where is the business going?** Its objectives, services, markets and obligations.
2. **Where is security today?** Current capabilities, main risks, gaps.
3. **Where does security need to be, and by when?** Security objectives and a target state.
4. **How will we get there and know it is working?** Initiatives, resources, roadmap and measures.

The first question comes first. A strategy that begins with question 3 is a wish list; a strategy that begins with question 1 is aligned.

## 2. Start from the business: NIST CSF 2.0 Govern

NIST CSF 2.0 places a **Govern** function at the centre of its other five functions (Identify, Protect, Detect, Respond, Recover), because it informs how the organisation implements them. The **Govern function (NIST CSF 2.0)** is the CSF 2.0 function under which the organisation's cybersecurity risk management strategy, expectations and policy are established, communicated and monitored. NIST says Govern "provides outcomes to inform what an organization may do to achieve and prioritize the outcomes of the other five Functions".

Govern has six categories:

| Category | ID | What it asks for, in short |
|---|---|---|
| Organizational Context | GV.OC | Understand the mission, stakeholders, obligations and dependencies |
| Risk Management Strategy | GV.RM | Set risk objectives, appetite and tolerance, and how risk decisions are made |
| Roles, Responsibilities, and Authorities | GV.RR | Make leadership accountable and roles clear (Lesson S02-L03) |
| Policy | GV.PO | Establish, communicate and enforce policy (Session 03) |
| Oversight | GV.OV | Use results to review and adjust the strategy |
| Cybersecurity Supply Chain Risk Management | GV.SC | Manage risks from suppliers (Session 08) |

For alignment, start with **GV.OC**. Its first outcome is that "the organizational mission is understood and informs cybersecurity risk management" (GV.OC-01). The other GV.OC outcomes ask you to understand stakeholders' needs and expectations, the legal, regulatory and contractual requirements, the critical services others depend on, and what the organisation itself depends on. Then **GV.RM** turns that context into risk management objectives "agreed to by organizational stakeholders" (GV.RM-01) and into risk appetite and tolerance statements (GV.RM-02).

In practice, before writing a single security objective, collect:

- the business strategy and the board's top objectives for the period;
- the critical services and the stakeholders who depend on them;
- the obligations (laws, regulators' rules, contracts) in the obligations register;
- the board-approved risk appetite;
- the top risks in the risk register.

## 3. COBIT's goals cascade

COBIT 2019 offers a structured way to link business goals to I&T work. The **goals cascade** is, in COBIT 2019, the translation of stakeholder needs into enterprise goals, then alignment goals, then priorities among governance and management objectives.

- An **enterprise goal** is, in COBIT 2019, a business-level goal derived from stakeholder needs, such as managed digital transformation programmes, that information and technology must support.
- An **alignment goal** is, in COBIT 2019, an I&T-related goal that links enterprise goals to the governance and management objectives that support them.

```text
Stakeholder needs (board, customers, regulators)
        |
        v
Enterprise goals          e.g. managed digital transformation programmes
        |
        v
Alignment goals           I&T-related goals that support them
        |
        v
Governance and management objectives to prioritise
                          e.g. EDM03, APO12, APO13, DSS05
```

*Course diagram based on ISACA's description of the COBIT 2019 goals cascade.*

COBIT provides standard lists of enterprise and alignment goals so that organisations do not invent their own wording. You do not have to use COBIT's lists to apply the idea. The point is the direction of travel: **every security objective should trace upwards to a business goal and a stakeholder need.** If it cannot, either the objective is unnecessary or the business goal is missing from your analysis.

## 4. A worked alignment at Gulf Meridian Bank

Gulf Meridian Bank's board has set three objectives for the next three years (fictional):

| Business objective | Security objective that supports it | Example initiatives | How progress is measured |
|---|---|---|---|
| Double the number of customers using the mobile app | Customers can trust digital channels: fraud and account takeover stay within appetite | Stronger customer authentication; fraud monitoring on mobile transactions | Account takeover cases per 10,000 active users (KRI); share of customers using strong authentication (KPI) |
| Move 60% of applications to cloud services | Cloud services meet the bank's security standards and the regulator's outsourcing rules from day one | Cloud security standard; security review in every migration; cloud configuration monitoring | Migrations completed with security sign-off (KPI); critical cloud misconfigurations open more than 7 days (KRI) |
| Keep payment services available at all times | Recover critical services within the agreed time after a cyber attack | Immutable backups; ransomware recovery exercise twice a year | Recovery time achieved in exercises versus target (KPI) |

Two measures appear in the table:

- A **key performance indicator (KPI)** is a measure of how well an activity or programme is achieving its objective, for example the share of migrations completed with security sign-off.
- A **key risk indicator (KRI)** is a measure that gives early warning that a risk is rising towards or beyond appetite, for example the number of critical cloud misconfigurations left open.

Sessions 05 and 10 develop KPIs and KRIs in depth.

Notice what is *not* in the table: "buy a SIEM". Tools appear inside initiatives only when they serve a security objective that serves a business objective.

## 5. Communicating the strategy up and down

NIST CSF 2.0 describes information flowing two ways "between executives who focus on the organization's priorities and strategic direction and managers" who manage specific cybersecurity risks, and between managers and the practitioners who run the technology. Executives "communicate expectations about risk appetite, accountability, and resources"; practitioners provide KPIs and KRIs back up the chain.

CSF 2.0 gives two tools for making the strategy concrete:

- **Current Profile (NIST CSF 2.0)** — The cybersecurity outcomes an organisation is currently achieving, or attempting to achieve, and how far each is achieved.
- **Target Profile (NIST CSF 2.0)** — The cybersecurity outcomes an organisation has selected and prioritised to achieve its risk management objectives; compared with the Current Profile to find gaps.

The gap between the two profiles becomes the strategy's roadmap. CSF 2.0 also offers four **Tiers** (Partial, Risk Informed, Repeatable, Adaptive) that describe how rigorous an organisation's cybersecurity risk governance and management practices are; a strategy might aim to move from Tier 2 to Tier 3, for example.

Tailor the message to the audience:

| Audience | What they need from the strategy |
|---|---|
| Board and its risk committee | How security supports the business objectives; top risks against appetite; investment needed and what it buys; three to five measures |
| Executives | Priorities, dependencies on their areas, resources and decisions needed |
| Managers and practitioners | The roadmap, standards and targets for their area |

## 6. Keeping the strategy aligned

Alignment is not a one-off. The Oversight category of CSF 2.0 expects that "cybersecurity risk management strategy outcomes are reviewed to inform and adjust strategy and direction" (GV.OV-01). Review the strategy:

- at least once a year, as part of the business planning cycle;
- after a major change: a new business objective, acquisition, new regulation or major incident;
- when measures show an objective is off track or a risk is persistently outside appetite.

Each review should ask whether the business objectives have changed, whether the security objectives still trace to them, and whether resources are still matched to the top risks.

## GCC case

Gulf Meridian Bank's new CISO presents a draft three-year security strategy to the executive committee. Its five priorities are: replace the SIEM, deploy a new email gateway, achieve ISO/IEC 27001 certification, hire six SOC analysts, and "mature security culture". There is no reference to the bank's business objectives, the risk appetite or the risk register. The chief executive says: "I can't tell which of these helps our mobile growth or the cloud programme, so I can't defend the budget to the board."

1. Using the four strategy questions in section 1, explain what is missing from the draft.
2. Pick two of the five priorities and rewrite each as a security objective that traces to one of the bank's business objectives in section 4.
3. Which NIST CSF 2.0 Govern categories should the CISO work through first to fix the draft, and why?

## Knowledge check

1. Which NIST CSF 2.0 Govern category is about understanding the mission, stakeholders, obligations and dependencies?

Answer: Organizational Context (GV.OC).

2. In COBIT 2019's goals cascade, what comes between enterprise goals and the governance and management objectives?

Answer: Alignment goals: the I&T-related goals that link enterprise goals to the objectives that support them.

3. A security initiative cannot be traced to any business objective or top risk. What should you do?

Answer: Question it. Either it is not needed now, or the analysis has missed a business objective, obligation or risk that justifies it; find which, and document the link or drop the initiative.

## Key terms

- **Alignment goal** — In COBIT 2019, an I&T-related goal that links enterprise goals to the governance and management objectives that support them.
- **Current Profile (NIST CSF 2.0)** — The cybersecurity outcomes an organisation is currently achieving, or attempting to achieve, and how far each is achieved.
- **Enterprise goal** — In COBIT 2019, a business-level goal derived from stakeholder needs, such as managed digital transformation programmes, that information and technology must support.
- **Goals cascade** — In COBIT 2019, the translation of stakeholder needs into enterprise goals, then alignment goals, then priorities among governance and management objectives.
- **Govern function (NIST CSF 2.0)** — The CSF 2.0 function under which the organisation's cybersecurity risk management strategy, expectations and policy are established, communicated and monitored.
- **Key performance indicator (KPI)** — A measure of how well an activity or programme is achieving its objective.
- **Key risk indicator (KRI)** — A measure that gives early warning that a risk is rising towards or beyond appetite.
- **Risk appetite** — The types and amount of risk an organisation is willing to accept in pursuit of its objectives; the board sets it.
- **Security strategy** — A plan, approved by leadership, that sets the security objectives, priorities, resources and roadmap needed to support the organisation's business objectives within its risk appetite.
- **Target Profile (NIST CSF 2.0)** — The cybersecurity outcomes an organisation has selected and prioritised to achieve its risk management objectives; compared with the Current Profile to find gaps.

## Summary

- A security strategy sets objectives, priorities, resources and a roadmap to support the business objectives within risk appetite; it starts from the business, not from tools.
- NIST CSF 2.0 Govern provides the starting points: Organizational Context (GV.OC) for the mission, stakeholders and obligations, and Risk Management Strategy (GV.RM) for objectives and appetite.
- COBIT 2019's goals cascade links stakeholder needs to enterprise goals, alignment goals and the objectives to prioritise.
- Current and Target Profiles turn the strategy into a gap-based roadmap; Oversight (GV.OV) keeps it aligned through regular review.
- **Practical takeaway:** for every security initiative, write one line that links it to a business objective and a measure. If you cannot write the line, the initiative is not yet justified.

## References

- *The NIST Cybersecurity Framework (CSF) 2.0*, NIST CSWP 29, 26 February 2024, National Institute of Standards and Technology: https://doi.org/10.6028/NIST.CSWP.29
- NIST CSF 2.0 Reference Tool, National Institute of Standards and Technology: https://csrc.nist.gov/Projects/cybersecurity-framework/Filters
- "Using COBIT 2019 to Plan and Execute an Organization Transformation Strategy", ISACA Industry News, 2020: https://www.isaca.org/resources/news-and-trends/industry-news/2020/using-cobit-2019-to-plan-and-execute-an-organization-transformation-strategy
- COBIT (framework hub), ISACA: https://www.isaca.org/resources/cobit
