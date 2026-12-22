# S04-L03 — Risk appetite, tolerance and capacity

## Overview

A risk rated "High" means nothing until someone says how much risk the organisation is prepared to take. That yardstick comes from three related ideas: risk appetite, risk tolerance and risk capacity. They are often confused, and different standards use the words in slightly different ways. This lesson gives you clear working definitions, shows how the three relate, and shows how to recognise each one in a real appetite statement.

## Learning objectives

- **GRC101-S04-O3** Distinguish risk appetite, tolerance and capacity

## 1. Why the board needs a yardstick

In Session 01 you learned that governance gives risk management its yardstick. Without one, every risk discussion turns into opinion: the business says a risk is acceptable, the risk function says it is not, and nobody can settle the argument.

Three questions settle it:

| Question | Concept | Who decides |
|---|---|---|
| How much risk are we **willing** to take to achieve our objectives? | Risk appetite | The board |
| How far from our target are we prepared to **let a specific measure move** before we act? | Risk tolerance | Senior management, within the board's appetite |
| How much risk **could we bear** before the organisation fails, loses its licence or cannot meet essential obligations? | Risk capacity | A fact about the organisation, which the board must understand |

Appetite is a choice. Capacity is a limit. Tolerance turns the choice into measures that people can work with.

## 2. Risk appetite

The course glossary defines **risk appetite** as the types and amount of risk an organisation is willing to accept in pursuit of its objectives; the board sets it. This matches the main sources:

- NIST IR 8286r1, citing COSO's 2017 framework, describes it as "the amount and type of risk that an organization is willing to take in meeting its objectives", and NIST adds that it "is established by the enterprise's most senior-level leadership".
- ISO/IEC 27005:2022, using the ISO Guide 73:2009 definition, calls it the "amount and type of risk that an organization is willing to pursue or retain".

Notice the phrase "types and amount". A good appetite is not one number for the whole organisation. A bank may have a **low** appetite for risks to customer data and regulatory compliance, a **moderate** appetite for the risk that comes with launching new digital products, and a **higher** appetite for some credit risk, because lending is how it earns money.

Appetite is usually written down in a **risk appetite statement**: a board-approved document that expresses the risk appetite in words and, where possible, in measurable tolerances for the main risk categories. COSO's framework includes "Defines Risk Appetite" among its twenty principles, and describes the board's role as "reviewing, challenging, and concurring with management on" the proposed strategy and risk appetite.

## 3. Risk tolerance

This is where the sources diverge, so be precise about which meaning you are using.

**Meaning 1: acceptable variation around a measure.** NIST IR 8286r1, quoting the US government's guidance for federal agencies (OMB Circular A-123), describes risk tolerance as "the acceptable level of variance in performance relative to the achievement of objectives", generally set "at the program, objective, or component level". NIST gives a neat pair of examples:

- Appetite: "Email service shall be available during the large majority of a 24-hour period."
- Tolerance: "Email services shall not be interrupted for more than five minutes during core hours."

The appetite is broad and directional. The tolerance is narrower, specific and measurable, so you can tell when it has been breached.

**Meaning 2: readiness to bear risk after treatment.** ISO Guide 73:2009 (now withdrawn and replaced by ISO 31073:2022) and some NIST publications define risk tolerance as an organisation's or stakeholder's readiness to bear the risk after treatment in order to achieve its objectives. In this sense, tolerance is close to "how much residual risk we will live with".

The two meanings are compatible: both describe the boundary of what is acceptable. This course uses the first, more practical one. **Risk tolerance** is the acceptable variation around a specific objective or risk measure, usually set as a measurable limit within the risk appetite; some standards use the term for the readiness to bear risk after treatment.

Be aware that the terms are used inconsistently. The NIST online glossary lists ten different definitions of risk tolerance from different NIST publications, and NIST SP 800-39 uses "risk tolerance" to cover both appetite and tolerance. When you join an organisation, find its own definitions in its risk management policy and use them consistently.

Tolerances are watched with metrics that warn when a risk is moving towards its limit. These are called key risk indicators (KRIs), and Session 05 teaches how to design them. NIST notes that such measurements "demonstrate where risk tolerances have been exceeded or validate that the enterprise is operating within the defined appetite".

## 4. Risk capacity

**Risk capacity** is the maximum amount of risk the organisation can bear before its survival, solvency, licence or other essential obligations are threatened. It is not a preference; it is a limit set by the organisation's resources and obligations. Examples:

- **A bank:** the size of loss it could absorb before its capital fell below the regulator's minimum requirement.
- **A hospital:** the length of time it could run without its electronic medical record before patient safety could no longer be maintained.
- **A government entity:** the length of disruption to a critical public service that it could bear before it failed in its legal duty to residents.

ISO 31000:2018 does not define risk capacity, and the COSO 2017 Executive Summary does not define it either. The definition above is this course's working definition, consistent with how enterprise risk management practitioners use the term.

Regulatory obligations often set or shape capacity. When a regulator sets a minimum requirement, the organisation cannot choose an appetite that would breach it. This course explains regulatory obligations at foundation level only; it is not legal advice, and you should always check the actual rules that apply to your organisation.

## 5. How the three fit together

```text
   0 --------------------------------------------------------------> more risk
   |<------ APPETITE ------>|
   (what we choose to take)
   |<----------- TOLERANCES ---------->|
   (measurable limits for specific objectives; breach = act or escalate)
   |<-------------------------- CAPACITY ------------------------->|
   (what we could bear before failure; never plan to reach it)
```

*Course diagram. The order shown is the usual design, not a rule from a standard.*

Three rules follow:

1. **Appetite must sit well inside capacity.** A board that sets an appetite close to, or above, capacity is betting the organisation. The gap between them is the safety margin for things that were not foreseen.
2. **Tolerances put appetite into practice.** "Low appetite for service disruption" becomes "core banking unavailable for no more than two hours in a month" and "no more than three severity-1 incidents in a quarter".
3. **A breached tolerance is a trigger, not a disaster.** It means the risk owner must act or escalate. If a risk sits outside appetite, the options are to treat it, to escalate it for a decision by someone with the authority to accept it, or to stop the activity.

This is also why **risk acceptance**, a documented decision, by someone with the authority to make it, to keep a risk without further treatment, usually within risk appetite and for a set period, needs an appetite to refer to. A risk owner who accepts a risk outside appetite without escalating has exceeded their authority. The same logic applies to policy exceptions, covered in Session 03: an exception is a form of risk acceptance and must sit within appetite or be escalated.

## 6. Recognising each in practice

When you read an appetite document, sort each statement with these tests:

| Test | If yes, it is probably… |
|---|---|
| Does it express a broad willingness or unwillingness to take a type of risk ("low appetite for…", "willing to accept moderate risk in…")? | Appetite |
| Does it set a specific, measurable limit or threshold for one objective or measure, with an action when it is crossed? | Tolerance |
| Does it describe the most the organisation could absorb before failing or breaching an essential obligation? | Capacity |
| Does it tell people what to do ("all staff must…")? | None of the three: it is a policy requirement or a control |

The last row matters. Appetite statements are often padded with rules ("all laptops must be encrypted"). Those are controls that help the organisation stay within appetite, not statements of appetite.

## GCC case

Gulf Meridian Bank is a fictional UAE bank. The Chief Risk Officer is drafting the information security section of the bank's risk appetite statement for the board risk committee. The draft says:

- "The bank has no appetite for cyber risk."
- "The bank will patch all vulnerabilities immediately."
- "Customer-facing digital channels must be available 99.5% of the time each month; below 99.0% is escalated to the risk committee."
- "The bank's capital could absorb operational losses of roughly AED 300 million before falling below the regulator's minimum."

1. What is wrong with "no appetite for cyber risk"? Rewrite it so it is realistic and still strict.
2. Classify each of the other three statements as appetite, tolerance, capacity or none of these, and explain.
3. If a new digital product would expose the bank to a possible loss of AED 250 million, what should the risk committee consider, using the ideas of appetite and capacity?

## Knowledge check

1. In one sentence each, define risk appetite, risk tolerance and risk capacity.

Answer: Risk appetite is the types and amount of risk the organisation is willing to accept in pursuit of its objectives, set by the board. Risk tolerance is the acceptable variation around a specific objective or measure, set as a measurable limit within appetite. Risk capacity is the maximum risk the organisation could bear before its survival, solvency, licence or essential obligations are threatened.

2. Al Noor Health's board says it has "a very low appetite for risks to patient safety". The pharmacy director then sets a limit: "no more than two dispensing-system outages longer than 15 minutes per quarter". Which is the appetite and which is the tolerance?

Answer: The board's statement is the appetite: broad, by risk type, set by the board. The pharmacy director's limit is a tolerance: specific, measurable and set within the appetite.

3. Why should a board never set its appetite equal to its capacity?

Answer: Because appetite is what the organisation plans to take, and plans are often wrong. If appetite equals capacity, any unforeseen loss or misjudgement pushes the organisation past the point it can survive. The gap between appetite and capacity is the safety margin.

## Key terms

- **Risk acceptance** — A documented decision, by someone with the authority to make it, to keep a risk without further treatment, usually within risk appetite and for a set period.
- **Risk appetite** — The types and amount of risk an organisation is willing to accept in pursuit of its objectives; the board sets it.
- **Risk appetite statement** — A board-approved document that expresses the risk appetite in words and, where possible, in measurable tolerances for the main risk categories.
- **Risk capacity** — The maximum amount of risk the organisation can bear before its survival, solvency, licence or other essential obligations are threatened.
- **Risk tolerance** — The acceptable variation around a specific objective or risk measure, usually set as a measurable limit within the risk appetite; some standards use the term for the readiness to bear risk after treatment.

## Summary

- Appetite is a choice made by the board; capacity is a limit set by resources and obligations; tolerances turn appetite into measurable limits.
- Sources use "risk tolerance" in different ways; this course uses "acceptable variation around a specific measure", and you should follow your organisation's own definitions.
- Appetite should sit well inside capacity; a breached tolerance triggers action or escalation.
- Risk acceptance and policy exceptions only make sense against a stated appetite.
- **Practical takeaway:** when you read an appetite statement, sort every line into appetite, tolerance, capacity or control. If there are no measurable tolerances, nobody can tell when the organisation is outside its appetite.

## References

- *Enterprise Risk Management — Integrating with Strategy and Performance*, Executive Summary, June 2017, Committee of Sponsoring Organizations of the Treadway Commission (COSO): https://www.coso.org/_files/ugd/3059fc_61ea5985b03c4293960642fdce408eaa.pdf
- NIST IR 8286r1 *Integrating Cybersecurity and Enterprise Risk Management (ERM)*, December 2025, National Institute of Standards and Technology: https://doi.org/10.6028/NIST.IR.8286r1
- NIST Computer Security Resource Center glossary, "risk tolerance": https://csrc.nist.gov/glossary/term/risk_tolerance
- ISO/IEC 27005:2022 *Information security, cybersecurity and privacy protection — Guidance on managing information security risks*, ISO/IEC: https://www.iso.org/standard/80585.html
- ISO Guide 73:2009 *Risk management — Vocabulary* (withdrawn; replaced by ISO 31073:2022): https://www.iso.org/standard/44651.html
