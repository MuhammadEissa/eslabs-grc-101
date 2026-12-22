# S01-L01 — What GRC is and why organisations need it

## Overview

Every organisation makes decisions under uncertainty and has rules it must follow. GRC is the discipline that connects those decisions and rules so the board can see what is happening and act on it. This lesson defines governance, risk management and compliance, shows how each depends on the other two, and explains why organisations bring them together instead of running three separate programmes.

## Learning objectives

- **GRC101-S01-O1** Define governance, risk management and compliance and explain how each supports the others

## 1. Three words, one purpose

Most job adverts use "GRC" as if it were one thing. It is three disciplines with one shared purpose: to help an organisation achieve its objectives while staying within the risks it is prepared to take and the rules it must follow.

**Governance** is the set of structures and processes the board uses to direct, oversee and hold the organisation to account in pursuing its objectives. A **board** is the highest-level body charged with governance, such as a board of directors or trustees, and it often works through committees. Governance answers the questions "Where are we going?", "Who decides?" and "How do we know it is working?". Typical governance outputs are a strategy, a **risk appetite** (the types and amount of risk the organisation is willing to accept in pursuit of its objectives, which the board sets), delegated authorities, committee charters and policies.

**Risk** is the effect of uncertainty on objectives. ISO 31000:2018, the international guideline on risk management, frames risk in exactly this way: not as a thing, but as the effect that something uncertain could have on what the organisation is trying to achieve. The effect can be positive or negative, although most GRC work concentrates on the downside. "A ransomware attack encrypts the core banking system, stopping customer payments for two days" is a risk. "The firewall" is not; it is an asset or a control.

**Risk management** is the coordinated set of activities an organisation uses to identify, analyse, evaluate, treat, monitor and report risk so that decisions take it into account. Sessions 04 and 05 cover the process in depth.

**Compliance** means meeting the requirements that apply to the organisation: laws, regulations, contracts, and the standards and internal policies it has adopted. Each specific requirement is a **compliance obligation**, a requirement the organisation must meet (from law, regulation or contract) or has chosen to meet (from a voluntary standard or its own policy).

Put together, **governance, risk and compliance (GRC)** is an integrated way of setting direction, managing uncertainty and meeting obligations, in which the three disciplines share objectives, information, owners and reporting.

## 2. How the three connect

The three disciplines form a loop. None of them works well alone.

```text
GOVERNANCE  sets objectives, risk appetite, roles and policy
     |                                         ^
     v                                         |
RISK MANAGEMENT  finds what could stop        |  reports risk, compliance
the objectives and decides how to treat it    |  status and assurance
     |                                         |
     v                                         |
COMPLIANCE  checks obligations are met; ------+
new obligations feed back into risk and policy
```

- **Governance gives risk management its yardstick.** Without a board-approved risk appetite, nobody can say whether a risk rated "high" is acceptable. Risk assessment then becomes opinion.
- **Risk management tells governance what matters.** The board cannot read every incident ticket. It relies on a prioritised view of the risks that could stop the strategy, and on whether they are within appetite.
- **Compliance obligations are a source of risk.** Breaching a law or a contract can lead to fines, lost licences or lost customers, so non-compliance is assessed like any other risk. Obligations also set minimum requirements that risk decisions cannot go below: a bank cannot "accept" a risk that a mandatory regulatory requirement forbids.
- **Controls serve all three.** A **control** is any action, process, device or practice that management, the board or others use to manage risk and make it more likely that objectives are achieved. One well-designed control, such as a quarterly review of who has privileged access, can reduce a risk, satisfy several obligations at once and give the board evidence that its policy is followed.

The practical point: when you meet a GRC task at work, ask which objective it protects, which risk it addresses and which obligation it satisfies. If you cannot answer all three, something is missing.

## 3. Why organisations need GRC

Organisations did governance, risk management and compliance long before anyone used the acronym. Bringing them together solves four practical problems.

1. **Decisions without a risk view.** A business unit launches a new mobile app because it is commercially attractive, but nobody has asked what happens if customer data leaks. Integrated GRC puts the risk question into the decision, not after it.
2. **Duplicated effort, or "assurance fatigue".** In a siloed organisation, the risk team, the compliance team, internal audit and the external auditor each ask IT for the same access-review evidence in different formats. One shared control library and one evidence request save weeks of effort.
3. **Gaps nobody owns.** When every team holds its own list, an obligation can fall between the lists. A shared register gives every obligation and every risk a named owner.
4. **Unreliable information for the board.** **Stakeholders**, the people and groups with a direct or indirect interest in the organisation's activities and outcomes, such as customers, staff, regulators and shareholders, judge the board by its decisions. Those decisions are only as good as the information behind them. GRC gives the board one consistent picture of risk, compliance and control.

GRC is not a product or a tool. Many organisations buy GRC software, but software only stores what the organisation has decided. A spreadsheet risk register maintained by people who understand the business is worth more than an expensive platform no one updates.

## 4. Governance is not management

A common confusion is to treat governance as "senior management". The difference matters throughout this course.

| | Governance | Management |
|---|---|---|
| Who | The board and its committees | The chief executive and the management team |
| Main verbs | Direct, oversee, hold to account | Plan, deliver, operate, check |
| Example output | Approves the risk appetite and the information security policy | Writes the security standards and procedures, operates the controls |
| Question it asks | "Are we doing the right things, within appetite?" | "Are we doing things right?" |

The board delegates authority to management to run the organisation, including managing risk, but it stays accountable for oversight. Session 02 develops this distinction using COBIT.

## GCC case

Al Noor Health is a fictional hospital group in Abu Dhabi. Last year its information security team, its compliance team and its quality team each kept separate spreadsheets. In one quarter, the IT department received three separate requests for evidence that leavers' access to the patient records system had been removed. Each request used a different template and a different sample period. Meanwhile, a new contract with an insurer required patient data shared with the insurer to be encrypted in transit, but the obligation was in nobody's spreadsheet. The board's quarterly report contained a risk heat map (a chart that plots risks and colours them by their level) from one team and a compliance percentage from another, and the two told different stories.

1. Which of the four problems in section 3 can you see at Al Noor Health?
2. Name one obligation, one risk and one control from the scenario.
3. Suggest one change that would most improve the board's quarterly report.

## Knowledge check

1. A manager writes "Risk: our ageing email server." Why is this not a well-formed risk, and how would you rewrite it?

Answer: It names an asset, not the effect of uncertainty on an objective. A better version: "Because the email server is no longer supported by the vendor, an attacker could exploit an unpatched flaw and stop email for several days, delaying customer communications."

2. Give one way in which governance supports risk management, and one way in which risk management supports governance.

Answer: Governance sets the risk appetite, which is the yardstick for deciding whether a risk is acceptable. Risk management gives the board a prioritised view of the risks that could stop its objectives, so it can oversee them.

3. Is a voluntary standard such as ISO/IEC 27001 a compliance obligation?

Answer: It becomes one when the organisation chooses to adopt it, for example by seeking certification or by promising conformity in a contract. Until then it is guidance, not an obligation.

## Key terms

- **Board** — The highest-level body charged with governance, such as a board of directors or trustees; in the 2026 Three Lines Model the term includes its committees.
- **Compliance** — Meeting the requirements that apply to the organisation: laws, regulations, contracts, and the standards and internal policies it has adopted.
- **Compliance obligation** — A specific requirement the organisation must meet (from law, regulation or contract) or has chosen to meet (from a voluntary standard or its own policy).
- **Control** — Any action, process, device or practice that management, the board or others use to manage risk and make it more likely that objectives are achieved.
- **Governance** — The structures and processes the board uses to direct, oversee and hold the organisation to account in pursuing its objectives.
- **Governance, risk and compliance (GRC)** — An integrated way of setting direction, managing uncertainty and meeting obligations, in which the three disciplines share objectives, information, owners and reporting.
- **Risk** — The effect of uncertainty on objectives; in practice, something that might happen and would change what the organisation achieves, for better or worse, with most GRC work focused on the downside.
- **Risk appetite** — The types and amount of risk an organisation is willing to accept in pursuit of its objectives; the board sets it.
- **Risk management** — The coordinated activities an organisation uses to identify, analyse, evaluate, treat, monitor and report risk so that decisions take it into account.
- **Stakeholder** — A person or group with a direct or indirect interest in the organisation's activities and outcomes, such as customers, staff, regulators and shareholders.

## Summary

- Governance directs and oversees; risk management deals with uncertainty about objectives; compliance makes sure obligations are met.
- The three form a loop: governance sets appetite and policy, risk management reports what matters, and compliance obligations feed risk and policy.
- One well-designed control can reduce a risk, meet several obligations and give the board evidence.
- Integration avoids decisions without a risk view, duplicated evidence requests, unowned gaps and conflicting board reports.
- **Practical takeaway:** for any GRC task, name the objective it protects, the risk it addresses and the obligation it satisfies. If one is missing, ask why.

## References

- ISO 31000:2018 *Risk management — Guidelines*, International Organization for Standardization (ISO): https://www.iso.org/standard/65694.html
- *Assurance and Advice in Support of Effective Governance: Three Lines Model*, Statement of Position, July 2026, The Institute of Internal Auditors (IIA): https://www.theiia.org/en/resources/statements-of-position/
- *Global Internal Audit Standards*, 2024 (effective 9 January 2025), The Institute of Internal Auditors: https://www.theiia.org/en/standards/2024-standards/global-internal-audit-standards/
