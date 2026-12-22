# S04-L05 — Writing well-formed risk statements

## Overview

The risk statement is the most-read line in any risk register, and it is often the weakest. "Cyber risk", "the firewall" or "lack of budget" cannot be rated, owned or treated, because nobody knows what they mean. This lesson teaches a simple three-part structure, cause → event → consequence, gives you tests to check any statement, and shows how to repair the most common weak statements you will find in real registers.

## Learning objectives

- **GRC101-S04-O5** Write well-formed risk statements (cause → event → consequence)
- **GRC101-S04-O2** Define risk, likelihood, impact, inherent/residual risk and risk owner

## 1. Why the wording matters

A **risk statement** is a one- or two-sentence description of a risk that names its cause, the uncertain event and the consequence for an objective. Everything else in the register depends on it:

- **Rating.** You cannot judge likelihood or consequence until you know what event and what consequence you are rating.
- **Ownership.** The consequence tells you whose objectives are hurt, so it tells you who should own the risk.
- **Treatment.** The cause tells you where controls can act. Remove or weaken the cause, and the likelihood falls; limit the damage, and the consequence falls.
- **Reporting.** A board member should understand the statement without a glossary.

NIST makes the same point in IR 8286r1: risks expressed "outside of their context", such as "I'm worried about floods", "cannot be analyzed or considered without additional information".

## 2. The cause → event → consequence structure

The structure follows directly from the vocabulary in Lesson S04-L01. ISO 31000:2018 says that risk is usually expressed in terms of risk sources, potential events, their consequences and their likelihood. ISO/IEC 27005:2022 defines a **risk scenario** as a sequence or combination of events leading from an initial cause to an unwanted consequence. A risk statement is a short, written risk scenario.

| Part | What it says | Question to ask |
|---|---|---|
| Cause | The risk source or condition that exists now: a threat, a vulnerability, a change, a dependency | Why could this happen? |
| Event | The uncertain thing that might happen | What exactly might happen? |
| Consequence | The effect on one or more named objectives | So what, for whom? |

The course template, also used in Session 01's register example, is:

```text
Because <cause>, <event> could happen, leading to <consequence for an objective>.
```

NIST IR 8286r1 uses an "if … then" form for the same idea. Its example, "(as expressed in cause-and-effect terminology)", is: "If a hurricane causes a storm surge, it could flood the data center and damage multiple critical file servers causing lost revenue due to a business disruption." Either form is fine, provided all three parts are present and the organisation uses one form consistently.

A worked example from Gulf Meridian Bank:

| | |
|---|---|
| Weak | "Third-party risk." |
| Cause | The bank's card-processing supplier has remote access to the card system through a shared account |
| Event | An attacker who compromises the supplier uses that access to reach card data |
| Consequence | Disclosure of customers' card data, card reissue costs, fines under the card industry's rules and loss of customer trust |
| Well formed | "Because the card-processing supplier connects to the card system through a shared remote-access account, an attacker who compromises the supplier could use that access to steal card data, leading to customer harm, reissue costs, penalties and loss of trust." |

## 3. Five tests for a good risk statement

Run every statement through these tests before it goes into the register.

1. **Is it uncertain?** If it has already happened or is certain, it is an issue, not a risk. An **issue** is something that has already happened or is certain, which is managed as an incident or problem, not as a risk; it may reveal risks that belong in the register.
2. **Are all three parts present?** Cause, event and consequence, each specific enough to act on.
3. **Is it one risk?** A statement joined with several "and"s often hides several risks with different owners and different ratings. Split them.
4. **Is the consequence linked to an objective?** "Data breach" is an event. The consequence is what the breach does to patients, customers, money, operations, compliance or reputation.
5. **Could someone rate and own it?** If two experienced people would picture very different events when they read it, it is too vague to rate. If nobody would recognise it as theirs, it is missing a business consequence.

Two optional additions make good statements better: the asset or process affected, and a time frame where it matters ("during month-end processing").

## 4. Common weak statements and how to fix them

| Weak pattern | Example | What is wrong | How to fix |
|---|---|---|---|
| A thing | "The core banking server" | An asset, not a risk | Ask what could happen to it, why, and with what effect |
| A cause only | "No multi-factor authentication on email" | A missing control or weakness; the event and consequence are missing | Use it as the cause; add the event and consequence |
| An event only | "Ransomware attack" | No cause to treat, no consequence to rate | Add the specific route in and the effect on objectives |
| A consequence only | "Reputational damage" | An outcome of many possible risks | Work backwards: which events could cause this, and why? |
| A rating or a label | "Cyber risk is high" | A judgement, not a description | Describe the scenario behind the rating, then rate it |
| An issue | "Backups failed last weekend" | Already happened, so it is an issue | Handle it as an incident; record the forward-looking risk it reveals |
| A bundle | "Staff could click phishing links and backups could fail and the vendor may go bust" | Three risks with different causes and owners | Split into separate statements |
| A wish | "Need more security budget" | A proposed solution, not a risk | Ask what the budget would prevent; write that risk |

A note on "the lack of a control" statements. Weak registers are full of entries such as "Lack of data loss prevention tool". These presuppose the answer. The real risk might be better treated another way, or might already be low. Write the risk; let the treatment decision come later in the process.

## 5. From statement to register entry

A well-formed statement is the start of the register entry, not the whole of it. Once it is written:

1. **Name the risk owner**: the person whose objective is in the consequence and who has the authority to act (Lesson S04-L01).
2. **Record existing controls** that act on the cause or limit the consequence.
3. **Rate inherent and residual risk** against the organisation's criteria (Session 05 teaches the rating method).
4. **Evaluate** the residual rating against appetite and tolerances (Lesson S04-L03), and decide on treatment.

| Field | Gulf Meridian Bank example |
|---|---|
| Risk statement | Because the card-processing supplier connects to the card system through a shared remote-access account, an attacker who compromises the supplier could use that access to steal card data, leading to customer harm, reissue costs, penalties and loss of trust |
| Objective affected | Protect customer data; maintain compliance with card industry rules |
| Risk owner | Head of Cards |
| Existing controls | Supplier contract security clauses; quarterly supplier access review |
| Control gaps noted | Shared account; no multi-factor authentication on supplier access |

The CISO's team, a second-line role at Gulf Meridian Bank, helps write and challenge the statement. The Head of Cards owns the risk, because the consequences fall on the card business.

## GCC case

Al Noor Health's quality committee receives a risk report from the new Al Ain clinic. The top five risks are:

1. "IT risk."
2. "The clinic's Wi-Fi."
3. "Doctors share passwords and the generator is old and the lab system is slow."
4. "Patient complaints increased by 20% last quarter."
5. "Need a second internet line."

The committee chair says: "I cannot tell which of these is the most serious, or who is responsible for any of them."

1. For each of the five entries, name the weak pattern from section 4.
2. Rewrite entry 3 as separate, well-formed risk statements using the course template.
3. Entry 4 is an issue. Write one forward-looking risk statement that it might reveal, and suggest who should own it.

## Knowledge check

1. Identify the cause, event and consequence: "Because the pharmacy dispensing system has only one database server, a hardware failure could stop dispensing for several hours, delaying medication for inpatients."

Answer: Cause: the dispensing system depends on a single database server. Event: a hardware failure stops dispensing for several hours. Consequence: delayed medication for inpatients, which affects patient safety.

2. Why is "Lack of encryption on laptops" a weak risk statement?

Answer: It names only a cause (a missing control) and presupposes the solution. It has no event (for example, a laptop is lost or stolen and its data read) and no consequence for an objective (for example, disclosure of customer data leading to regulatory action and loss of trust).

3. A statement reads "Because of weak passwords, there could be a data breach." Which test does it fail most clearly, and how would you improve it?

Answer: The consequence test: "data breach" is an event, and no objective is named. A better version names whose data, which systems and the effect, for example "Because staff accounts on the patient portal use weak passwords without multi-factor authentication, an attacker could take over accounts and view patient records, leading to harm to patients, regulatory action and loss of trust."

## Key terms

- **Issue** — Something that has already happened or is certain, which is managed as an incident or problem, not as a risk; it may reveal risks that belong in the register.
- **Risk owner** — The person with the accountability and authority to manage a particular risk.
- **Risk scenario** — A sequence or combination of events leading from an initial cause to an unwanted consequence.
- **Risk statement** — A one- or two-sentence description of a risk that names its cause, the uncertain event and the consequence for an objective.

## Summary

- A risk statement names a cause, an uncertain event and a consequence for an objective; the course template is `Because <cause>, <event> could happen, leading to <consequence>`.
- It is the written form of a risk scenario (ISO/IEC 27005:2022) and follows ISO 31000's description of risk in terms of sources, events and consequences.
- Test every statement: uncertain, three parts, one risk, linked to an objective, rateable and ownable.
- Assets, causes, events, consequences, ratings, issues, bundles and wishes on their own are not risk statements.
- **Practical takeaway:** when you inherit a register, rewrite the ten most important statements first. Ratings, owners and treatments only become meaningful once the statements are clear.

## References

- ISO 31000:2018 *Risk management — Guidelines*, International Organization for Standardization (ISO): https://www.iso.org/standard/65694.html
- ISO/IEC 27005:2022 *Information security, cybersecurity and privacy protection — Guidance on managing information security risks*, ISO/IEC: https://www.iso.org/standard/80585.html
- NIST IR 8286r1 *Integrating Cybersecurity and Enterprise Risk Management (ERM)*, December 2025, National Institute of Standards and Technology: https://doi.org/10.6028/NIST.IR.8286r1
