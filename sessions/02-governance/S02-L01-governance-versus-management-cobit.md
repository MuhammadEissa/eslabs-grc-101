# S02-L01 — Governance versus management (COBIT)

## Overview

Session 01 introduced the idea that governance is not the same as management. This lesson makes the distinction precise using COBIT, ISACA's framework for the governance and management of enterprise information and technology. Once you can tell a governance decision from a management decision, you can tell who should take it, who should be told about it and who should check it, and that is the basis of everything else in this session.

## Learning objectives

- **GRC101-S02-O1** Distinguish governance from management using COBIT governance/management objectives

## 1. Why the distinction matters

In Session 01 you met **governance**: the structures and processes the board uses to direct, oversee and hold the organisation to account in pursuing its objectives. The **board** is the highest-level body charged with governance, such as a board of directors or trustees; in the 2026 Three Lines Model the term includes its committees.

**Management** is the chief executive and the management team, who plan, deliver, operate and check the organisation's activities within the direction and authority set by the board.

Mixing the two causes predictable problems:

- **A board that manages.** Directors who approve individual firewall rules or choose antivirus products are doing management's job. They lose the distance they need to oversee, and management stops owning its decisions.
- **Management that governs itself.** If the chief information officer sets the security risk appetite, designs the controls and reports on whether they work, nobody independent of the work has set the direction or checked the result.
- **Gaps between the two.** A board that says "security is management's problem" and a management team that waits for the board to "decide on security" can leave a serious risk with no owner at all.

The test that runs through this lesson: **governance decides what the organisation should achieve, within what risk, and checks that it is happening; management decides how to achieve it and does the work.**

## 2. COBIT in brief

**COBIT** is ISACA's framework for the governance and management of enterprise information and technology; this course teaches COBIT 2019, with a note on COBIT 7. ISACA is the professional association behind the CISA and CRISC certifications you met in Session 01. COBIT uses the phrase *information and technology* (I&T) rather than "IT" to stress that it covers information and its use, not only technology.

COBIT is not a security standard and is not something an organisation is certified against. It is a framework for designing a **governance system**: the combination of components, such as processes, organisational structures, policies and culture, that together direct and control I&T. Security is one part of that system.

COBIT 2019 organises its core content into **40 governance and management objectives**, grouped into five domains. It treats governance and management as distinct, and it puts them in different domains.

## 3. Governance objectives: Evaluate, Direct and Monitor

**Evaluate, Direct and Monitor (EDM)** is the COBIT 2019 governance domain: the board evaluates strategic options, directs management on the chosen options and monitors achievement. COBIT articles say "governing body"; in this course that means the board, as in the 2026 Three Lines Model.

The three verbs describe a cycle:

```text
          EVALUATE
   current and future needs, options
        /                \
       v                  \
    DIRECT                 MONITOR
  set direction,  -------> performance and
  approve plans,           compliance against
  assign authority         the direction set
```

*Course diagram based on ISACA's description of the EDM domain.*

A **governance objective** is, in COBIT 2019, an objective in the EDM domain, named "Ensured …", that describes what the board must evaluate, direct and monitor. The naming is a useful clue: governance *ensures* that something is the case; it does not do it.

The governance objective most relevant to this course is **EDM03 Ensured risk optimization**. In this course's plain words (not ISACA's), the board makes sure that the organisation's risk appetite is understood, that I&T-related risk is identified and managed within it, and that the risk picture is reported to the board. Note what EDM03 does not ask the board to do: assess individual risks, choose controls or run the risk register.

## 4. Management objectives: APO, BAI, DSS, MEA

A **management objective** is, in COBIT 2019, an objective in the APO, BAI, DSS or MEA domains, named "Managed …", that describes what management must achieve. The four management domains follow the life of I&T in an organisation:

| Domain | Full name | What management does here | Security-related example (COBIT 2019 objective) |
|---|---|---|---|
| APO | Align, Plan and Organize | Sets up the strategy, structures, policies and plans that put the board's direction into practice | APO12 Managed risk; APO13 Managed security |
| BAI | Build, Acquire and Implement | Delivers solutions and changes | BAI10 Managed configuration |
| DSS | Deliver, Service and Support | Runs operations and services day to day | DSS04 Managed continuity; DSS05 Managed security services |
| MEA | Monitor, Evaluate and Assess | Checks performance and conformance and reports | MEA01 Managed performance and conformance monitoring |

Two pairs are worth comparing because they look similar:

- **EDM03 Ensured risk optimization** (governance) and **APO12 Managed risk** (management). The board ensures risk stays within appetite; management identifies, assesses, treats and reports the risks.
- **EDM** monitoring and **MEA** monitoring. Both use the word "monitor". In EDM the board monitors whether its direction is being achieved; in MEA management monitors its own performance and conformance and produces the information the board uses.

The design of COBIT makes the point of this lesson: the governance objectives and the management objectives sit in different domains. A security activity belongs to management unless it is about setting direction, approving the risk appetite and the strategy, assigning authority or overseeing the result.

## 5. Telling them apart in practice

Use four questions on any security activity:

1. **Is it choosing *what* and *how much risk*, or *how*?** What and how much: governance. How: management.
2. **Is it approving direction or carrying it out?** Approving the information security policy and the risk appetite: governance. Writing the standards and procedures that implement the policy: management.
3. **Is it overseeing results or producing them?** Reviewing a quarterly security risk report and challenging it: governance. Producing the report and the metrics in it: management.
4. **Who has the authority?** If the decision needs the board's or a board committee's approval under the organisation's rules, it is governance.

Worked examples at Gulf Meridian Bank, the fictional UAE bank from Session 01:

| Activity | Governance or management | Why |
|---|---|---|
| The board risk committee approves the information security risk appetite statement | Governance (EDM) | Sets how much risk the bank will take |
| The CISO writes the cloud security standard | Management (APO) | Turns policy into specific requirements |
| IT deploys multi-factor authentication for remote access | Management (BAI/DSS) | Builds and runs a control |
| The SOC investigates an alert | Management (DSS) | Day-to-day operation |
| The CISO's team reports control test results to the executive committee | Management (MEA) | Management monitors its own performance |
| The board asks why three critical risks have been outside appetite for two quarters and sets a deadline for a plan | Governance (EDM) | Monitors achievement and directs management |

The same person can do both. A non-executive director governs; a chief executive who also sits on the board governs in board meetings and manages the rest of the week. As in Session 01, classify the activity, not the job title.

## 6. COBIT 7: what changes

ISACA has released **COBIT 7**, the version after COBIT 2019. On 24 December 2026, ISACA's COBIT page offered it with free Basic access and paid Premium access. What ISACA's page says:

- the governance system has **five domains and forty objectives**;
- the framework is now on a **digital platform**, with a design guide and an implementation guide;
- assessments come in **three tiers**: board-level, high-level and detailed;
- it is meant to help with **emerging risks, including artificial intelligence**.

What this means for you:

- **The principle in this lesson does not change.** Separating governance (direct and oversee) from management (plan, deliver, operate, check) is older than COBIT 2019 and is also reflected in the IIA Three Lines Model and NIST CSF 2.0. Read the COBIT 7 text itself before you quote it.
- **Specific labels may differ.** The page does not name the domains or objectives, so do not assume that a COBIT 2019 name or number is the same in COBIT 7. This course teaches the COBIT 2019 labels. When you cite COBIT at work, always state the version.
- **Certification is changing.** ISACA now lists a COBIT 7 Foundation certificate and says that a COBIT 7 Design, Implementation and Assessment certificate will be available in 2027. On the same date its site still listed COBIT 2019 certificates. Check isaca.org before booking any COBIT exam.

## GCC case

Al Noor Health, the fictional Abu Dhabi hospital group from Session 01, is preparing for its board meeting. The draft agenda has five security items:

1. Approve the purchase of a new endpoint detection product recommended by IT.
2. Approve an updated information security risk appetite statement that sets zero tolerance for unauthorised disclosure of patient records.
3. Review the quarterly report showing that two critical risks have been above appetite for six months, and decide what to ask management for.
4. Approve the patching procedure for medical devices.
5. Note that the IT team has configured new firewall rules for the radiology network.

1. Which items are governance and which are management? Name the COBIT 2019 domain that best fits each.
2. Which items should come off the board agenda, and where should they be decided instead?
3. Item 3 is the most important governance item. What should the board direct management to do?

## Knowledge check

1. In COBIT 2019, in which domain are the governance objectives, and what do its three verbs mean?

Answer: Evaluate, Direct and Monitor (EDM). The board evaluates strategic options and needs, directs management on the chosen options, and monitors whether the direction is being achieved.

2. Gulf Meridian Bank's CISO says: "APO13 Managed security and EDM03 Ensured risk optimization are both about security risk, so the board should own both." What is wrong with this?

Answer: APO13 is a management objective: management runs the security programme. EDM03 is a governance objective: the board ensures risk is within appetite and oversees it. The board oversees APO13's results but does not own or run it.

3. Why should a learner always state the COBIT version when citing an objective ID such as APO12?

Answer: Objective names and numbers can change between versions. COBIT 7 now follows COBIT 2019, so an ID without a version may point to a different objective.

## Key terms

- **Board** — The highest-level body charged with governance, such as a board of directors or trustees; in the 2026 Three Lines Model the term includes its committees.
- **COBIT** — ISACA's framework for the governance and management of enterprise information and technology; this course teaches COBIT 2019, with a note on COBIT 7.
- **Evaluate, Direct and Monitor (EDM)** — The COBIT 2019 governance domain: the board evaluates strategic options, directs management on the chosen options and monitors achievement.
- **Governance** — The structures and processes the board uses to direct, oversee and hold the organisation to account in pursuing its objectives.
- **Governance objective** — In COBIT 2019, an objective in the EDM domain, named "Ensured …", that describes what the board must evaluate, direct and monitor.
- **Management** — The chief executive and the management team, who plan, deliver, operate and check the organisation's activities within the direction and authority set by the board.
- **Management objective** — In COBIT 2019, an objective in the APO, BAI, DSS or MEA domains, named "Managed …", that describes what management must achieve.

## Summary

- Governance decides what the organisation should achieve and within what risk, and oversees it; management decides how and does the work.
- COBIT 2019 has 40 governance and management objectives in five domains: governance in EDM (Evaluate, Direct and Monitor), management in APO, BAI, DSS and MEA.
- Governance objectives are named "Ensured …" (for example EDM03 Ensured risk optimization); management objectives are named "Managed …" (for example APO13 Managed security).
- COBIT 7 has been released (checked on isaca.org on 24 December 2026). This course teaches COBIT 2019, so always cite the version.
- **Practical takeaway:** before an item goes to the board, ask "Is this about what, how much risk, or oversight, or is it about how?" Only the first belongs on the board agenda.

## References

- COBIT (framework hub, including COBIT 7), ISACA, checked 24 December 2026: https://www.isaca.org/resources/cobit
- "A New COBIT Is in Town" (COBIT 2019 overview), ISACA Industry News, 2018: https://www.isaca.org/resources/news-and-trends/industry-news/2018/a-new-cobit-is-in-town-and-i-really-like-how-it-looks
- "Using COBIT 2019 to Plan and Execute an Organization Transformation Strategy", ISACA Industry News, 2020: https://www.isaca.org/resources/news-and-trends/industry-news/2020/using-cobit-2019-to-plan-and-execute-an-organization-transformation-strategy
- "Evaluating Business Service Continuity and Availability Using COBIT 2019", ISACA Industry News, 2020: https://www.isaca.org/resources/news-and-trends/industry-news/2020/evaluating-business-service-continuity-and-availability-using-cobit-2019
