# S05-L04 — Choosing and justifying risk treatment

## Overview

Rating a risk is only useful if it leads to a decision. Once a risk has been evaluated as outside appetite, someone has to choose what to do about it, pay for it and live with what remains. This lesson covers the four treatment options, the different names that standards give them, when each one fits, and the traps in each. It then gives you a simple method for analysing the options and writing a justification that a risk owner, an auditor or a board member can follow.

## Learning objectives

- **GRC101-S05-O4** Choose and justify a risk treatment option

## 1. Four options, several names

The course glossary defines **risk treatment** as the choice and action taken to change a risk: reduce (modify) it, avoid it, share it or accept (retain) it. Different sources use different words for the same four ideas, so learn to recognise them all:

| Course term | ISO/IEC 27005:2022 (3.2.7 notes) | NIST IR 8286r1 | NIST SP 800-30 Rev. 1 | Plain question |
|---|---|---|---|---|
| Modify | Removing the risk source; changing the likelihood; changing the consequences ("risk mitigation", "risk reduction") | Mitigate | Mitigation | Can we make it less likely or less damaging? |
| Avoid | Avoiding the risk by not starting or continuing the activity | Avoid | Avoidance | Should we stop doing this? |
| Share | Sharing the risk with another party, including contracts and risk financing | Transfer | Sharing, transfer | Can someone else carry part of it? |
| Retain | Retaining the risk by informed decision | Accept | Acceptance | Can we live with it, for now? |

ISO/IEC 27005:2022 also lists "taking or increasing risk in order to pursue an opportunity", but notes that information security risk treatment does not include it. In this course, the four options above are the ones you choose from.

## 2. The options in detail

### Modify (mitigate)

**Risk modification** is the treatment option of changing a risk's likelihood or consequence, or removing its source, usually with controls; often called risk mitigation or risk reduction. It is the most common choice.

- Acting on the **cause** lowers likelihood: multi-factor authentication, patching, segregation of duties.
- Acting on the **consequence** limits the damage: tested backups, encryption, payment limits, an incident response plan.
- Removing the **risk source** altogether: deleting customer data the bank no longer needs removes the risk of that data leaking.

Traps: treatment "can create new risks or modify existing risks" (ISO/IEC 27005:2022, 3.2.7 Note 4). NIST IR 8286r1 gives the example of multi-factor authentication creating a risk of "decreased productivity". And a control that is bought but not operated changes nothing (Lesson S05-L02).

### Avoid

**Risk avoidance** is the treatment option of deciding not to start, or to stop, the activity that gives rise to the risk. It is the only option that takes the risk to zero, and it is the most underused.

- It fits when the activity's benefit is small compared with the risk, or when no affordable control would bring the risk within appetite. NIST IR 8286r1: avoiding a risk "may be the best option if there is not a cost-effective method for reducing the cybersecurity risk to an acceptable level".
- Trap: avoidance has a cost. NIST adds that "the cost of the lost opportunity associated with such a decision should be considered as well". A bank that avoids all cloud services avoids some risks and gives up the benefits, and may create other risks by running old systems longer.

### Share (transfer)

**Risk sharing** is the treatment option of agreeing with other parties to bear part of a risk, for example through insurance or contracts; risk transfer is a form of risk sharing. ISO/IEC 27005:2022 notes that "Risk transfer is a form of risk sharing".

Sharing is the most misunderstood option. Three traps:

- **Accountability does not move.** If a supplier loses the bank's customer data, the customers and the regulator still hold the bank responsible. In Session 01 you learned that accountability stays with the person or body that holds it, even when work is outsourced.
- **Not every consequence can be shared.** NIST IR 8286r1: "there are often consequences that cannot be transferred, like the loss of customer trust". Insurance can pay for response costs; it cannot restore a reputation.
- **The law may limit it.** ISO/IEC 27005:2022 notes that legal or regulatory requirements "can limit, prohibit or mandate risk sharing", and that how much risk is really shared "can depend on the reliability and clarity of the sharing arrangements". Read the exclusions in the insurance policy and the liability caps in the contract.

Also note that **paying a supplier to run a control is not sharing**. If the bank pays a firm to scan incoming email for phishing messages, that is modification: the control is outsourced, but the risk, and the accountability for it, stays with the bank.

### Retain (accept)

**Risk retention** is the treatment option of keeping a risk by informed decision, for a set period, recorded as a risk acceptance and monitored. The course glossary defines **risk acceptance** as a documented decision, by someone with the authority to make it, to keep a risk without further treatment, usually within risk appetite and for a set period.

- It fits when the residual risk is within appetite, or when the cost of further treatment is out of proportion to the benefit.
- ISO/IEC 27005:2022 notes that "Accepted risks are subject to monitoring and review". Retention is a decision with an expiry date, not a way of closing a risk.
- Trap: retention outside appetite needs escalation to someone with the authority to accept it (Session 04). A signature from someone without that authority is not a valid acceptance.

Retention is not the same as ignoring a risk. An unrecorded risk that nobody has decided about has not been retained; it has been missed.

## 3. Analysing the options

Treatment is a choice between alternatives, so analyse them side by side. For each realistic option, ask:

| Question | Why it matters |
|---|---|
| What does it do to likelihood and to consequence? | Shows the expected residual and target rating |
| Will the expected residual risk be within appetite? | The test the risk owner must pass |
| What does it cost, in money, people and time? | Treatment should be proportionate to the risk |
| How long until it works? | A two-year project leaves the risk open for two years; interim measures may be needed |
| What new risks does it create? | Treatment can create new risks |
| Who must approve it, and who will own each action? | No owner, no treatment |
| Are there legal, regulatory or contractual constraints? | Some options may be required or not allowed |

Options are often **combined**: modify the likelihood with controls, share part of the financial consequence through insurance, and retain the small remainder with a documented acceptance. Combining options is normal; failing to say which part of the risk each option deals with is not.

### Writing the justification

A justification is short, but it must answer three questions: why this option, why not the others, and what remains.

```text
Recommended: <option(s)>, because <effect on likelihood and/or consequence>.
Rejected: <other options>, because <reason for each>.
Expected residual: <level> (target), which is <within appetite / outside appetite and
needs acceptance by <role> until <date>>.
```

ISO/IEC 27005:2022 gives this a formal home: its clause on the risk treatment plan includes "Approval by risk owners" and "Acceptance of the residual information security risks". The risk owner approves the plan and accepts what is left; the risk function advises and challenges.

## 4. The risk treatment plan

A **risk treatment plan** is the documented actions, owners, resources, deadlines and target rating for carrying out the chosen treatment of a risk, approved by the risk owner. A useful plan has, for each risk:

- the risk ID and the option(s) chosen, with the justification;
- each action, its owner (often a control owner, not the risk owner) and its due date;
- resources and budget;
- the target residual rating and how success will be measured (often a key risk indicator, Lesson S05-L05);
- any interim measures until the main actions are complete;
- who accepted the residual risk, and when the acceptance expires.

In an ISO/IEC 27001 management system, the treatment process also links to the selection of controls and to the Statement of Applicability (SoA), the document that records which ISO/IEC 27001 Annex A controls apply and why. Session 06 covers both.

## 5. Worked example: an unsupported trade-finance system

Gulf Meridian Bank's trade-finance system, used by 40 staff to issue letters of credit, runs on software whose vendor ended support last year. A replacement project will take 18 months.

> Because the trade-finance system runs on software the vendor no longer patches, an attacker could exploit an unpatched flaw to alter letters of credit or stop the system, leading to financial loss, disputes with corporate clients and regulatory attention.

Residual rating today: likelihood 3, impact 4, score 12, **High**, outside appetite.

| Option | What it would mean | Assessment |
|---|---|---|
| Modify | Isolate the system on its own network segment, allow access only from named trade-finance workstations, add monitoring of all logins and changes, require a second approval for every letter of credit above a limit | Lowers likelihood (fewer routes in) and consequence (a second approval limits fraud); can be done in about two months; moderate cost |
| Avoid | Shut the system down now and issue letters of credit manually until the replacement is ready | Removes the cyber risk but creates large operational and error risks for 18 months; the business objective suffers |
| Share | Buy cyber insurance cover for this system | Could pay some response costs; does not prevent the loss of clients' trust or regulatory attention; insurers may exclude unsupported software |
| Retain | Accept the risk as it is until the replacement goes live | Not possible within authority: High is outside appetite, and 18 months is too long to leave it untreated |

Justification:

> Recommended: modify, through network isolation, restricted workstations, login and change monitoring and a second approval above the limit (controls also act as compensating controls for the missing patches), then retain the remaining risk until the replacement goes live. Rejected: avoid, because manual processing for 18 months creates greater operational risk; share, because insurance would not cover the main consequences and may exclude unsupported software. Expected residual: likelihood 2, impact 4, score 8, Medium, within appetite. Acceptance by the Head of Trade Finance, as risk owner, until the replacement goes live, reviewed every quarter.

Notice the **compensating control**, a control put in place to reduce a risk when the control normally required cannot be applied, so that the risk stays close to the level the requirement intended. You met it in Session 03's exception process: the missing control here is vendor patching.

## GCC case

The Emirates Digital Services Authority (EDSA) is moving its residents' appointment platform to a cloud service run by a large provider. The project board's paper says:

> "By outsourcing hosting to the cloud provider, EDSA transfers its availability and data security risks. The provider's contract includes a 99.9% availability commitment and service credits. Therefore these risks can be closed in the register."

The CISO is uneasy. The contract caps the provider's liability at three months of fees, and the platform holds residents' personal data.

1. Which treatment option does the project board believe it has chosen? Is that an accurate description of what the contract does?
2. Which consequences remain with EDSA whatever the contract says? Use NIST's point about consequences that cannot be transferred.
3. Rewrite the treatment decision for the availability risk as a combination of options, with a short justification in the course format.

## Knowledge check

1. Gulf Meridian Bank pays a specialist firm to scan incoming email and block phishing messages before staff see them. Which treatment option is this, and why?

Answer: Modify (mitigate). The provider runs a control that reduces the likelihood that staff are deceived, but the risk and the accountability for it stay with the bank, so it is not sharing.

2. When is avoiding a risk the right choice?

Answer: When no cost-effective treatment would bring the risk within appetite, or when the activity's benefit is small compared with the risk. The cost of the lost opportunity must be weighed as part of the decision.

3. A risk is rated High and outside appetite. The project manager writes "Accepted" in the register. What is wrong?

Answer: Retaining a risk outside appetite requires a documented acceptance by someone with the authority to accept it, usually after escalation, with a reason, a set period and monitoring. A project manager accepting a High risk without that authority has not made a valid acceptance.

## Key terms

- **Compensating control** — A control put in place to reduce a risk when the control normally required cannot be applied, so that the risk stays close to the level the requirement intended.
- **Risk acceptance** — A documented decision, by someone with the authority to make it, to keep a risk without further treatment, usually within risk appetite and for a set period.
- **Risk avoidance** — The treatment option of deciding not to start, or to stop, the activity that gives rise to the risk.
- **Risk modification** — The treatment option of changing a risk's likelihood or consequence, or removing its source, usually with controls; often called risk mitigation or risk reduction.
- **Risk retention** — The treatment option of keeping a risk by informed decision, for a set period, recorded as a risk acceptance and monitored.
- **Risk sharing** — The treatment option of agreeing with other parties to bear part of a risk, for example through insurance or contracts; risk transfer is a form of risk sharing.
- **Risk treatment** — The choice and action taken to change a risk: reduce (modify) it, avoid it, share it or accept (retain) it.
- **Risk treatment plan** — The documented actions, owners, resources, deadlines and target rating for carrying out the chosen treatment of a risk, approved by the risk owner.

## Summary

- The four options are modify (mitigate), avoid, share (transfer) and retain (accept); learn the different names each source uses.
- Modification acts on the cause, the consequence or the source; avoidance stops the activity; sharing spreads part of the consequence but never the accountability; retention is an authorised, time-limited, monitored decision.
- Analyse options side by side: effect on likelihood and consequence, residual against appetite, cost, time, new risks, ownership and constraints. Combining options is normal.
- A justification says why this option, why not the others, and what residual remains and who accepts it.
- **Practical takeaway:** whenever someone says a risk has been "transferred", ask which consequences the contract or policy actually pays for, and who the regulator and customers will hold responsible.

## References

- ISO/IEC 27005:2022 *Information security, cybersecurity and privacy protection — Guidance on managing information security risks*, ISO/IEC: https://www.iso.org/standard/80585.html
- ISO 31000:2018 *Risk management — Guidelines* (6.5 Risk treatment), International Organization for Standardization (ISO): https://www.iso.org/standard/65694.html
- NIST IR 8286r1 *Integrating Cybersecurity and Enterprise Risk Management (ERM)*, December 2025 (Sec. 3.5), National Institute of Standards and Technology: https://doi.org/10.6028/NIST.IR.8286r1
- NIST SP 800-30 Rev. 1 *Guide for Conducting Risk Assessments*, September 2012, National Institute of Standards and Technology: https://csrc.nist.gov/pubs/sp/800/30/r1/final
