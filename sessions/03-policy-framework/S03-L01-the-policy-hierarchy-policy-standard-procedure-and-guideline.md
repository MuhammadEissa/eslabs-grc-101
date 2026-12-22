# S03-L01 — The policy hierarchy: policy, standard, procedure and guideline

## Overview

Policies are how the board's direction reaches the person at the keyboard. They only work when each document does one job: a policy that is full of configuration settings goes out of date in months, and a procedure that tries to set direction confuses everyone who reads it. This lesson explains the four levels of the policy hierarchy, how to tell which level a sentence belongs to, and how the hierarchy connects to ISO/IEC 27001 and NIST CSF 2.0.

## Learning objectives

- **GRC101-S03-O1** Distinguish policy, standard, procedure and guideline

## 1. Why organisations use a hierarchy

In Session 01 you met the **policy** as one of the five core GRC artefacts: a short, formal statement of management's intent and rules on a topic, approved at a senior level, that everyone in scope must follow. One document cannot do everything, because different content changes at different speeds and needs different people to approve it.

- **Direction changes slowly.** "Access to patient records is granted only on a need-to-know basis" can stay true for years.
- **Technical requirements change faster.** The minimum password length or the approved encryption algorithm changes when technology and threats change.
- **Steps change fastest.** The screens in the access-request tool change every time the tool is upgraded.

If all three sit in one document, every screen change forces a board-level re-approval, or, more often, nobody updates the document and it drifts away from reality. A hierarchy solves this by putting each kind of content at the level where it belongs, with an approver who matches how important and how stable it is.

The whole set is the organisation's **policy framework**: the organisation's complete, linked set of governed documents (policies, standards, procedures and guidelines), with rules for who writes, approves and maintains each level. "Governed" means each document has an owner, an approver and a review date, which Lesson S03-L02 covers.

## 2. The four levels

```text
POLICY       WHY and WHAT    "We protect customer data. Access is need-to-know."
   |                          Mandatory. Approved by the board or executive committee.
   v
STANDARD     WHAT exactly    "Passwords: at least 14 characters; multi-factor authentication (MFA) for remote access."
   |                          Mandatory. Approved by the CISO or a policy committee.
   v
PROCEDURE    HOW, step by    "1. Open the access-request form. 2. Select the system..."
   |         step             Mandatory for the people who perform the task. Approved by the process owner.
   v
GUIDELINE    HOW, advice     "Tip: a passphrase of four random words is easy to remember."
                              Recommended, not mandatory. Published by the owning team.
```

**Policy.** States intent, principles and high-level rules, and who is responsible. It is short, readable by every employee and approved at a senior level. It rarely names products or numbers.

A **standard (internal)** is a mandatory, specific requirement that supports a policy, for example a minimum password length. Standards turn policy statements into measurable requirements: settings, thresholds, approved technologies, minimum frequencies. Do not confuse an internal standard with an external standard such as ISO/IEC 27001; the context usually makes the meaning clear, and in this course "standard" on its own means the internal kind.

A **procedure** is step-by-step instructions for carrying out a task in line with the relevant policy and standards. Procedures are written for the people who do the task, such as the service desk or the SOC, and are mandatory for them.

A **guideline** is a recommended, non-mandatory practice that helps people meet a policy or standard; people may use their judgement on whether and how to follow it. Guidelines are useful when there is more than one good way to meet a requirement.

| | Policy | Standard | Procedure | Guideline |
|---|---|---|---|---|
| Answers | Why, and what in principle | What exactly, and how much | How, step by step | How, as advice |
| Mandatory? | Yes, for everyone in scope | Yes, for the systems or people in scope | Yes, for the people doing the task | No |
| Typical approver | Board or executive committee | CISO or a policy committee | Process or service owner | Owning team |
| Typical change rate | Every few years | Yearly or when technology changes | Whenever the process or tool changes | Any time |
| Typical length | 2–6 pages | 2–10 pages | As long as the task needs | Short |
| Audit use | Criteria | Criteria | Criteria and evidence of operation | Not criteria |

The last row matters for Session 09: auditors test against mandatory requirements (the **criteria** of an **audit finding**), so a guideline cannot normally be the basis of a finding. If something really must happen, it belongs in a standard or procedure, not a guideline.

## 3. Information security policy and topic-specific policies

ISO/IEC 27001:2022, the international standard for an information security management system (ISMS), sets requirements in its clauses and lists reference controls in its Annex A. Two parts shape the policy framework:

- **Clause 5.2, "Policy".** Top management must establish an information security policy. This is the top of the pyramid.
- **Annex A control 5.1, "Policies for information security".** As the plural title suggests, this control concerns the whole set of policies, not just one. In course practice that means the information security policy *and* a set of topic-specific policies, each managed through its lifecycle (Lesson S03-L02).

An **information security policy** is the top-level policy, approved by top management, that states the organisation's direction and commitments for information security and sets the frame for all topic-specific policies. A **topic-specific policy** is a policy that applies the information security policy to one subject or audience, such as access control, acceptable use or backup. ISO/IEC 27002:2022, the companion guidance standard, uses the term "topic-specific policy" for these documents.

A typical set for a mid-sized organisation might be:

| Level 1 | Level 1a: topic-specific policies (examples) |
|---|---|
| Information security policy | Acceptable use · Access control · Information classification and handling · Supplier security · Incident management · Backup · Cryptography · Remote working |

Two practical points. First, a small organisation may combine several topics into one document; what matters is that each topic is covered, owned and approved, not how many files exist. Second, Annex A also has a control specifically for acceptable use: **A.5.10, "Acceptable use of information and other associated assets"**. Lesson S03-L04 builds on it, and the lab asks you to write one.

NIST's Cybersecurity Framework (CSF) 2.0 makes the same point from a different angle. Policy sits in its Govern function, as the category **GV.PO (Policy)**: "Organizational cybersecurity policy is established, communicated, and enforced" (NIST CSWP 29, 2024). Note the three verbs: writing a policy is only the first of them.

## 4. Which level does this sentence belong to?

When you review a draft, test each sentence with four questions.

1. **Does it state intent, a principle or a responsibility, without numbers or product names?** It is policy.
2. **Is it mandatory, specific and measurable (a value, a setting, a frequency, an approved technology)?** It is a standard.
3. **Is it a sequence of actions for a named role?** It is a procedure.
4. **Does it use "should", "consider" or "we recommend", with room for judgement?** It is a guideline.

Worked example at Gulf Meridian Bank (the fictional UAE bank from Session 01), tracing remote access through all four levels:

| Level | Text | Why it is at this level |
|---|---|---|
| Policy (access control) | "Remote access to bank systems is permitted only for approved users, through bank-managed methods, with strong authentication." | Intent and principle; no numbers |
| Standard (remote access) | "Remote access uses the bank virtual private network (VPN) with MFA. Sessions time out after 15 minutes of inactivity. Personal devices may connect only to the virtual desktop service." | Specific, measurable, mandatory |
| Procedure (VPN onboarding) | "1. The line manager raises a remote-access request. 2. The service desk checks the user's role against the approved list. 3. The service desk enrols the user's MFA token…" | Steps for named roles |
| Guideline (working from home) | "Consider working where your screen cannot be seen by others, and lock your screen when you step away." | Advice; judgement allowed |

A sentence at the wrong level is one of the most common policy-writing mistakes (Lesson S03-L05). "Passwords must be at least 14 characters" in the board-approved policy means a board paper every time the security team wants to change the length.

## 5. How the hierarchy connects to the rest of GRC

- **Obligations feed policy.** A **compliance obligation** (for example, a regulator's requirement to protect customer data) is usually met by writing it into a policy or standard and then implementing **controls**.
- **Controls implement standards.** In the control library, each control should point to the policy statement or standard requirement it implements. "Which rule does this control serve?" should always have an answer.
- **Audit tests against the mandatory levels.** Policies, standards and procedures are the criteria auditors use. Guidelines are not.
- **Exceptions are granted against a specific requirement**, usually in a standard (Lesson S03-L03). A clear hierarchy makes it obvious which requirement is being set aside.

The practical rule: put each sentence at the lowest level that can safely approve it, and make sure every mandatory requirement traces back to a policy statement.

## GCC case

The Emirates Digital Services Authority (EDSA) is a fictional UAE government entity that runs online services for residents. Its new information security manager finds a 48-page document called "EDSA Information Security Policy", last approved by the Director-General in 2021. It contains: a statement that EDSA protects resident data in line with UAE law; a table of 40 firewall rules; the steps for resetting a user's password; the sentence "staff should avoid using public Wi-Fi where possible"; and a requirement that "all laptops use full-disk encryption with AES-256". Since 2021 the firewall has been replaced, but nobody has updated the document because "it needs the Director-General's signature".

1. Sort the five items into policy, standard, procedure and guideline.
2. Explain why the document has drifted out of date, using the idea of approval level and change rate.
3. Propose a new structure for EDSA's framework: which documents, at which level, approved by whom.

## Knowledge check

1. "Administrators should consider enabling logging on test servers." Which level is this, and could an auditor raise a finding if it is not followed?

Answer: It is a guideline ("should consider" leaves room for judgement). An auditor could not normally base a finding on it, because it is not a mandatory requirement. If logging on test servers really matters, it belongs in a standard.

2. Why is a minimum password length placed in a standard rather than the policy?

Answer: It is specific and measurable and changes as technology and threats change. Keeping it in a standard lets the CISO or policy committee update it without re-approving the board-level policy.

3. What is the difference between the information security policy and a topic-specific policy?

Answer: The information security policy is the single top-level policy that sets direction and commitments. A topic-specific policy applies that direction to one subject or audience, such as acceptable use or access control.

## Key terms

- **Guideline** — A recommended, non-mandatory practice that helps people meet a policy or standard; people may use their judgement on whether and how to follow it.
- **Information security policy** — The top-level policy, approved by top management, that states the organisation's direction and commitments for information security and sets the frame for all topic-specific policies.
- **Policy** — A short, formal statement of management's intent and rules on a topic, approved at a senior level, that everyone in scope must follow.
- **Policy framework** — The organisation's complete, linked set of governed documents (policies, standards, procedures and guidelines), with rules for who writes, approves and maintains each level.
- **Procedure** — Step-by-step instructions for carrying out a task in line with the relevant policy and standards.
- **Standard (internal)** — A mandatory, specific requirement that supports a policy, for example a minimum password length.
- **Topic-specific policy** — A policy that applies the information security policy to one subject or audience, such as access control, acceptable use or backup.

## Summary

- Policy says why and what in principle; a standard says exactly what is required; a procedure says how, step by step; a guideline gives non-mandatory advice.
- Policies, standards and procedures are mandatory and can be audit criteria; guidelines are not.
- ISO/IEC 27001:2022 has a clause on policy (clause 5.2, "Policy") and an Annex A control on policies for information security (A.5.1); acceptable use has its own control (A.5.10). NIST CSF 2.0 puts policy in Govern (GV.PO).
- Separating levels by change rate and approval level keeps the framework current.
- **Practical takeaway:** test every sentence with the four questions and put it at the lowest level that can safely approve it.

## References

- ISO/IEC 27001:2022 *Information security, cybersecurity and privacy protection — Information security management systems — Requirements*, International Organization for Standardization (ISO) and International Electrotechnical Commission (IEC): https://www.iso.org/standard/27001
- ISO/IEC 27002:2022 *Information security, cybersecurity and privacy protection — Information security controls*, ISO/IEC: https://www.iso.org/standard/75652.html
- *The NIST Cybersecurity Framework (CSF) 2.0*, NIST CSWP 29, 26 February 2024, National Institute of Standards and Technology: https://doi.org/10.6028/NIST.CSWP.29
