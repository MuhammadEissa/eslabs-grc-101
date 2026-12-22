# S03-L04 — Anatomy of an Acceptable Use Policy

## Overview

The Acceptable Use Policy is the policy most people in an organisation actually read, because it is about their own laptop, email, phone and internet use. It is also the policy most often quoted in disciplinary cases. This lesson takes it apart section by section, shows how to write rules people can follow and auditors can test, and prepares you for the lab, in which you write one.

## Learning objectives

- **GRC101-S03-O4** Write an Acceptable Use Policy using the course template
- **GRC101-S03-O1** Distinguish policy, standard, procedure and guideline

## 1. What an AUP is for

An **acceptable use policy (AUP)** is a topic-specific policy that tells everyone who uses the organisation's information, systems and devices what they may do, what they must not do, and what happens if they break the rules. ISO/IEC 27001:2022 Annex A includes control 5.10, "Acceptable use of information and other associated assets", and an AUP is the usual way organisations address it. "Other associated assets" is a reminder that the AUP covers more than data: laptops, phones, accounts, printers and cloud services are all in scope.

An AUP does three jobs:

1. **Sets expectations** for normal behaviour, so people know what is allowed before they act.
2. **Reduces risk** by ruling out the behaviours behind common incidents: password sharing, sending data to personal accounts, installing unapproved software, clicking through warnings.
3. **Creates a fair basis for action.** If someone misuses systems, the organisation can show that the rule existed, was communicated and was acknowledged (Lesson S03-L02).

Its audience is broad: employees, contractors, temporary staff, students and interns, and suppliers' staff who use the organisation's systems. That breadth shapes how it is written: plain language, short sentences, examples.

## 2. The anatomy, section by section

The course template, which you use in the lab, has these sections:

| # | Section | What it contains | Common weakness |
|---|---|---|---|
| 0 | Document control | ID, version, owner, approver, dates, related documents | Missing or out of date |
| 1 | Purpose | Two or three sentences: why the policy exists | A page of generic text |
| 2 | Scope | Who (all user types) and what (information, systems, devices, locations, including personal devices used for work) | Contractors or personal devices left out |
| 3 | Roles and responsibilities | Users, line managers, policy owner, IT, HR | Only "all staff" named |
| 4 | General principles | Four to six statements: business use, protecting information, personal accountability for one's account | Principles that are really rules |
| 5 | Acceptable use rules | Grouped by topic (see below), each a clear "must" or "must not" | Vague words; technical settings |
| 6 | Personal use | What limited personal use is allowed, and its conditions | Silent, so everyone guesses |
| 7 | Monitoring and privacy | What the organisation monitors, why, and how people are informed | Missing, or overstated |
| 8 | Reporting | How and when to report incidents, lost devices and suspected breaches | No contact or time limit |
| 9 | Exceptions | How to request one, with a link to the exception process | No route, so people bypass the rule |
| 10 | Compliance and consequences | How compliance is checked; that breaches may lead to disciplinary action in line with HR procedures | Threats without a process |
| 11 | Related documents and definitions | Standards and procedures that give the detail; terms used | Detail copied in instead of linked |
| 12 | Acknowledgement | The statement the user confirms | Absent |

Typical topics for section 5 are accounts and passwords; email and messaging; internet use; devices, including **bring your own device (BYOD)**, the practice of letting people use their personally owned devices, such as phones and laptops, for work; removable media; handling information by classification; cloud and file-sharing services; generative AI tools; social media; remote working; and software installation. Choose the topics that match the organisation's real risks; an AUP that covers everything at length is one nobody reads.

## 3. Writing rules people can follow and auditors can test

Each rule in section 5 should pass four tests.

- **Clear verb.** Use "must", "must not" and "may". Avoid "should" in a mandatory rule; it reads as a guideline (Lesson S03-L01).
- **One rule, one sentence.** Readers and auditors need to know what exactly was broken.
- **Observable.** It must be possible to tell whether the rule was followed. "Use systems responsibly" is not testable; "Do not share your password or MFA code with anyone, including IT staff" is.
- **At the right level.** The AUP states the rule; a standard holds the numbers. "Use only encrypted removable media issued by IT" belongs in the AUP; the encryption algorithm belongs in the Cryptography Standard, referenced in section 11.

Examples from Gulf Meridian Bank's AUP:

| Weak | Strong |
|---|---|
| "Staff should take care with customer information." | "You must not send customer information to personal email accounts or personal cloud storage." |
| "Passwords must be at least 14 characters, include a symbol and be changed every 90 days." | "You must keep your password and MFA codes secret and follow the Authentication Standard (GMB-STD-011)." |
| "Inappropriate websites are forbidden." | "You must not use bank systems to access, store or send content that is illegal in the UAE or that breaches the bank's Code of Conduct." |
| "Do not use AI." | "You may use only the AI tools on the approved list. You must not enter customer, confidential or restricted information into any AI tool that is not on that list." |

Notice the second row: the weak version is not vague, it is at the wrong level. Detailed settings in the AUP make it longer and force re-approval every time the standard changes.

## 4. Monitoring, privacy and the law

Most organisations monitor the use of their systems: email filtering, web proxy logs, data loss prevention, endpoint security tools. The AUP should say plainly that monitoring takes place, what kind, for what purposes (security, legal compliance, investigating misuse) and who can access the results. It should not claim unlimited rights to read everything, and it should not promise privacy that the organisation cannot give.

Rules on monitoring employees, personal data and disciplinary action come from law: data protection law, employment law and sector regulation. In the UAE these may include federal and emirate-level laws and the rules of sector regulators such as the Central Bank or a health authority. The policy owner should therefore have the monitoring and consequences sections reviewed by the legal and HR functions before approval.

This course explains legal and regulatory obligations at foundation level. It is not legal advice.

## 5. Making the AUP work in practice

- **Short.** Aim for a document most people can read in ten minutes; move detail to standards.
- **Acknowledged.** Collect acknowledgement at joining, after major changes and yearly (Lesson S03-L02).
- **Supported by tools.** If the AUP says "use only approved file-sharing services", there must be an approved service that works. Rules without a working alternative produce shadow IT and exception requests.
- **Explained with examples.** A one-page "Dos and Don'ts" guideline alongside the AUP helps people apply it, without becoming part of the mandatory text.
- **Linked to the risk register and incidents.** Each topic in section 5 should address a real risk. When incidents show a new behaviour (for example, sharing patient photos on personal messaging apps), the AUP gets a triggered review.

## GCC case

EDSA, the fictional UAE government entity, finds that several staff have pasted residents' application details into a free public generative AI chatbot to draft replies. EDSA's AUP, last updated in 2022, does not mention AI tools. The CISO proposes adding the line: "Staff should be careful when using AI and should avoid sharing sensitive data where possible."

1. Identify three weaknesses in the proposed line, using the four tests in section 3.
2. Rewrite it as one or two mandatory rules that are clear, observable and at the right level.
3. Which other lifecycle steps from Lesson S03-L02 does EDSA need to complete before the new rule takes effect?

## Knowledge check

1. Why should an AUP refer to the Authentication Standard rather than list password settings?

Answer: Password settings are specific, measurable requirements that change with technology, so they belong in a standard. Putting them in the AUP makes it longer and forces the whole policy back through approval whenever a setting changes.

2. A contractor shares their account with a colleague and says the AUP only applies to employees. What should the AUP's scope section have said?

Answer: The scope should cover every user of the organisation's information and systems, including contractors, temporary staff, students and suppliers' staff, and those users should acknowledge it before receiving access.

3. Why does an AUP need an exceptions section?

Answer: Without a route for legitimate exceptions, people who cannot meet a rule simply bypass it, and the risk stays invisible. The exceptions section points them to the formal process, where the risk is assessed, accepted and time-limited.

## Key terms

- **Acceptable use policy (AUP)** — A topic-specific policy that tells everyone who uses the organisation's information, systems and devices what they may do, what they must not do, and what happens if they break the rules.
- **Bring your own device (BYOD)** — The practice of letting people use their personally owned devices, such as phones and laptops, for work.
- **Policy acknowledgement** — A recorded confirmation by a person that they have received, read and agreed to follow a policy, often captured electronically and repeated after major changes.
- **Standard (internal)** — A mandatory, specific requirement that supports a policy, for example a minimum password length.
- **Topic-specific policy** — A policy that applies the information security policy to one subject or audience, such as access control, acceptable use or backup.

## Summary

- An AUP tells every user what they may and must not do with information, systems and devices; it addresses ISO/IEC 27001:2022 Annex A 5.10.
- The template's sections run from document control and scope to monitoring, exceptions, consequences and acknowledgement.
- Write rules with "must", "must not" or "may", one per sentence, observable, and at the right level, with detail in standards.
- Monitoring and consequences sections need legal and HR review; they are governed by law.
- **Practical takeaway:** before adding a rule to an AUP, ask: can a user follow it with the tools they have, and could an auditor tell whether they did?

## References

- ISO/IEC 27001:2022 *Information security, cybersecurity and privacy protection — Information security management systems — Requirements*, ISO/IEC: https://www.iso.org/standard/27001
- ISO/IEC 27002:2022 *Information security, cybersecurity and privacy protection — Information security controls*, ISO/IEC: https://www.iso.org/standard/75652.html
- *The NIST Cybersecurity Framework (CSF) 2.0*, NIST CSWP 29, 26 February 2024, National Institute of Standards and Technology: https://doi.org/10.6028/NIST.CSWP.29
