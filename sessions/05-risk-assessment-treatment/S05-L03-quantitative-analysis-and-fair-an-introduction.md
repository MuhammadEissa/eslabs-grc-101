# S05-L03 — Quantitative analysis and FAIR: an introduction

## Overview

A board member looks at a red cell on the heat map and asks: "How much could this cost us, and is the AED 2 million you want for the fix worth it?" A 5 × 5 matrix cannot answer that question. Quantitative analysis can, if it is done honestly. This lesson explains the basic idea of quantitative risk analysis, introduces FAIR, the most widely used model for putting information risk in financial terms, and shows what it can and cannot tell you. It is an introduction: the aim is to understand the model and read a FAIR result, not to run a full analysis.

## Learning objectives

- **GRC101-S05-O3** Explain quantitative analysis and FAIR at an introductory level

## 1. Why quantify?

**Quantitative risk analysis** is estimating risk in numbers that keep their meaning outside the assessment, usually how often a loss could occur per year and how much it would cost. "AED 3 million a year" means the same thing to the risk team, the finance team and the board. "High" does not.

NIST SP 800-30 Rev. 1 sums up the trade-off. Quantitative assessment "most effectively supports cost-benefit analyses of alternative risk responses", but "the meaning of the quantitative results may not always be clear and may require interpretation and explanation". NIST also warns that rigour is lost "when subjective determinations are buried within the quantitative assessments".

| | Qualitative matrix | Quantitative analysis |
|---|---|---|
| Output | A level: Low, Medium, High, Critical | A range of possible loss in money, per year |
| Speed | Fast; many risks in one workshop | Slower; usually a few important risks |
| Good for | Sorting and reporting a whole register | Comparing treatment options, budgets, insurance and capacity |
| Weakness | Cannot compare cost with benefit; scores invite false arithmetic | Needs data and estimating skill; numbers can look more certain than they are |

The two are not rivals. Many organisations rate the whole register qualitatively and use quantitative analysis for the handful of risks where a large spending decision depends on the answer.

## 2. The basic idea: how often, and how much

Every quantitative method rests on two questions, the same two as the matrix, asked in numbers:

- **How often** could the loss happen in a year?
- **How much** would it cost each time?

Multiplying the two gives a rough expected annual loss. If a fraud happens about twice a year and costs about AED 500,000 each time, the expected loss is about AED 1 million a year.

That single figure hides something important: **uncertainty**. Nobody knows that the fraud will happen exactly twice or cost exactly AED 500,000. Good quantitative analysis therefore works with **ranges**, for example "between once and five times a year, most likely twice", and shows the spread of possible results, not one number. Ranges should come from evidence where it exists (the organisation's own incident and loss records, insurance claims, industry reports) and from people who know the area where it does not, with the reasoning written down.

A **Monte Carlo simulation** is a calculation that draws thousands of random values from estimated ranges and combines them to show the spread of possible outcomes. It answers questions a single figure cannot, such as "in a bad year, one year in ten, how much could we lose?".

## 3. FAIR: a model for information risk

**FAIR (Factor Analysis of Information Risk)** is a model for analysing information risk in financial terms, published by The Open Group as the Open FAIR standards, which breaks risk into how often loss is likely to happen and how large it is likely to be. The Open FAIR body of knowledge has two standards from The Open Group: the **Risk Taxonomy (O-RT)**, which defines the factors (version 3.1), and **Risk Analysis (O-RA)**, which describes how to carry out an analysis (version 2.1).

In FAIR, risk is not a thing you can point to. It is expressed as the probable frequency and the probable magnitude of future loss. Each of those two halves is broken into factors that are easier to estimate.

```text
                                   RISK
             probable frequency and probable magnitude of future loss
                     /                                   \
       LOSS EVENT FREQUENCY                         LOSS MAGNITUDE
          /              \                          /            \
 THREAT EVENT        SUSCEPTIBILITY          PRIMARY LOSS    SECONDARY LOSS
  FREQUENCY       (earlier: vulnerability)
```

*Course diagram simplified from the Open FAIR taxonomy; the lower levels of the taxonomy are not shown.*

**The frequency side**

- **Threat event frequency** is, in FAIR, how often within a given period a threat source is likely to act against an asset, whether or not it succeeds. For example, how many fraudulent payment requests arrive in a year.
- **Susceptibility** is, in FAIR, the probability that a threat event becomes a loss event; earlier FAIR material calls it vulnerability. For example, the share of fraudulent requests that get past the checks. Note the different meaning: in the course glossary, a vulnerability is a weakness; in FAIR, the same word was used for a probability. Current FAIR material accepts "susceptibility" to avoid the confusion.
- **Loss event frequency** is, in FAIR, how often within a given period, usually a year, a threat event is likely to turn into a loss. Put simply, threat event frequency multiplied by susceptibility.

**The magnitude side**

- **Loss magnitude** is, in FAIR, the likely size of the loss from one loss event, made up of primary and secondary loss.
- **Primary loss** is, in FAIR, the loss that falls directly on the organisation from the event itself, such as lost funds, response costs and downtime.
- **Secondary loss** is, in FAIR, the further loss that comes from the reactions of others, such as regulators, customers and the media, after the event. Fines, compensation and lost customers sit here.

The model's value is that each factor points to something you can measure or reason about, and to a control that acts on it. Some controls reduce how often losses happen (fewer threat events, lower susceptibility); others limit how much each loss costs. The Open Group's 2020 update of the standards named these two groups loss prevention controls and loss mitigation controls.

## 4. A worked example at Gulf Meridian Bank

The bank's finance team pays thousands of suppliers. Criminals sometimes email the team pretending to be a supplier and ask for the supplier's bank account to be changed. The bank's policy says every change must be confirmed by phoning the supplier on a known number, but internal audit found that 3 of 20 sampled changes had not been called back during month-end pressure.

*All figures below are illustrative estimates for the fictional bank. They are not industry data.*

| Factor | Estimate (range, most likely) | Where it comes from |
|---|---|---|
| Threat event frequency | 6 to 20 fraudulent change requests a year, most likely 10 | The bank's own log of suspicious requests over three years |
| Susceptibility | 5% to 20%, most likely 10% | Audit sample (3 of 20 changes not called back); not every skipped check meets a fraudster |
| Loss event frequency | Most likely about 1 a year (10 × 10%) | Calculated |
| Primary loss per event | AED 0.3 million to 3 million, most likely 0.8 million | Size of typical supplier payments, less likely recovery |
| Secondary loss per event | AED 0.05 million to 0.5 million, most likely 0.1 million | Investigation, reporting and supplier relationship costs |

Using only the most likely values, the expected loss is about 1 event × AED 0.9 million ≈ **AED 0.9 million a year**.

A Monte Carlo simulation run for this course on the full ranges gives a different picture: an **average of about AED 2.2 million a year**, and **in one year in ten, a loss above about AED 5 million**. The average is higher than the "most likely" figure because the ranges stretch further upwards than downwards: a bad year with two or three large frauds pulls the average up. This is exactly the information a single "most likely" number hides.

Now the decision. The finance director proposes a system change: bank-detail changes cannot be released until a second person confirms them through a separate channel. It costs about AED 250,000 a year to run. The team estimates it would cut susceptibility to 1%–5% (most likely 2%). Rerunning the simulation gives an average of about **AED 0.5 million a year**. The control reduces the expected annual loss by roughly AED 1.7 million for a cost of AED 0.25 million, a clear case that the board can understand. The same risk on a 5 × 5 matrix might move from "High" to "Medium", which says nothing about whether the money is well spent.

## 5. Limits, and when to use FAIR

- **Garbage in, garbage out.** A FAIR result is only as good as its estimates. Always show the ranges and where each one came from.
- **Effort.** A careful FAIR analysis of one scenario can take days. Use it for the few risks where a decision turns on money: large investments, insurance, risks close to appetite or capacity.
- **Scope the scenario tightly.** FAIR analyses one clearly defined loss scenario at a time, which is another reason Session 04's well-formed risk statements matter.
- **Communicate uncertainty.** Report ranges and "one year in ten" figures, not a single number with false precision.
- **It works with the other methods.** The Open Group positions FAIR as a way of measuring risk that can support frameworks such as ISO/IEC 27005 and NIST SP 800-30, not replace them. A FAIR result can also be mapped back onto a qualitative band in the register.

This course stays at introductory level. Running FAIR properly needs training in estimating and in the full taxonomy, which goes beyond a foundation course.

## GCC case

Gulf Meridian Bank's Chief Financial Officer (CFO) asks the CISO: "The heat map says ransomware is Critical. What is the number? The insurer is offering cover of up to AED 50 million for a premium of AED 1.2 million a year, and I need to know whether to buy it." The CISO's team has two weeks.

1. Which FAIR factors would the team need to estimate for a ransomware scenario on the core banking platform? Give one example source of evidence for each.
2. Which parts of the loss could insurance cover, and which could it not? Use the primary and secondary loss distinction.
3. The team's first estimate is "AED 40 million". What should the CFO ask for instead of a single figure, and why?

## Knowledge check

1. In FAIR, what are the two halves into which risk is broken down?

Answer: Loss event frequency (how often a loss is likely to happen in a period) and loss magnitude (how large each loss is likely to be).

2. Why does a quantitative analysis use ranges rather than single values?

Answer: Because the frequency and size of future losses are uncertain. Ranges capture that uncertainty, and a simulation turns them into a spread of possible annual losses, including bad years, which a single figure would hide.

3. A colleague says "FAIR replaces our ISO/IEC 27005 risk process." Is that right?

Answer: No. FAIR is a model for analysing and measuring risk in financial terms. It can be used inside a process such as ISO/IEC 27005 or NIST SP 800-30, typically for the most important risks, not as a replacement for the whole process.

## Key terms

- **FAIR (Factor Analysis of Information Risk)** — A model for analysing information risk in financial terms, published by The Open Group as the Open FAIR standards, which breaks risk into how often loss is likely to happen and how large it is likely to be.
- **Loss event frequency** — In FAIR, how often within a given period, usually a year, a threat event is likely to turn into a loss.
- **Loss magnitude** — In FAIR, the likely size of the loss from one loss event, made up of primary and secondary loss.
- **Monte Carlo simulation** — A calculation that draws thousands of random values from estimated ranges and combines them to show the spread of possible outcomes.
- **Primary loss** — In FAIR, the loss that falls directly on the organisation from the event itself, such as lost funds, response costs and downtime.
- **Quantitative risk analysis** — Estimating risk in numbers that keep their meaning outside the assessment, usually how often a loss could occur per year and how much it would cost.
- **Secondary loss** — In FAIR, the further loss that comes from the reactions of others, such as regulators, customers and the media, after the event.
- **Susceptibility** — In FAIR, the probability that a threat event becomes a loss event; earlier FAIR material calls it vulnerability.
- **Threat event frequency** — In FAIR, how often within a given period a threat source is likely to act against an asset, whether or not it succeeds.

## Summary

- Quantitative analysis expresses risk in money and frequency, which supports cost-benefit decisions that a matrix cannot.
- Honest quantitative analysis uses ranges and shows the spread of results, often with a Monte Carlo simulation.
- FAIR (Open FAIR: O-RT and O-RA, The Open Group) breaks risk into loss event frequency (threat event frequency and susceptibility) and loss magnitude (primary and secondary loss).
- Use FAIR for the few risks where a decision depends on money, show where every estimate comes from, and report ranges.
- **Practical takeaway:** when someone gives you a single figure for a risk, ask "What is the range, and what is the one-year-in-ten figure?"

## References

- The Open Group Standard for Risk Taxonomy (O-RT), Version 3.1, The Open Group: https://pubs.opengroup.org/security/o-rt
- The Open Group Standard for Risk Analysis (O-RA), Version 2.1, The Open Group: https://pubs.opengroup.org/security/o-ra
- "Updates to the Open FAIR Body of Knowledge, Part 2", The Open Group blog, December 2020: https://blog.opengroup.org/2020/12/02/updates-to-the-open-fair-body-of-knowledge-part-2
- NIST SP 800-30 Rev. 1 *Guide for Conducting Risk Assessments*, September 2012 (Sec. 2.3.2), National Institute of Standards and Technology: https://csrc.nist.gov/pubs/sp/800/30/r1/final
