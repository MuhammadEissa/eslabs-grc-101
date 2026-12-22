# S05-L01 — Two ways to assess risk: ISO/IEC 27005 and NIST SP 800-30

## Overview

Session 04 gave you the shape of the risk management process. When you join a GRC team, the assessment itself will almost always follow one of two published methods: ISO/IEC 27005 or NIST SP 800-30. They ask the same questions in a different order and with different words. This lesson walks through both so that you can recognise each one, explain how they differ, and work comfortably in an organisation that uses either, or a mix of the two.

## Learning objectives

- **GRC101-S05-O1** Compare ISO/IEC 27005 and NIST SP 800-30 assessment approaches

## 1. Where this lesson picks up

In Session 04 you learned that **risk assessment** is the overall process of risk identification, risk analysis and risk evaluation, and that it sits inside the ISO 31000 process between setting the context and choosing a treatment. You also learned to write a risk statement: "Because <cause>, <event> could happen, leading to <consequence for an objective>."

ISO 31000 is generic. It does not tell you how to find information security risks or how to rate them. For that, GRC teams use one of two more detailed methods:

| | ISO/IEC 27005:2022 | NIST SP 800-30 Rev. 1 |
|---|---|---|
| Full title | *Information security, cybersecurity and privacy protection — Guidance on managing information security risks* | *Guide for Conducting Risk Assessments* |
| Publisher | ISO and IEC (international) | National Institute of Standards and Technology (United States) |
| Current edition | Fourth edition, October 2022 | Revision 1, September 2012 |
| Cost | Paid standard | Free to download |
| Covers | The whole information security risk management process, with most detail on assessment and treatment | The assessment step in detail; other NIST publications cover the rest |

Both are guidance. Neither can be certified. An organisation is certified against ISO/IEC 27001, whose risk requirements ISO/IEC 27005 helps it meet.

## 2. ISO/IEC 27005:2022

**ISO/IEC 27005** is the international guidance on managing information security risks (current edition ISO/IEC 27005:2022), which applies the ISO 31000 process to information security and supports the risk requirements of ISO/IEC 27001. The 2022 edition replaced the 2018 edition. Its foreword lists the main changes, including that "all guidance text has been aligned with ISO/IEC 27001:2022, and ISO 31000:2018", that "risk scenario concepts have been introduced", and that the event-based approach is now "contrasted with the asset-based approach to risk identification".

The process follows ISO 31000, so the steps will feel familiar:

```text
CONTEXT ESTABLISHMENT (clause 6)
   risk criteria, including risk acceptance criteria (6.4)
        |
RISK ASSESSMENT (clause 7)
   identify risks and their owners (7.2)
   analyse: consequences, likelihood, level of risk (7.3)
   evaluate: compare with criteria and prioritise (7.4)
        |
   Decision point 1: is the assessment good enough to act on?
        |                     no -> another iteration
RISK TREATMENT (clause 8)
   select options, determine controls, plan (8.2-8.6)
        |
   Decision point 2: is the remaining risk acceptable?
                              no -> further treatment
```

*Course diagram based on the clause titles of ISO/IEC 27005:2022; it is not ISO's Figure 1.*

Four features are worth knowing.

- **Risk criteria come first.** Clause 6.4 covers establishing and maintaining the risk criteria, including **risk acceptance criteria**, the part of the risk criteria that says which levels of risk can be accepted, and by whom, without further treatment. They are set before any risk is rated. This is the Session 04 rule "criteria before assessment", written into the method.
- **Risk owners are identified during assessment.** Clause 7.2.2 is titled "Identifying risk owners". In ISO/IEC 27005 an owner is part of the identification step, not something added at the end.
- **Two decision points make it iterative.** If the assessment does not give enough information to decide, you go round again, perhaps with a narrower scope or an expert. If treatment does not bring the risk to an acceptable level, you treat further. Clause 5.1 describes treatment as "assessing the effectiveness of that treatment", "deciding whether the remaining risk is acceptable" and "taking further treatment if not acceptable".
- **Two cycles.** Clause 5.2 describes a strategic cycle, a longer review of the whole context, run when the organisation's situation changes significantly, and an operational cycle, shorter and more frequent reviews of specific risk scenarios. A bank might rerun its strategic assessment when it enters a new market, and review its operational scenarios every quarter.

The standard also describes each activity in the same pattern: **input, action, trigger, output and guidance**. The "trigger" line is useful in practice: it tells you what event should start the activity, for example a change in the organisation or in its external context.

## 3. Two starting points for identifying risk

ISO/IEC 27005:2022 describes two ways of identifying risks. They are complementary, not competing.

An **asset-based approach** is a way of identifying risks that starts from an inventory of assets and looks for the threats and vulnerabilities that apply to each one. It is the traditional method, and it is thorough: list the core banking system, the card system, the customer database, the branch network, and so on; for each, ask which threats could exploit which vulnerabilities. Its weaknesses are that it can produce hundreds of technical risks that the board cannot relate to, and that it can miss risks that do not belong to one asset, such as a supplier failure or a change in regulation.

An **event-based approach** is a way of identifying risks that starts from risk sources and the events or scenarios they could cause, usually at a high level, without first listing every asset. A workshop asks: "Who or what could harm us (organised criminals, an insider, a flood, a failed supplier), and what would they make happen?" It produces fewer, business-level scenarios that leaders recognise, such as "criminals take over customers' mobile banking accounts and steal funds". Its weakness is that it can miss detailed technical weaknesses.

| | Asset-based | Event-based |
|---|---|---|
| Starts from | An inventory of assets | Risk sources and what they could make happen |
| Typical output | Many detailed asset, threat and vulnerability combinations | Fewer business-level risk scenarios |
| Strength | Thorough at the technical level | Easy for leaders to understand; catches risks that cross assets |
| Weakness | Volume; hard to report; may miss cross-cutting risks | May miss specific technical weaknesses |
| Good for | Detailed assessment of one system or service | Organisation-wide or strategic assessment |

Many organisations use the event-based approach for the board-level register and the asset-based approach underneath it for important systems. Both produce **risk scenarios**, a sequence or combination of events leading from an initial cause to an unwanted consequence, which you then write as risk statements.

## 4. NIST SP 800-30 Rev. 1

**NIST SP 800-30** is the US National Institute of Standards and Technology's guide for conducting risk assessments (current edition Revision 1, 2012), with a four-step assessment process and example rating scales. It sits inside a wider NIST model of risk management with four components: **frame** (set the assumptions, constraints, priorities and risk tolerance), **assess**, **respond** and **monitor**. SP 800-30 covers the "assess" component in depth.

### The four steps

| Step | Tasks (summarised) |
|---|---|
| 1. Prepare for the assessment | Identify the purpose, scope, assumptions and constraints, information sources, and the risk model and analytic approach |
| 2. Conduct the assessment | Identify threat sources; identify threat events; identify vulnerabilities and predisposing conditions; determine likelihood; determine impact; determine risk |
| 3. Communicate and share the results | Give the results to decision-makers and share risk information with those who need it |
| 4. Maintain the assessment | Monitor the risk factors and update the assessment when they change |

Step 4 matters more than it looks. NIST says that "the validity and usefulness of any risk assessment is bounded in time": an assessment ages as systems, threats and the business change.

### The risk model

SP 800-30 asks you to make the **risk model** explicit: the set of risk factors an assessment uses, such as threat, vulnerability, likelihood and impact, and the rules for combining them. Its typical factors are threat, vulnerability, impact, likelihood and predisposing condition. Three of its terms are new to this course:

- A **threat source** is the cause of a threat event: an adversary with intent and a method, or a situation such as an error, a failure or a natural event that could exploit a vulnerability. NIST groups threat sources as hostile cyber or physical attacks, human errors, structural failures of the organisation's own resources, and disasters or failures beyond its control.
- A **threat event** is an event or situation that has the potential to cause undesirable consequences or impact. "A criminal group sends phishing emails to treasury staff" is a threat event; the criminal group is the threat source.
- A **predisposing condition** is a condition in the organisation, a process or a system, such as a dependency on one site, that makes threat events more or less likely to cause harm. A bank whose payments all run through one data centre has a predisposing condition for outages.

### Three tiers and three starting points

SP 800-30 applies at three tiers: Tier 1 the organisation, Tier 2 the mission or business process, and Tier 3 the information system. A risk that looks small at Tier 3 (one server) can be large at Tier 2 (the payments process that depends on it).

It also names three analysis approaches, which are starting points like ISO's: **threat-oriented** (start from threat sources and events), **asset/impact-oriented** (start from critical assets and the impacts of concern) and **vulnerability-oriented** (start from weaknesses and predisposing conditions). NIST warns that "differences in the starting point of the risk assessment can potentially bias the results" and suggests checking with a second orientation.

### Rating

SP 800-30 rates likelihood and impact on five levels, Very Low to Very High, and combines them into a level of risk. It offers example tables in its appendices, which organisations are expected to tailor. Lesson S05-L02 uses these ideas to build a rating matrix.

## 5. Comparing the two

| Question | ISO/IEC 27005:2022 | NIST SP 800-30 Rev. 1 |
|---|---|---|
| What is it built on? | ISO 31000 | NIST's frame, assess, respond, monitor model (SP 800-39) |
| Scope | Context, assessment, treatment, monitoring | Mainly the assessment step |
| Where do I start identifying? | Event-based or asset-based | Threat-oriented, asset/impact-oriented or vulnerability-oriented |
| Word for the effect | Consequence | Impact |
| Word for dealing with risk | Risk treatment | Risk response |
| Rating scales | The organisation defines its own criteria | Example five-level scales to tailor |
| Wider framework it supports | Supports ISO/IEC 27001 | Supports NIST's Risk Management Framework for information systems |
| Decision about acceptability | Built in: risk evaluation and acceptance criteria | Left to the "respond" component and the organisation's risk tolerance |

**Risk response** is NIST's term for risk treatment: the action chosen to deal with a risk once it has been assessed.

The similarities matter more than the differences. Both:

- set the purpose, scope and criteria before rating anything;
- describe risk as a combination of likelihood and consequence (impact);
- treat threats and vulnerabilities as causes, not as risks;
- ask you to record the reasons for each rating, so that someone else could repeat the assessment;
- treat assessment as continuing, not a one-off project.

In practice, many GCC organisations that hold or seek ISO/IEC 27001 certification follow ISO/IEC 27005's structure and borrow SP 800-30's detailed tasks and threat catalogues where they help. What you must not do is mix their scales or vocabulary inside one register without defining them: a "Moderate" from one method and a "Medium" from another are not the same thing unless your criteria say so.

## GCC case

The Emirates Digital Services Authority (EDSA) is a fictional federal government entity that runs online services for residents. It is about to launch a national digital appointment platform used by many other government entities. The risk team has two weeks before the steering committee.

- The Chief Information Security Officer (CISO) wants an asset-based assessment of the platform's 140 servers, applications and databases, "so that nothing is missed".
- The programme director wants "five or six big risks the steering committee can actually discuss".
- An analyst who used to work for a US company suggests following NIST SP 800-30 because "it is free and has ready-made scales", although EDSA's ISMS is certified to ISO/IEC 27001:2022 and its risk criteria follow ISO/IEC 27005.

1. Which identification approach does each of the CISO and the programme director favour? How could EDSA combine them within two weeks?
2. Is it acceptable for EDSA to use parts of NIST SP 800-30 even though its ISMS follows ISO/IEC 27005? What must the team be careful about?
3. At which tier (in NIST's terms) would the steering committee's "big risks" sit, and why does that matter for the 140-asset list?

## Knowledge check

1. Name the four steps of the NIST SP 800-30 Rev. 1 risk assessment process.

Answer: Prepare for the assessment; conduct the assessment; communicate and share the results; maintain the assessment.

2. A colleague says "ISO/IEC 27005 replaced ISO 31000 for information security." Is that right?

Answer: No. ISO/IEC 27005:2022 builds on ISO 31000 and applies its process to information security; ISO 31000 remains the generic guideline. ISO/IEC 27005 also supports the risk requirements of ISO/IEC 27001.

3. What is the main weakness of an asset-based approach on its own, and how does an event-based approach help?

Answer: It can produce a very large number of technical risks that leaders cannot relate to, and it can miss risks that cross assets, such as supplier failure. An event-based approach starts from risk sources and business-level scenarios, so it gives a shorter list that leaders understand and catches cross-cutting risks.

## Key terms

- **Asset-based approach** — A way of identifying risks that starts from an inventory of assets and looks for the threats and vulnerabilities that apply to each one.
- **Event-based approach** — A way of identifying risks that starts from risk sources and the events or scenarios they could cause, usually at a high level, without first listing every asset.
- **ISO/IEC 27005** — The international guidance on managing information security risks (current edition ISO/IEC 27005:2022), which applies the ISO 31000 process to information security and supports the risk requirements of ISO/IEC 27001.
- **NIST SP 800-30** — The US National Institute of Standards and Technology's guide for conducting risk assessments (current edition Revision 1, 2012), with a four-step assessment process and example rating scales.
- **Predisposing condition** — A condition in the organisation, a process or a system, such as a dependency on one site, that makes threat events more or less likely to cause harm.
- **Risk acceptance criteria** — The part of the risk criteria that says which levels of risk can be accepted, and by whom, without further treatment.
- **Risk assessment** — The overall process of risk identification, risk analysis and risk evaluation.
- **Risk model** — The set of risk factors an assessment uses, such as threat, vulnerability, likelihood and impact, and the rules for combining them.
- **Risk response** — NIST's term for risk treatment: the action chosen to deal with a risk once it has been assessed.
- **Risk scenario** — A sequence or combination of events leading from an initial cause to an unwanted consequence.
- **Threat event** — An event or situation that has the potential to cause undesirable consequences or impact.
- **Threat source** — The cause of a threat event: an adversary with intent and a method, or a situation such as an error, a failure or a natural event that could exploit a vulnerability.

## Summary

- ISO/IEC 27005:2022 applies the ISO 31000 process to information security and supports ISO/IEC 27001; it has two decision points, a strategic and an operational cycle, and identifies risk owners during assessment.
- Risks can be identified event-based (from risk sources and scenarios) or asset-based (from an asset inventory); most organisations need both.
- NIST SP 800-30 Rev. 1 details the assessment step in four steps (prepare, conduct, communicate, maintain), with an explicit risk model, three tiers and three analysis approaches.
- The two methods agree on the essentials; they differ in scope, starting points and vocabulary (consequence and treatment versus impact and response).
- **Practical takeaway:** before you rate anything, find out which method and which criteria your organisation uses, and do not mix scales from different methods in one register.

## References

- ISO/IEC 27005:2022 *Information security, cybersecurity and privacy protection — Guidance on managing information security risks*, ISO/IEC: https://www.iso.org/standard/80585.html
- ISO 31000:2018 *Risk management — Guidelines*, International Organization for Standardization (ISO): https://www.iso.org/standard/65694.html
- NIST SP 800-30 Rev. 1 *Guide for Conducting Risk Assessments*, September 2012, National Institute of Standards and Technology: https://csrc.nist.gov/pubs/sp/800/30/r1/final
- NIST SP 800-39 *Managing Information Security Risk: Organization, Mission, and Information System View*, March 2011, National Institute of Standards and Technology: https://csrc.nist.gov/pubs/sp/800/39/final
