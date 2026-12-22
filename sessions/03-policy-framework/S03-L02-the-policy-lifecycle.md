# S03-L02 — The policy lifecycle

## Overview

A policy is not finished when it is approved. Unless people know about it, accept it and can find the current version, and unless someone keeps it up to date, it slowly becomes a document that describes an organisation that no longer exists. This lesson walks through the seven stages of the policy lifecycle, the document control that holds them together, and the evidence an auditor expects at each stage.

## Learning objectives

- **GRC101-S03-O2** Describe the policy lifecycle

## 1. Seven stages

The **policy lifecycle** is the stages a policy passes through from creation to withdrawal: draft, review, approve, publish, communicate, review again and retire. The same lifecycle applies to standards and procedures, with lower approval levels.

```text
DRAFT -> REVIEW -> APPROVE -> PUBLISH -> COMMUNICATE -> (in force) -> REVIEW AGAIN
  ^                                                                      |
  |                       minor or major update needed                   |
  +----------------------------------------------------------------------+
                                                                         |
                                        no longer needed or superseded   v
                                                                       RETIRE
```

Every policy needs a **policy owner**: the person accountable for a policy's content, for keeping it current and for answering questions and exception requests about it. The owner is usually a senior manager in the function that knows the topic best, for example the CISO for the information security policy or the head of HR for the disciplinary rules that support it. The owner does not have to write every word; they are answerable for the result.

| Stage | What happens | Who | Evidence an auditor would expect |
|---|---|---|---|
| 1. Draft | Define purpose and scope; collect inputs (obligations, risks, incidents, existing documents); write in plain language | Policy owner, usually with a second-line writer such as the GRC or security team | Draft with version number; list of inputs |
| 2. Review | Stakeholders check that the draft is accurate, workable and lawful: legal, HR, compliance, IT, the business, staff representatives | Reviewers named by the owner | Review log: who commented, what changed, what was rejected and why |
| 3. Approve | The right authority formally approves the final text | Board, executive committee, CISO or process owner, depending on level (Lesson S03-L01) | Signed approval or minutes, with the approved version number |
| 4. Publish | The approved version is placed where everyone in scope can find it, with old versions withdrawn | Policy owner or document controller | Published copy on the intranet or policy portal; archive of superseded versions |
| 5. Communicate | People are told what changed and what it means for them; they confirm they have read it | Owner, with HR and the awareness team | Announcement, training content, acknowledgement records |
| 6. Review again | Scheduled review at a planned interval, or earlier when something significant changes | Policy owner | Review record, even when the outcome is "no change" |
| 7. Retire | The policy is withdrawn when it is superseded, merged or no longer needed; links and references are updated; the old version is archived | Policy owner, approved by the original approval level | Withdrawal record, archived copy, updated policy index |

## 2. Document control: what holds the lifecycle together

**Document control** is the practices that keep a governed document reliable: a unique ID, version number, owner, approver, effective and review dates, change history, and controlled distribution and archiving. ISO/IEC 27001:2022 clause 7.5, "Documented information", contains the requirements for creating, updating and controlling the documents the ISMS needs (its sub-clauses are 7.5.2, "Creating and updating", and 7.5.3, "Control of documented information"). In practice, every policy starts with a document control block like this one:

| Field | Example |
|---|---|
| Document ID | GMB-ISP-004 |
| Title | Acceptable Use Policy |
| Version | 3.0 (major change) |
| Classification | Internal |
| Policy owner | Chief Information Security Officer |
| Approved by | Executive Risk Committee, 14 May 2026 |
| Effective date | 1 June 2026 |
| Next review | May 2027 |
| Related documents | Information Security Policy; Information Classification Standard; Disciplinary Procedure |

Followed by a change history:

| Version | Date | Author | Summary of change |
|---|---|---|---|
| 2.1 | Mar 2025 | GRC team | Updated contact details (minor; approved by owner) |
| 3.0 | May 2026 | GRC team | Added rules on generative AI tools; removed fax rules (major; re-approved) |

**Major and minor changes.** A useful rule: a change that alters what people must or must not do is *major* and goes back through review and approval; a change that only corrects typing errors, contact details or broken links is *minor* and can be approved by the owner. Write the rule down in the framework so it is not decided case by case.

## 3. Communicate and acknowledge

Publishing is not communicating. A policy on the intranet that nobody has been told about is invisible. Communication should tell each audience what changed, why, and what they now need to do differently.

A **policy acknowledgement** is a recorded confirmation by a person that they have received, read and agreed to follow a policy, often captured electronically and repeated after major changes. Typical points at which organisations collect it:

- when someone joins, before they receive system access;
- when a major version is published;
- once a year, combined with security awareness training.

Acknowledgement is evidence that people were informed, which matters if a rule is later broken and disciplinary action follows. In ISO/IEC 27001:2022, clause 7.3 is titled "Awareness" and Annex A includes control 6.3, "Information security awareness, education and training"; in course practice, making sure people know the policies that apply to them is part of that awareness work. For acceptable use in particular, a short briefing with examples works far better than a link to a 12-page PDF.

## 4. Review again: planned and triggered reviews

Policies are reviewed at planned intervals and whenever something significant changes. NIST CSF 2.0 states the expected outcome directly in subcategory GV.PO-02: "Policy for managing cybersecurity risks is reviewed, updated, communicated, and enforced to reflect changes in requirements, threats, technology, and organizational mission" (NIST CSWP 29, 2024).

- **Planned review.** Many organisations review each policy at least once a year. Yearly is common practice, not a figure set by ISO/IEC 27001; what matters is that the interval is defined, written in the framework and actually followed.
- **Triggered review.** Do not wait for the anniversary when there is a new law or regulation, a significant incident, a major audit finding, a merger or reorganisation, a new technology in widespread use (generative AI tools are a recent example) or a pattern of exception requests against the same rule (Lesson S03-L03).

A review that concludes "no change needed" is still a review: record the date, the reviewer and the outcome, and update the next review date. "Last reviewed 2021" on a policy is one of the first things an auditor notices.

**Enforcement** closes the loop. Annex A control 5.36, "Compliance with policies, rules and standards for information security", is about checking that policies are actually followed, and control 6.4, "Disciplinary process", is about acting when they are not. Compliance monitoring results are an important input to the next review: if a rule is broken constantly, either the rule or the way it is supported needs to change.

## 5. Retire

Policies are retired when they are replaced, merged into another policy or no longer needed (for example, a fax policy). Retirement is a lifecycle stage of its own, because a careless retirement leaves gaps:

- **Check dependencies.** Which standards, procedures, contracts, controls and training materials point to this policy? Update them.
- **Approve the withdrawal** at the same level that approved the policy. Withdrawing a rule is a decision.
- **Archive, do not delete.** Keep the retired version for the retention period the organisation has set, so that past decisions and incidents can be judged against the rules that applied at the time.
- **Remove it from circulation** so that nobody follows an old version.

## GCC case

Gulf Meridian Bank's internal audit team reviews the bank's Information Classification Policy. They find:

- the document control block shows version 1.0, approved in 2022, with "next review: 2023";
- the policy refers to a data-centre site that was closed in 2024;
- the intranet holds two different versions, and the service desk uses the older one;
- the CISO says the policy "was reviewed last year", but there is no record;
- new joiners have signed an acknowledgement since 2022, but existing staff have never been asked to.

1. For each finding, name the lifecycle stage that failed.
2. Which finding would you fix first, and why?
3. Draft the document control fields that should be updated after the policy is corrected.

## Knowledge check

1. The CISO approves a change to the Acceptable Use Policy that adds a ban on uploading customer data to public AI tools. The change is published on the intranet the same day. What is missing?

Answer: Two things. A change to what people must or must not do is a major change, so it should go through review and be approved at the policy's approval level, not just by the CISO if the policy is executive-approved. It also needs communication and, ideally, renewed acknowledgement: publishing alone does not tell people the rule has changed.

2. Why should a retired policy be archived rather than deleted?

Answer: Past decisions, incidents and disciplinary cases must be judged against the rules that applied at the time, and auditors and regulators may ask for them. The archive must be kept out of circulation so that nobody follows the old version.

3. Give two events that should trigger a policy review before its planned date.

Answer: Any two of: a new law or regulation; a significant incident; a major audit finding; a merger or reorganisation; a widely adopted new technology; repeated exception requests against the same rule.

## Key terms

- **Document control** — The practices that keep a governed document reliable: a unique ID, version number, owner, approver, effective and review dates, change history, and controlled distribution and archiving.
- **Policy acknowledgement** — A recorded confirmation by a person that they have received, read and agreed to follow a policy, often captured electronically and repeated after major changes.
- **Policy lifecycle** — The stages a policy passes through from creation to withdrawal: draft, review, approve, publish, communicate, review again and retire.
- **Policy owner** — The person accountable for a policy's content, for keeping it current and for answering questions and exception requests about it.

## Summary

- The seven stages are draft, review, approve, publish, communicate, review again and retire; each leaves evidence.
- Document control (ID, version, owner, approver, dates, change history) holds the lifecycle together; ISO/IEC 27001:2022 clause 7.5 covers documented information.
- Publishing is not communicating: tell people what changed and collect acknowledgements.
- Review at a defined interval and on significant change (NIST CSF 2.0 GV.PO-02); record every review, even "no change".
- **Practical takeaway:** for any policy you inherit, check four things first: owner, approval record, last review date and whether the published version is the only one in circulation.

## References

- ISO/IEC 27001:2022 *Information security, cybersecurity and privacy protection — Information security management systems — Requirements*, ISO/IEC: https://www.iso.org/standard/27001
- ISO/IEC 27002:2022 *Information security, cybersecurity and privacy protection — Information security controls*, ISO/IEC: https://www.iso.org/standard/75652.html
- *The NIST Cybersecurity Framework (CSF) 2.0*, NIST CSWP 29, 26 February 2024, National Institute of Standards and Technology: https://doi.org/10.6028/NIST.CSWP.29
