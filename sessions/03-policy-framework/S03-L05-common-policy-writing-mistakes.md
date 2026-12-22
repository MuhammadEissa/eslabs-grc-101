# S03-L05 — Common policy-writing mistakes

## Overview

Most weak policies fail in the same predictable ways. Reviewers, auditors and regulators see these mistakes again and again, and each one either makes the policy impossible to follow or impossible to enforce. This lesson gives you a list of ten common mistakes, shows how to fix each one, and turns them into a review checklist you will use on your own AUP in the lab.

## Learning objectives

- **GRC101-S03-O5** Identify common policy-writing mistakes
- **GRC101-S03-O4** Write an Acceptable Use Policy using the course template

## 1. Mistakes of level and structure

**Mistake 1: mixing levels.** Settings, product names and step-by-step instructions inside a policy, or direction-setting statements buried in a procedure. The result is a long document that changes constantly or, more often, is never updated. *Fix:* apply the four questions from Lesson S03-L01 to every sentence and move each one to its proper level.

**Mistake 2: no scope, or the wrong scope.** The policy does not say who and what it covers, or it covers "employees" and forgets contractors, students, suppliers' staff or personal devices used for work. *Fix:* state the people, the information and systems, and the locations in scope, and name exclusions explicitly.

**Mistake 3: missing governance details.** No owner, no approver, no effective date, no review date, no version. Nobody can tell whether the document is current or who to ask. *Fix:* a complete document control block (Lesson S03-L02).

## 2. Mistakes of language

**Mistake 4: vague or weak wording.** "Appropriate", "reasonable", "where possible", "as needed", "should" in a mandatory rule. Each lets the reader decide what the rule means, and none can be audited. *Fix:* "must", "must not" or "may", with an observable action.

**Mistake 5: rules nobody can follow.** "Never use USB storage" when the radiology department must send scans to other hospitals on removable media and has no alternative; "All files must be encrypted" with no tool provided. Impossible rules teach people that policies are ignored. *Fix:* check every rule with the people who will follow it during review, and make sure a supported way of complying exists.

**Mistake 6: unreadable text.** Twenty pages of legal style, passive voice and undefined acronyms. People do not read it, so they cannot follow it. *Fix:* short sentences, "you" for the reader, defined terms, examples; detail goes into standards and guidelines.

## 3. Mistakes of content

**Mistake 7: copy-paste templates.** A policy downloaded from the internet or copied from another organisation, still naming technologies the organisation does not use, roles it does not have, laws of another country, or even the other organisation's name. Auditors notice quickly, and it shows the policy was never thought through. *Fix:* templates are a starting point; every section must reflect the organisation's real risks, systems, roles and obligations.

**Mistake 8: conflicts.** The AUP allows limited personal use; the HR Code of Conduct forbids it. The policy promises staff privacy; the monitoring standard says email is inspected. Conflicting rules are unenforceable and can be legally risky. *Fix:* during review, check related documents and the obligations register, and have legal and HR review the sections that touch employment and privacy.

**Mistake 9: no exception route and no consequences.** Without an exceptions section, legitimate deviations happen silently (Lesson S03-L03). Without a consequences section, or with threats that do not match the HR disciplinary process ("immediate dismissal for any breach"), enforcement is either impossible or unfair. *Fix:* link to the exception process; state that breaches are handled under the disciplinary procedure, proportionately.

**Mistake 10: write and forget.** The policy is approved, published and never communicated, acknowledged or reviewed. It still refers to the fax machine and the old data centre. *Fix:* run the full lifecycle: communicate, collect acknowledgements, review at the planned interval and when triggered.

## 4. Before and after

A clause from a draft AUP at Gulf Meridian Bank, with its mistakes marked:

> "Employees should use the bank's IT resources appropriately. Passwords should be complex (minimum 8 characters, changed every 30 days) and must be kept confidential where possible. Inappropriate use may result in immediate termination."

| Problem | Mistake |
|---|---|
| "Employees" leaves out contractors and other users | 2 Scope |
| "should", "appropriately", "where possible" | 4 Vague wording |
| Password settings in the policy | 1 Mixing levels |
| "Immediate termination" not aligned with the disciplinary procedure | 9 Consequences |

Rewritten:

> "You must use the bank's systems for business purposes, with limited personal use as described in section 6. You must keep your password and MFA codes secret and must not share them with anyone, including IT staff. Passwords must meet the Authentication Standard (GMB-STD-011). Breaches of this policy are handled under the bank's Disciplinary Procedure."

(In the policy, "you" is defined in the scope section as every user of the bank's systems.)

## 5. The review checklist

Use this checklist on any policy you write or review, including your AUP in the lab.

| # | Check | Mistake it catches |
|---|---|---|
| 1 | Every sentence is at the right level; settings and steps are in standards and procedures | 1 |
| 2 | Scope names all user types, information, systems, devices and locations | 2 |
| 3 | Document control is complete: ID, version, owner, approver, dates, related documents | 3 |
| 4 | Every mandatory rule uses "must", "must not" or "may"; no "appropriate", "where possible" or "should" in rules | 4 |
| 5 | Each rule can be followed with the tools people have, and someone who does the work has checked it | 5 |
| 6 | Most readers can finish it in about ten minutes; terms and acronyms are defined | 6 |
| 7 | Nothing is copied that does not apply: technologies, roles, laws, names | 7 |
| 8 | No conflict with related policies, contracts or law; legal and HR have reviewed the relevant sections | 8 |
| 9 | There is an exception route and a proportionate consequences section | 9 |
| 10 | Communication, acknowledgement and the next review date are planned | 10 |

## GCC case

EDSA's HR department sends the information security team its draft "Remote Working Policy" for review. Extracts:

- "This policy applies to EDSA employees."
- "Staff should use a secure connection where possible."
- "Laptops must use BitLocker with a 256-bit key and TPM 2.0, configured per Annex B." (BitLocker is the disk encryption feature of one operating system; TPM is a security chip in the computer. EDSA uses a mix of operating systems.)
- "Data protection obligations under the EU General Data Protection Regulation (GDPR) apply to all remote work."
- "Any breach will result in dismissal."

1. Match each extract to a mistake from this lesson.
2. Rewrite two of the extracts.
3. Which mistake do you think is most serious for EDSA, and why?

## Knowledge check

1. A policy says "Users must not install software." The IT team installs software every day. What mistake is this, and how would you fix it?

Answer: Mistake 2 (scope) and possibly mistake 5 (a rule people cannot follow). The rule should say who it applies to and how legitimate installation happens, for example "You must not install software on bank devices. Software is installed only by IT, through the software request process."

2. Why is a template from another organisation risky even when it is well written?

Answer: It reflects that organisation's systems, roles, risks and laws, not yours. Copied content creates rules that do not apply, gaps where your real risks are not covered, and conflicts with your other documents, and it shows reviewers the policy was not thought through.

3. Name two mistakes that make a policy impossible to audit.

Answer: Vague wording ("appropriate", "where possible"), because there is no observable requirement; and missing governance details, because nobody can tell which version applied, who approved it or when. Rules at the wrong level can also make testing confusing.

## Key terms

- **Exception register** — The record of every policy exception requested, with its reference, requirement, risk rating, compensating controls, approver, expiry date and status.
- **Policy framework** — The organisation's complete, linked set of governed documents (policies, standards, procedures and guidelines), with rules for who writes, approves and maintains each level.
- **Policy owner** — The person accountable for a policy's content, for keeping it current and for answering questions and exception requests about it.

## Summary

- Structural mistakes: mixing levels, wrong scope, missing governance details.
- Language mistakes: vague wording, rules nobody can follow, unreadable text.
- Content mistakes: copy-paste templates, conflicts, no exception route or consequences, write and forget.
- Each mistake has a simple fix, and the ten-point checklist catches them before approval.
- **Practical takeaway:** run the ten-point checklist on every policy before it goes for approval, and ask someone who does the work to read the rules.

## References

- ISO/IEC 27001:2022 *Information security, cybersecurity and privacy protection — Information security management systems — Requirements*, ISO/IEC: https://www.iso.org/standard/27001
- ISO/IEC 27002:2022 *Information security, cybersecurity and privacy protection — Information security controls*, ISO/IEC: https://www.iso.org/standard/75652.html
- *The NIST Cybersecurity Framework (CSF) 2.0*, NIST CSWP 29, 26 February 2024, National Institute of Standards and Technology: https://doi.org/10.6028/NIST.CSWP.29
