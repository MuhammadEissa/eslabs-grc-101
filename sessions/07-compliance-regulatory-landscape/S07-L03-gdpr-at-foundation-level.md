# S07-L03 — GDPR at foundation level

## Overview

The EU General Data Protection Regulation (GDPR) is the data protection law most other laws are compared with, including the UAE's. It can also apply directly to organisations based in the Gulf. This lesson gives you the GDPR's scope, vocabulary and main obligations at foundation level, so that you can recognise when it applies, record what it requires, and talk sensibly to the data protection officer and legal counsel.

## Learning objectives

- **GRC101-S07-O2** Summarise GDPR and UAE PDPL obligations at foundation level

## 1. What the GDPR is and when it applies

The GDPR is Regulation (EU) 2016/679 of the European Parliament and of the Council, of 27 April 2016. It has applied since 25 May 2018 and, as an EU regulation, it is "binding in its entirety and directly applicable in all Member States". This course teaches the text as published in the Official Journal. Like any law it can be amended, so check EUR-Lex for amendments before relying on details.

Why should a GCC organisation care? Because of **extraterritorial scope**: the reach of a law to organisations and activities outside the territory of the state that made it. Article 3 sets out when the GDPR applies:

- **Establishment (Article 3(1)).** It applies to processing "in the context of the activities of an establishment of a controller or a processor in the Union, regardless of whether the processing takes place in the Union or not." A UAE bank with a branch in Paris processes the branch's customer data under the GDPR, even if the servers are in Dubai.
- **Targeting (Article 3(2)).** It also applies to a controller or processor with no EU establishment if the processing relates to offering goods or services to people in the EU, or to monitoring their behaviour in the EU.

Whether a particular activity meets Article 3 is a legal question. Your job in GRC is to spot the facts that raise it, such as an EU branch, a website or app marketed to people in Europe, or tracking of EU visitors, and to make sure counsel answers it.

## 2. The vocabulary

The GDPR defines its terms in Article 4. The course glossary uses the same meaning in plain words.

- **Personal data**: any information relating to an identified or identifiable individual (a natural person, not a company), such as a name, ID number, location data or online identifier. The GDPR's wording is "any information relating to an identified or identifiable natural person ('data subject')".
- **Data subject**: the identified or identifiable individual whom personal data is about.
- **Processing**: any operation performed on personal data, such as collecting, recording, storing, using, disclosing or erasing it, whether or not by automated means.
- **Controller**: the person or organisation that, alone or jointly with others, decides the purposes and means of processing personal data.
- **Processor**: a person or organisation that processes personal data on behalf of a controller.
- **Special categories of personal data**: GDPR's term for data needing extra protection, including health, genetic and biometric data and data revealing racial or ethnic origin, religious beliefs or political opinions. Article 9 prohibits processing them unless one of its listed conditions applies; one condition covers medical diagnosis and the provision of health care.
- **Personal data breach**: a breach of security leading to the accidental or unlawful destruction, loss, alteration, unauthorised disclosure of, or access to, personal data.

A hospital deciding why and how to keep patient records is a controller. The cloud company hosting its electronic medical record (EMR) under contract is a processor. A breach is not only a hack: an email with patient results sent to the wrong address is a personal data breach.

## 3. Principles and lawful bases

Article 5(1) lists six principles that all processing must follow. Article 5(2) adds a seventh.

| Principle (GDPR name) | What it means in practice |
|---|---|
| Lawfulness, fairness and transparency | Have a lawful basis; do not mislead people; tell them what you do |
| Purpose limitation | Collect for specified purposes; do not reuse in incompatible ways |
| Data minimisation | Collect only what is necessary for the purpose |
| Accuracy | Keep data correct and up to date; fix or erase errors |
| Storage limitation | Keep identifiable data no longer than needed |
| Integrity and confidentiality | Protect data with appropriate security |
| Accountability (Article 5(2)) | "The controller shall be responsible for, and be able to demonstrate compliance with, paragraph 1" |

**Accountability (data protection)** is the data protection principle that the controller is responsible for complying with the law and must be able to demonstrate that it does. It is narrower than the general accountability from Session 01 (being answerable for an outcome), and it is the principle that matters most to a GRC team: it is not enough to comply, the controller must be able to show it. That is why the GDPR comes with so many records, assessments and documented decisions.

A **lawful basis** is one of the legal grounds listed in Article 6(1) that makes processing of personal data lawful. There are six: consent; performance of a contract with the data subject; compliance with a legal obligation; protection of someone's vital interests; a task in the public interest or official authority; and legitimate interests. A common mistake is to assume consent is always needed. A bank processes account data mainly because it is necessary for the customer's contract and its own legal obligations, not because the customer ticked a box.

## 4. Rights of data subjects

Chapter III gives data subjects rights that the controller must be able to handle, usually through a request process with deadlines.

| Article | Right |
|---|---|
| 13–14 | To be informed about the processing (privacy notices) |
| 15 | Of access to their data |
| 16 | To rectification of inaccurate data |
| 17 | To erasure ("right to be forgotten"), in defined cases |
| 18 | To restriction of processing |
| 20 | To data portability |
| 21 | To object |
| 22 | Not to be subject to certain automated decisions, including profiling |

For a GRC analyst, each right becomes an obligation in the register, owned by the business area that holds the data, with a procedure and evidence that requests are handled correctly.

## 5. What the controller must do: the main obligations

These are the obligations GRC teams most often map to controls. Article numbers are given so that you can find the text; read the article itself before relying on any detail.

| Obligation | Article | Foundation-level summary |
|---|---|---|
| Data protection by design and by default | 25 | Build protection into systems and processes from the start |
| Processor contracts | 28 | Use only processors with sufficient guarantees; govern processing by a contract |
| Records of processing activities | 30 | Keep a written record of processing: purposes, categories of data and data subjects, recipients, transfers, retention, security measures |
| Security of processing | 32 | Appropriate technical and organisational measures, such as encryption, resilience, restore capability and regular testing |
| Breach notification to the supervisory authority | 33 | Without undue delay and, where feasible, within 72 hours of becoming aware, unless the breach is unlikely to result in a risk to people |
| Breach communication to data subjects | 34 | Without undue delay when the breach is likely to result in a high risk to people |
| Data protection impact assessment (DPIA) | 35 | Before processing likely to result in a high risk to people's rights and freedoms |
| Data protection officer (DPO) | 37 | Required for public authorities and for some large-scale monitoring or special-category processing |
| International transfers | 44–49 | Transfers outside the EU only under the conditions of Chapter V |

Four of these need a definition.

A **record of processing activities (RoPA)** is the written inventory of an organisation's personal data processing, with the purposes, data categories, recipients, transfers, retention periods and security measures for each activity. It is the GDPR's equivalent of an asset inventory for personal data.

A **data protection impact assessment (DPIA)** is a documented assessment, made before starting high-risk processing of personal data, of the processing, its necessity, the risks to people and the measures to address them. It is a risk assessment (Session 04) with people's rights as the objective at stake.

A **data protection officer (DPO)** is the person designated to advise on and monitor an organisation's compliance with data protection law and to act as the contact point for the regulator and data subjects. The DPO is a second-line role.

A **supervisory authority** is the independent public authority that enforces data protection law in a jurisdiction; under the GDPR, each EU member state has one.

**The 72-hour clock.** Article 33(1) says the controller notifies "without undue delay and, where feasible, not later than 72 hours after having become aware of it". The clock starts at awareness, not at the end of the investigation, and includes weekends. If the full facts are not ready, Article 33(4) allows information to be provided in phases. A processor that discovers a breach must tell the controller without undue delay (Article 33(2)). The controller must also document every breach, notified or not (Article 33(5)).

## 6. Enforcement

Data subjects can complain to a supervisory authority (Article 77). Supervisory authorities can investigate, order changes and impose administrative fines. Article 83 sets two maximum levels: up to EUR 10 million or 2% of total worldwide annual turnover, whichever is higher, for infringements such as the controller's and processor's obligations in Articles 25 to 39; and up to EUR 20 million or 4%, whichever is higher, for infringements such as the principles, lawful bases, conditions for consent, special categories, data subject rights and international transfers. These are maximums, not typical amounts; Article 83(2) lists the factors an authority must consider.

## GCC case

Gulf Meridian Bank, a fictional UAE bank, opened a branch in Paris last year to serve Gulf clients living in Europe. The branch's customer records are held in the bank's core banking system in the UAE, which is run for the bank by an outsourced service provider.

On a Friday at 18:00 Paris time, a relationship manager in Paris discovers that a monthly statement batch for 400 branch customers was emailed to the wrong corporate client earlier that day. The branch manager says: "Let's wait until Monday when the UAE team can investigate. We have a week to report anything."

1. Does the GDPR apply to this processing, even though the data is stored in the UAE? Which article is relevant?
2. Is this a personal data breach? What is the latest time for notifying the supervisory authority, and what is wrong with the branch manager's view?
3. In this arrangement, who is the controller and who is the processor? What GDPR article governs the bank's contract with the service provider?

## Knowledge check

1. A UAE-based online retailer has no office in Europe but sells to customers in Germany and France through a website in German and French. Why should its GRC team raise the GDPR with legal counsel?

Answer: Article 3(2) can apply the GDPR to a controller with no EU establishment when it offers goods or services to people in the EU. Selling to customers in Germany and France through local-language websites is a fact that raises the question.

2. What is the difference between a controller and a processor?

Answer: The controller decides the purposes and means of processing. The processor processes personal data on the controller's behalf, under a contract.

3. Under GDPR Article 33, when does the 72-hour notification period start?

Answer: When the controller becomes aware of the personal data breach, not when the investigation ends. Weekends count.

## Key terms

- **Accountability (data protection)** — The data protection principle that the controller is responsible for complying with the law and must be able to demonstrate that it does.
- **Controller** — The person or organisation that, alone or jointly with others, decides the purposes and means of processing personal data.
- **Data protection impact assessment (DPIA)** — A documented assessment, made before starting high-risk processing of personal data, of the processing, its necessity, the risks to people and the measures to address them.
- **Data protection officer (DPO)** — The person designated to advise on and monitor an organisation's compliance with data protection law and to act as the contact point for the regulator and data subjects.
- **Data subject** — The identified or identifiable individual whom personal data is about.
- **Extraterritorial scope** — The reach of a law to organisations and activities outside the territory of the state that made it.
- **Lawful basis** — One of the legal grounds listed in GDPR Article 6(1) that makes processing of personal data lawful, such as contract, legal obligation or consent.
- **Personal data** — Any information relating to an identified or identifiable individual (a natural person, not a company), such as a name, ID number, location data or online identifier.
- **Personal data breach** — A breach of security leading to the accidental or unlawful destruction, loss, alteration, unauthorised disclosure of, or access to, personal data.
- **Processing** — Any operation performed on personal data, such as collecting, recording, storing, using, disclosing or erasing it, whether or not by automated means.
- **Processor** — A person or organisation that processes personal data on behalf of a controller.
- **Record of processing activities (RoPA)** — The written inventory of an organisation's personal data processing, with the purposes, data categories, recipients, transfers, retention periods and security measures for each activity.
- **Special categories of personal data** — GDPR's term for data needing extra protection, including health, genetic and biometric data and data revealing racial or ethnic origin, religious beliefs or political opinions.
- **Supervisory authority** — The independent public authority that enforces data protection law in a jurisdiction; under the GDPR, each EU member state has one.

## Summary

- The GDPR (Regulation (EU) 2016/679) has applied since 25 May 2018 and can reach GCC organisations through an EU establishment or by targeting or monitoring people in the EU (Article 3).
- Controllers decide why and how personal data is processed; processors act on their behalf under a contract.
- Processing must follow the Article 5 principles, have an Article 6 lawful basis and meet Article 9 conditions for special categories; the controller must be able to demonstrate compliance.
- The core controls are records of processing, processor contracts, security, breach notification within 72 hours where feasible, DPIAs, a DPO where required, and controlled transfers.
- **Practical takeaway:** if your organisation has any EU establishment or EU-facing service, make sure the GDPR question has been asked and answered by counsel, and that a 72-hour breach clock is built into the incident procedure.

## References

- Regulation (EU) 2016/679 (General Data Protection Regulation), Official Journal of the European Union L 119, 4 May 2016, EUR-Lex: https://eur-lex.europa.eu/eli/reg/2016/679/oj
- EUR-Lex, Access to European Union law (for amendments and consolidated versions): https://eur-lex.europa.eu/
