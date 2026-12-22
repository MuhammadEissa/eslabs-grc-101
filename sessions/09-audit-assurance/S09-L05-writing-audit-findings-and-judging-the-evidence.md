# S09-L05 — Writing audit findings and judging the evidence

## Overview

A finding is the part of an audit that management reads, argues about and acts on. A well-written finding states facts, cites the requirement, explains why it happened and why it matters, and proposes a fix that removes the cause. A badly written one is vague, overstated or unsupported, and it damages the auditor's credibility. This lesson teaches the five-element finding format and, just as important, how to decide whether the evidence supports a finding at all.

## Learning objectives

- **GRC101-S09-O5** Write audit findings (condition, criteria, cause, effect, recommendation)
- **GRC101-S09-O6** Evaluate whether evidence supports a finding

## 1. The anatomy of a finding

Session 01 defined an **audit finding** as a documented difference between what should be in place (the criteria) and what was found (the condition), with its cause, its effect and a recommendation. GIAS 2024 describes the same building blocks. Standard 14.3 lists the elements a finding template should document: "Criteria. Condition. Root cause (when possible). Effect (risk or potential exposure). Significance and prioritization." Standard 14.4 adds the recommendations or action plans. This five-element format is widely used in internal and IT audit.

| Element | Question it answers | Definition |
|---|---|---|
| Condition | What is? | What the auditor actually found, stated as verified facts |
| Criteria | What should be? | The requirement the condition is compared with, with its source |
| Cause | Why did it happen? | The underlying reason for the difference between criteria and condition |
| Effect | So what? | The risk or actual consequence that results from the difference |
| Recommendation | What should be done? | The action proposed to fix the condition and remove the cause |

Definitions you will use:

- The **condition** is what the auditor actually found, stated as verified facts with numbers, dates, the period and the sample tested.
- The **criteria** (in a finding) are the requirement, standard or expectation the condition is compared with, with its source and version; ISO 19011 calls them audit criteria.
- The **root cause** is the underlying reason for the difference between the criteria and the condition; fixing it should stop the problem recurring. GIAS defines it as the "core issue or underlying reason" for that difference.
- The **effect** is the risk, or the actual consequence, that results from the difference between the criteria and the condition, ideally linked to the risk register.
- A **recommendation** is the action the auditor proposes to correct the condition and address its root cause.

Two more parts complete a finding in most reports:

- A **significance rating** is the priority the auditor gives a finding, such as High, Medium or Low, based on the likelihood and impact of its effect. GIAS requires internal auditors to prioritise each finding using the chief audit executive's methodology.
- A **management action plan** is management's response to a finding: the action it agrees to take, the owner (a role) and the due date. GIAS is clear that implementing the action is management's responsibility.

## 2. Writing each element well

**Condition: facts, not opinions.** State what was tested, how much, for which period, and what was found, with numbers. Name the evidence. Avoid adjectives such as "poor" or "weak"; let the facts speak.

**Criteria: cite the source.** Name the document, its version and the specific requirement: "Control C-031 in the control library (v4.2): access no longer needed is removed within five working days". If the only criterion is "best practice", ask whether management agreed it; GIAS Standard 13.4 expects criteria to be agreed with management or the board when the organisation's own are inadequate.

**Cause: ask "why?" until you reach something management can fix.** "The reviewer forgot" is a symptom. Asking why several times usually reaches a process or design cause: no reminder, no backup reviewer, no tracking of removal tickets, unclear ownership. GIAS expects auditors to work with management to identify root causes, because management often understands them better.

**Effect: realistic, specific, linked to risk.** Say what could happen, to what, and how likely, linked to the risk register where possible. Do not exaggerate ("the bank could collapse"), and do not understate an actual incident.

**Recommendation: address the cause, be specific, do not take over.** "Ensure compliance with the policy" is not a recommendation; it restates the criteria. A good recommendation names what should change, so that the cause is removed: "Add removal tickets to the review workflow, with an automatic escalation to the Head of IT Operations if a ticket is open after five working days." The auditor recommends; management decides and owns the action.

**Rating.** This course uses an illustrative three-level scale (organisations set their own):

| Rating | Course convention |
|---|---|
| High | Significant exposure now: likely to cause a material loss, a regulatory breach, a data breach or a failure of a key control; action expected within three months |
| Medium | A control does not operate as designed and the exposure is real but limited, or compensating controls reduce it; action expected within six months |
| Low | An isolated lapse or a documentation weakness with little exposure; action expected within twelve months |

## 3. Worked example: weak and strong versions

Gulf Meridian Bank's control C-077 requires all staff to complete security awareness training on joining and every year. A junior auditor drafts:

> **Weak.** Training is not done properly. Many staff have not done training. This is a serious risk to the bank. Recommendation: management should ensure compliance with the training policy.

The reviewer rewrites it:

| Element | Strong version |
|---|---|
| Condition | Of 25 staff selected at random from the 1,940 active staff on the HR system at 30 September 2026, 6 (24%) had not completed the annual training within 12 months, by 17 to 140 days. All 6 joined the bank's Contact Centre through an agency in 2025 |
| Criteria | Control C-077 (control library v4.2): all staff complete security awareness training on joining and every year. Information Security Policy v3.0, section 7 |
| Cause | Agency staff are created in the HR system with a contractor flag; the learning platform assigns annual training only to employees, so agency staff are never enrolled after their joining module |
| Effect | Contact Centre staff handle customer calls and card enquiries without current training on social engineering, increasing the likelihood of R-036 (phishing leads to stolen staff credentials) |
| Recommendation | Change the learning platform's assignment rule to include every active account in the HR system regardless of contract type, and add a monthly completion report by contract type to the CISO's dashboard |
| Rating | Medium: the exposure is real and affects a customer-facing team, but phishing simulations (also part of C-077) still reach agency staff |
| Management action | The CISO will change the assignment rule and enrol all agency staff by 31 December 2026; the HR Business Partner will confirm the contract-type report from January 2027 |

Notice what changed: numbers and the population replace "many"; the criteria cite the control and policy; the cause explains why, which also explains why the problem is concentrated in one team; the effect links to a risk ID; the recommendation fixes the cause instead of restating the rule.

## 4. Does the evidence support a finding?

Before a finding goes into a report, test it. This is the analysis step that separates a reliable auditor from one who reports every oddity. Ask these questions in order:

1. **Are the criteria valid and applicable?** Is the requirement real, approved, in force during the period and applicable to this system? A draft standard that management never approved is weak criteria.
2. **Is the condition a verified fact?** Is it based on evidence the auditor obtained or checked (Lesson S09-L04), or on a summary, a rumour or one person's statement?
3. **Is the evidence sufficient?** Was the population complete, the sample big enough and spread across the period? Would a competent colleague reach the same result from the same working papers?
4. **Is there another explanation?** An approved, unexpired exception (Session 03); a compensating control; an item outside the test period or scope; a timing difference; a correction made the same day. Any of these can mean the requirement was met, or that the risk was accepted properly.
5. **Does it matter?** What is the effect, and how significant is it? An isolated, trivial lapse may be reported as low or raised orally.

The answers lead to one of five outcomes:

| Outcome | When | What the auditor does |
|---|---|---|
| Finding | Valid criteria, verified condition, sufficient evidence, no acceptable explanation | Write it with all five elements and a rating |
| No finding | The evidence shows the control met the criteria, including after explaining apparent exceptions | Record the test as passed; this supports assurance in the conclusion |
| Opportunity for improvement | The criteria are met, but a change would make the control stronger or more efficient | Report separately from findings, clearly labelled, without a rating |
| More evidence needed | The evidence is not yet reliable or sufficient to decide | Do more work: extend the sample, obtain source data, corroborate; do not report yet |
| Scope limitation | Evidence needed for the conclusion cannot be obtained | Report the limitation; GIAS requires the auditor to decide whether the lack of evidence is itself a finding |

An **opportunity for improvement** is an audit result where the criteria are met but a change would make a control or process more effective or efficient; it is reported separately from findings. A **scope limitation** is a restriction, such as missing records or refused access, that stops the auditor obtaining the evidence needed to reach a conclusion on part of the audit scope.

Fair presentation, one of ISO 19011's principles, cuts both ways: do not report a finding the evidence does not support, and do not leave out one it does. If management disputes a finding, GIAS expects the auditor to follow an established process that lets both sides state their positions, and the report records unresolved disagreement.

## GCC case

During Gulf Meridian Bank's resilience audit, a junior auditor brings three draft findings to the senior auditor:

1. "The disaster recovery site has weak physical security." Evidence: a comment from a facilities officer over coffee that "the colocation guards don't check badges carefully".
2. "Backups failed on 14 and 15 June." Evidence: the backup system log shows the core banking job failed on both nights; the same log shows a manual rerun completed successfully on each morning before 09:00, with incident tickets linked.
3. "Three firewall rules allow any source to reach the card platform." Evidence: a rule export the auditor took herself on 12 October, compared with the Network Security Standard v2.1 requirement that card platform rules name specific sources; the change records show the rules were added during an outage in May and never reviewed.

Questions:

1. For each draft, which outcome does the evidence support: finding, no finding, opportunity for improvement, more evidence needed or scope limitation? Explain using the five questions.
2. For draft 3, write the criteria, a likely root cause, the effect and a recommendation.
3. What extra work, if any, would turn draft 1 into something the auditor could report?

## Knowledge check

1. A draft cause says: "Privileged access reviews were not performed in Q2." What is wrong with it?

Answer: It restates the condition. A cause explains why the reviews were not performed, for example no backup reviewer when the system owner is on leave.

2. A recommendation says: "IT should ensure compliance with the Access Control Standard." Why is this weak?

Answer: It restates the criteria and does not address the cause. A good recommendation names the specific change that would stop the problem recurring.

3. An auditor finds two MFA-exempt accounts. The exception register shows both are covered by an approved, unexpired exception with compensating controls. Is this a finding?

Answer: Not as a non-compliance: the requirement was waived through the proper process and the risk was accepted. The auditor checks that the compensating controls operate and that the exception has an expiry date, and may raise an issue only if they do not.

## Key terms

- **Audit finding** — A documented difference between what should be in place (the criteria) and what was found (the condition), with its cause, its effect and a recommendation.
- **Condition** — What the auditor actually found, stated as verified facts with numbers, dates, the period and the sample tested.
- **Criteria (in a finding)** — The requirement, standard or expectation the condition is compared with, with its source and version; ISO 19011 calls them audit criteria.
- **Effect** — The risk, or the actual consequence, that results from the difference between the criteria and the condition, ideally linked to the risk register.
- **Management action plan** — Management's response to an audit finding: the action it agrees to take, the owner (a role) and the due date.
- **Opportunity for improvement** — An audit result where the criteria are met but a change would make a control or process more effective or efficient; reported separately from findings.
- **Recommendation** — The action the auditor proposes to correct the condition and address its root cause.
- **Root cause** — The underlying reason for the difference between the criteria and the condition; fixing it should stop the problem recurring.
- **Scope limitation** — A restriction, such as missing records or refused access, that stops the auditor obtaining the evidence needed to reach a conclusion on part of the audit scope.
- **Significance rating** — The priority an auditor gives a finding, such as High, Medium or Low, based on the likelihood and impact of its effect.

## Summary

- A finding has five elements: condition (what is), criteria (what should be), cause (why), effect (so what) and recommendation (what to do), plus a significance rating and management's action plan. GIAS 2024 Standards 14.3 and 14.4 describe the same elements.
- Conditions are facts with numbers; criteria cite their source; causes go beyond symptoms; effects are realistic and linked to risk; recommendations remove the cause.
- Before reporting, test the finding: valid criteria, verified condition, sufficient evidence, no other explanation, real significance.
- Not every exception is a finding: approved exceptions, same-day corrections and out-of-scope items can explain it; rumours and summaries need more evidence first.
- **Practical takeaway:** read every draft finding as the person who must fix it. If they could argue with a fact, ask "so what?" or fix the symptom without touching the cause, rewrite it.

## References

- *Global Internal Audit Standards*, 2024 (effective 9 January 2025), Standards 13.4, 14.1, 14.3 and 14.4, The Institute of Internal Auditors: https://www.theiia.org/en/standards/2024-standards/global-internal-audit-standards/
- ISO 19011:2026 *Guidelines for auditing management systems*, ISO: https://committee.iso.org/standard/88984.html
- *Assurance and Advice in Support of Effective Governance: Three Lines Model*, Statement of Position, 8 July 2026, The Institute of Internal Auditors: https://www.theiia.org/en/resources/statements-of-position/
