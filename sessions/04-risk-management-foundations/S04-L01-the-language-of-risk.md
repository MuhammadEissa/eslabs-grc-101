# S04-L01 — The language of risk

## Overview

Risk management fails quietly when people use the same words to mean different things. One manager says "likelihood" and means "it happened twice last year"; another means "it feels unlikely". This lesson gives you the core risk vocabulary used by ISO 31000:2018 and ISO/IEC 27005:2022, so that every risk you record, rate or discuss later in the course rests on the same definitions.

## Learning objectives

- **GRC101-S04-O2** Define risk, likelihood, impact, inherent/residual risk and risk owner

## 1. Risk: the effect of uncertainty on objectives

Session 01 defined **risk** as the effect of uncertainty on objectives. This is the definition in clause 3.1 of ISO 31000:2018, *Risk management — Guidelines*, and ISO/IEC 27005:2022 uses the same words. Three parts of it matter in practice.

- **Objectives come first.** A risk only exists relative to something the organisation is trying to achieve: keep patients safe, process payments on time, meet a regulator's deadline. If you cannot name the objective, you cannot say how big the risk is.
- **Uncertainty is the source.** If something is certain, it is not a risk. A server that is already down is a problem to fix now, not a risk to assess.
- **The effect can go either way.** ISO 31000 notes that an effect is a deviation from the expected and "can be positive, negative or both". A new mobile app might bring more customers than planned, or fewer. Most GRC work concentrates on the downside, but a risk function that only ever says "no" misses opportunities.

The standard adds a useful hint about how to describe a risk: "Risk is usually expressed in terms of risk sources, potential events, their consequences and their likelihood" (ISO 31000:2018, 3.1, Note 4). The next two sections take those four words one at a time.

## 2. Risk source, event and consequence

**Risk source.** A **risk source** is something that alone or in combination has the potential to give rise to risk, such as a threat actor, a weakness or a change in circumstances. In information security, two kinds of risk source come up constantly:

- a **threat**, a potential cause of an incident that could harm a system or the organisation, for example a criminal ransomware group or a careless insider;
- a **vulnerability**, a weakness of an asset or control that could be exploited so that an event with a negative consequence occurs, for example an unpatched server or a shared administrator password.

A threat without a vulnerability usually does little harm, and a vulnerability nobody can exploit is mostly theoretical. Risk sources are causes, not risks.

**Event.** An **event** is an occurrence or change of a particular set of circumstances; it can also be something expected that does not happen. "An attacker encrypts the patient records database" is an event. So is "the backup does not run", and so is "the new regulation comes into force earlier than planned". ISO 31000 notes that an event can have several causes and several consequences.

**Consequence.** A **consequence** is the outcome of an event affecting objectives; it can be certain or uncertain, positive or negative, and is often called impact. ISO uses "consequence"; NIST SP 800-30 Rev. 1, which you will meet in Session 05, uses "impact". In this course the two words mean the same thing. ISO 31000 also warns that consequences can escalate "through cascading and cumulative effects": a two-hour outage of the pharmacy system becomes delayed medication, which becomes a patient-safety incident, which becomes a regulatory investigation.

```text
RISK SOURCE (cause)  -->  EVENT (what might happen)  -->  CONSEQUENCE (effect on objectives)
unpatched VPN            attacker gains remote access     patient data disclosed; services
appliance                to the hospital network          stopped; regulator notified
```

This chain is the backbone of a well-formed risk statement, which Lesson S04-L05 teaches in detail.

## 3. Likelihood and level of risk

**Likelihood** is the chance of something happening, whether described in words, as a probability or as a frequency over a period. ISO 31000 deliberately uses "likelihood" instead of "probability" because, in English, "probability" is often read as a mathematical term. Likelihood can be:

- **qualitative**: "rare", "possible", "almost certain";
- **semi-quantitative**: a 1–5 scale with defined meanings, such as "3 = could happen once in two to five years";
- **quantitative**: "a 10% chance in the next 12 months" or "about four times a year".

All three are legitimate. What is not legitimate is a scale nobody has defined. If "likely" means "this year" to one assessor and "this decade" to another, the ratings cannot be compared.

The **level of risk** is the significance of a risk, expressed as the combination of its consequences and their likelihood. A rare event with a catastrophic consequence and a frequent event with a minor consequence can end up at similar levels, which is why both dimensions are rated separately before they are combined. Session 05 teaches how to build and use a likelihood × impact matrix; for now, remember that a risk rating is always two judgements, not one. Each organisation defines its own scale, so the same word can cover different periods: Gulf Meridian Bank's scale in Session 05 uses "once in 1 to 5 years" for Possible.

| Word | Question it answers | Example |
|---|---|---|
| Risk source | What could cause it? | Phishing emails aimed at clinic staff |
| Event | What could happen? | A clinician's account is taken over |
| Consequence (impact) | What would that do to our objectives? | Patient records altered; treatment delayed |
| Likelihood | How likely is the event with that consequence? | Possible: once in two to five years on this clinic's scale |
| Level of risk | How significant is it overall? | High |

## 4. Inherent, residual and target risk

Risk registers usually rate a risk more than once.

**Inherent risk** is the level of a risk before taking account of existing controls. It answers the question "How bad would this be if we had no controls?". The COSO enterprise risk management framework (2017), as quoted in NIST IR 8286r1, describes it as the risk "in the absence of any direct or focused actions by management to alter its severity".

**Residual risk** is the level of risk that remains after existing controls and treatment. ISO/IEC 27005:2022 notes that residual risk can contain risks that were never identified, so a low residual rating is never a guarantee.

**Target residual risk** is the level of risk the organisation aims to reach after planned treatment, chosen in line with its risk appetite. COSO uses this idea, and adds that actual residual risk "should be equal to or less than the target residual risk".

Why record all three?

- **Inherent risk shows what the controls are worth.** If a risk is High inherent and Low residual, the controls are doing a lot of work, so they deserve testing. If one fails, the risk jumps back towards High.
- **Residual risk is what the risk owner actually carries today**, and it is what is compared with the risk appetite.
- **Target risk shows where the treatment plan is going**, so that the board can see whether the gap is closing.

A word of caution: residual ratings are only as good as the controls they assume. In Session 01's Gulf Meridian Bank example, risk R-014 was rated Medium residual "because C-031 operates", but the quarterly review had been done in only two of four quarters. A residual rating that assumes a control which is not operating is wrong, however neat the register looks.

## 5. The risk owner

The **risk owner** is the person with the accountability and authority to manage a particular risk. ISO/IEC 27005:2022 uses almost the same words: a person or entity "with the accountability and authority to manage a risk". Both parts matter:

- **Accountability**: the owner answers for the risk and for the decision to treat or accept it.
- **Authority**: the owner can actually do something, such as approve budget, change a process or stop an activity.

From Session 01 you know that the first line owns risk. In practice, the risk owner is usually the manager whose objectives the risk threatens: the head of the business unit, not the person who fixes the technology. The risk owner for "online banking unavailable during salary week" is the head of retail banking, not the server administrator. The administrator may own a control that reduces the risk; that makes them a **control owner**, the person accountable for making sure a control is designed, operated and evidenced as described, not the risk owner.

Signs that ownership is wrong:

- the "owner" is a team or a committee, not a named person;
- the owner is the risk function or the CISO for a business risk (second-line roles advise and challenge; they do not own business risk);
- the owner has no authority to fund or approve the treatment;
- nobody can say when the owner last looked at the risk.

## GCC case

Al Noor Health is a fictional hospital group in Abu Dhabi. Its risk register contains this entry, written by the IT department:

| Field | Entry |
|---|---|
| Risk | Pharmacy dispensing system |
| Likelihood | Likely |
| Impact | High |
| Inherent rating | High |
| Residual rating | Low |
| Existing controls | Daily backups; vendor support contract |
| Owner | IT department |

Last month a hospital pharmacist pointed out that the backups have never been test-restored, and that the vendor contract only covers office hours. The pharmacy runs 24 hours a day.

1. Using the vocabulary in this lesson, what is wrong with the "Risk" field? Suggest a risk source, an event and a consequence.
2. Is the residual rating of Low believable? Explain using the idea of residual risk.
3. Who should own this risk, and why is "IT department" not acceptable?

## Knowledge check

1. A colleague says "The likelihood of a phishing attack is 100%, so it isn't a risk any more." Is the colleague right?

Answer: Partly. Receiving phishing emails is near certain, so it is better treated as a threat or a fact of operating. The risk is the uncertain part: whether a phishing email leads to a compromised account, and what that would do to objectives. That event still has a likelihood below 100% and a range of consequences.

2. What is the difference between inherent and residual risk, and why would a risk register show both?

Answer: Inherent risk is the level before existing controls; residual risk is the level after existing controls and treatment. Showing both reveals how much the controls are relied on, so those controls can be prioritised for testing.

3. The CISO of Gulf Meridian Bank is named as the owner of the risk "Card fraud losses rise because of account takeover in the mobile app." Who is a better owner?

Answer: The head of the business that runs the mobile app and carries the fraud losses, for example the Head of Retail Banking or the Head of Cards. The CISO's function advises and challenges; it does not own the business risk.

## Key terms

- **Consequence** — The outcome of an event affecting objectives; it can be certain or uncertain, positive or negative, and is often called impact.
- **Control owner** — The person accountable for making sure a control is designed, operated and evidenced as described.
- **Event** — An occurrence or change of a particular set of circumstances; it can also be something expected that does not happen.
- **Inherent risk** — The level of a risk before taking account of existing controls.
- **Level of risk** — The significance of a risk, expressed as the combination of its consequences and their likelihood.
- **Likelihood** — The chance of something happening, whether described in words, as a probability or as a frequency over a period.
- **Residual risk** — The level of risk that remains after existing controls and treatment.
- **Risk** — The effect of uncertainty on objectives; in practice, something that might happen and would change what the organisation achieves, for better or worse, with most GRC work focused on the downside.
- **Risk owner** — The person with the accountability and authority to manage a particular risk.
- **Risk source** — Something that alone or in combination has the potential to give rise to risk, such as a threat actor, a weakness or a change in circumstances.
- **Target residual risk** — The level of risk the organisation aims to reach after planned treatment, chosen in line with its risk appetite.
- **Threat** — A potential cause of an incident that could harm a system or the organisation.
- **Vulnerability** — A weakness of an asset or control that could be exploited so that an event with a negative consequence occurs.

## Summary

- Risk is the effect of uncertainty on objectives: no objective, no risk; no uncertainty, no risk.
- A risk is described by its risk source (cause), event and consequence (impact), and rated by likelihood and consequence together to give a level of risk.
- Inherent risk is before existing controls, residual risk is after them, and target residual risk is where treatment is heading.
- The risk owner has both accountability and authority, and is usually the first-line manager whose objectives are at stake.
- **Practical takeaway:** before you rate any risk, check that it names an objective, a cause, an event and a consequence, and that its owner could actually fund the fix.

## References

- ISO 31000:2018 *Risk management — Guidelines*, International Organization for Standardization (ISO): https://www.iso.org/standard/65694.html
- ISO/IEC 27005:2022 *Information security, cybersecurity and privacy protection — Guidance on managing information security risks*, ISO/IEC: https://www.iso.org/standard/80585.html
- NIST IR 8286r1 *Integrating Cybersecurity and Enterprise Risk Management (ERM)*, December 2025, National Institute of Standards and Technology: https://doi.org/10.6028/NIST.IR.8286r1
- NIST SP 800-30 Rev. 1 *Guide for Conducting Risk Assessments*, September 2012, National Institute of Standards and Technology: https://csrc.nist.gov/pubs/sp/800/30/r1/final
