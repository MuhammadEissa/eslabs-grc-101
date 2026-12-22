# S06-L01 — What controls do: types and categories

## Overview

Every framework in this session is, at heart, a list of controls. Before you can map controls between frameworks, you need to be able to say what a control *does* (prevent, detect, correct…) and what it is *made of* (people and process, technology, or physical barriers). This lesson gives you that vocabulary, shows how ISO/IEC 27002:2022 expresses the same ideas, and practises it on controls from Gulf Meridian Bank's control library.

## Learning objectives

- **GRC101-S06-O1** Classify controls by type and category

## 1. What a control is

Session 01 defined a **control** as any action, process, device or practice that management, the board or others use to manage risk and make it more likely that objectives are achieved. ISO/IEC 27002:2022 puts it more briefly: a control is a "measure that maintains and/or modifies risk".

That short definition contains a useful idea. Some controls **modify** risk: they change how likely an event is or how bad its effect would be. Others **maintain** risk: they keep an existing level of protection in place. ISO/IEC 27002 gives an example: "An information security policy, for example, can only maintain risk, whereas compliance with the information security policy can modify risk." A policy on its own changes nothing; people and systems following it do.

Three practical points follow:

- **A control is described by what it achieves, not by the product used.** "Multi-factor authentication (MFA) for all remote access" is a control; "Product X" is a tool that may implement it.
- **A control has an owner, a frequency and evidence.** These are the fields of the control library you met in Session 01 (Lesson S01-L03).
- **Controls rarely work alone.** A firewall rule (technical) depends on a change procedure (administrative) and on someone reviewing the rule set (detective). Layering controls so that one failure does not expose the asset is called **defence in depth**.

A **control framework** is a published, structured set of controls or control outcomes that organisations use as a reference to design, assess and report on their own controls. ISO/IEC 27001 Annex A, the NIST Cybersecurity Framework (CSF) 2.0 and the CIS Controls, the three frameworks in this session, are all control frameworks, each built for a different purpose.

## 2. Control types: what the control does

A **control type** is a way of grouping controls by when and how they act on a risk: before, during or after an unwanted event. The types below are common professional vocabulary. Not every framework uses all of them.

| Type | What it does | When it acts | Example at Gulf Meridian Bank |
|---|---|---|---|
| Preventive | Stops an unwanted event from happening | Before | MFA blocks a login with a stolen password |
| Detective | Finds an event that is happening or has happened | During or after | The security operations centre (SOC) investigates an alert for unusual logins |
| Corrective | Limits the damage and fixes the cause after an event | After | Isolating an infected laptop and removing the malware |
| Deterrent | Discourages someone from trying | Before | A login banner warning that activity is monitored and misuse is disciplined |
| Directive | Tells people what they must or must not do | Before | The acceptable use policy and its acknowledgement |
| Recovery | Restores normal operations after a disruption | After | Restoring the core banking database from backup |
| Compensating | Reduces the risk when the normally required control cannot be applied | Instead of another control | Extra monitoring on a legacy system that cannot support MFA |

Definitions you will use:

- A **preventive control** stops an unwanted event from happening, for example by blocking unauthorised access.
- A **detective control** identifies and reports an unwanted event while it is happening or after it has happened.
- A **corrective control** limits the impact of an event that has happened and fixes its cause so that it does not recur.
- A **deterrent control** discourages people from attempting an unwanted action, usually by making the consequences visible.
- A **directive control** tells people what is required, allowed or forbidden, such as a policy, a standard or a signed rule.
- A **recovery control** restores systems, data and operations to normal after a disruption.
- A **compensating control** is a control put in place to reduce a risk when the control normally required cannot be applied, so that the risk stays close to the level the requirement intended. Session 03 used it in the policy exception process.

Recovery is often treated as a kind of corrective control, and deterrent controls often also prevent. When you classify, choose the **primary** type, the main way the control reduces risk, and mention a secondary type if it helps.

### Tips for classifying

- **Ask "when does it act?"** Before the event: preventive, deterrent or directive. While it happens or soon after: detective. After the event: corrective or recovery.
- **A review is usually detective.** A quarterly access review does not stop anyone getting access; it *finds* access that should not exist. The removal that follows is corrective.
- **Logging alone is not detection.** Collecting logs supports detection; someone or something must analyse them and raise an alert. An auditor will ask who looks at the logs and how often.
- **Compensating is about the reason, not the action.** Extra monitoring is a detective control by type; it becomes *compensating* because it replaces a required control that cannot be applied.

## 3. Control categories: what the control is made of

A **control category** is a way of grouping controls by how they are implemented: through people and process, through technology, or through physical means.

- An **administrative control** is implemented through management decisions, policies, procedures, training and people's actions; it is also called a managerial or organisational control. *Examples:* the information security policy, the joiner-mover-leaver process, background screening, security awareness training, supplier contract clauses.
- A **technical control** is implemented through technology such as software, hardware or system configuration; it is also called a logical control. *Examples:* MFA, encryption, firewall rules, endpoint protection, automated patching, SIEM alert rules.
- A **physical control** is implemented through physical means that protect facilities, equipment and people. *Examples:* badge readers on the data centre door, locked cabinets, CCTV, fire suppression, visitor escorts.

Type and category are two separate questions, so every control has both. For example:

| Control | Type | Category |
|---|---|---|
| CCTV covering the data centre entrance | Detective (and deterrent) | Physical |
| Quarterly privileged access review | Detective | Administrative |
| MFA for remote access | Preventive | Technical |
| Annual incident response tabletop exercise | Corrective (prepares the response) | Administrative |
| Badge reader on the server room | Preventive | Physical |

Some controls combine categories. Automated leaver removal is a technical control that depends on an administrative trigger from HR. In a control library, record the category of the control *as described*. If the description mixes two, consider splitting it into two controls with separate owners.

## 4. How ISO/IEC 27002:2022 expresses the same ideas

**ISO/IEC 27002** is the ISO/IEC standard that gives guidance on a reference set of information security controls; its 2022 edition contains the same 93 controls listed in ISO/IEC 27001:2022 Annex A. Lesson S06-L02 covers it in detail. Two features matter here.

**Themes instead of categories.** ISO/IEC 27002:2022 groups its controls into four themes: organizational, people, physical and technological. They map loosely onto the three categories:

| Common category | ISO/IEC 27002:2022 theme(s) |
|---|---|
| Administrative | Organizational controls and people controls |
| Technical | Technological controls |
| Physical | Physical controls |

The match is not exact. For example, "Use of cryptography" sits in the technological theme, but the key management rules around it are administrative in practice.

**Attributes, including control type.** The 2022 edition presents its controls "using a simple taxonomy and associated attributes". A **control attribute** is a label that ISO/IEC 27002:2022 attaches to each control, such as its control type, so that controls can be sorted and viewed in different ways. The control type attribute uses three values: preventive, detective and corrective. Using the attributes is optional; organisations may ignore them or add their own. The longer list of types in section 2 is still useful, because auditors, the CIS Controls and many organisations use it.

## 5. Why classification matters in practice

Classifying controls is not an academic exercise. It answers questions boards and auditors ask:

- **Balance.** If almost every control on a critical risk is preventive, how would you know when one fails? A healthy set has preventive controls backed by detective and corrective ones.
- **Evidence.** Each type leaves different evidence. Preventive technical controls leave configuration settings and blocked-event logs. Detective administrative controls leave signed review reports. Corrective controls leave tickets and post-incident reviews. Knowing the type tells you what evidence to ask for.
- **Testing.** Technical controls can often be tested automatically or by inspecting configuration. Administrative controls are tested by sampling records and interviewing people. Physical controls are tested by observation. Session 09 builds on this.
- **Mapping.** Frameworks cluster controls differently, and type and category help you find the right match. A detective review of accounts belongs in a different part of the NIST CSF from a preventive login control.

## GCC case

Al Noor Health, a fictional Abu Dhabi hospital group, is preparing for an inspection. Its control library lists these controls for patient records in the electronic medical record (EMR) system:

1. Clinicians sign an acceptable use statement before receiving EMR access.
2. The EMR locks a session after 10 minutes of inactivity.
3. Each month, the privacy team runs a report of staff who opened records of patients outside their own ward, and investigates every match.
4. A screen at each EMR login warns that all access to patient records is logged and that misuse leads to disciplinary action.
5. After a confirmed privacy breach, the hospital follows its breach response procedure, notifies the affected parties as required and retrains the staff involved.

Questions:

1. Give the primary type and the category of each control.
2. Which control would tell the hospital that control 2 or control 4 had failed to stop a curious employee?
3. The inspection team notes that the EMR in one older clinic cannot lock sessions automatically. What compensating control could the hospital propose, and what type and category is it?

## Knowledge check

1. A bank's daily reconciliation compares card transactions with the card scheme's settlement file and flags any mismatch for investigation. What is the control's primary type and category?

Answer: Detective and administrative (a process run by people, even if supported by a report). It finds errors or fraud after the transactions have happened; it does not prevent them.

2. Why is "we have a SIEM" not a complete description of a detective control?

Answer: A SIEM is a tool. The control is the activity that detects events, such as "the SOC reviews and triages high-severity SIEM alerts 24/7 within 15 minutes", with an owner, a frequency and evidence. Without someone analysing the alerts, the tool only collects logs.

3. Which ISO/IEC 27002:2022 theme would usually hold a background screening control, and which common category is it?

Answer: The people theme (screening is control 6.1 in ISO/IEC 27002:2022). In the three-category scheme it is an administrative control.

## Key terms

- **Administrative control** — A control implemented through management decisions, policies, procedures, training and people's actions; also called a managerial or organisational control.
- **Compensating control** — A control put in place to reduce a risk when the control normally required cannot be applied, so that the risk stays close to the level the requirement intended.
- **Control** — Any action, process, device or practice that management, the board or others use to manage risk and make it more likely that objectives are achieved.
- **Control attribute** — A label that ISO/IEC 27002:2022 attaches to each control, such as its control type, so that controls can be sorted and viewed in different ways.
- **Control category** — A way of grouping controls by how they are implemented: through people and process (administrative), technology (technical) or physical means (physical).
- **Control framework** — A published, structured set of controls or control outcomes that organisations use as a reference to design, assess and report on their own controls.
- **Control type** — A way of grouping controls by when and how they act on a risk: before, during or after an unwanted event (for example preventive, detective or corrective).
- **Corrective control** — A control that limits the impact of an event that has happened and fixes its cause so that it does not recur.
- **Defence in depth** — Layering several independent controls so that the failure of one does not leave an asset unprotected.
- **Detective control** — A control that identifies and reports an unwanted event while it is happening or after it has happened.
- **Deterrent control** — A control that discourages people from attempting an unwanted action, usually by making the consequences visible.
- **Directive control** — A control that tells people what is required, allowed or forbidden, such as a policy, a standard or a signed rule.
- **ISO/IEC 27002** — The ISO/IEC standard that gives guidance on a reference set of information security controls; its 2022 edition contains the same 93 controls listed in ISO/IEC 27001:2022 Annex A.
- **Physical control** — A control implemented through physical means that protect facilities, equipment and people, such as locks, badge readers and CCTV.
- **Preventive control** — A control that stops an unwanted event from happening, for example by blocking unauthorised access.
- **Recovery control** — A control that restores systems, data and operations to normal after a disruption.
- **Technical control** — A control implemented through technology such as software, hardware or system configuration; also called a logical control.

## Summary

- A control is a measure that maintains or modifies risk; describe it by what it achieves, with an owner, a frequency and evidence.
- **Type** answers "what does it do and when?": preventive, detective, corrective, plus deterrent, directive, recovery and compensating.
- **Category** answers "what is it made of?": administrative, technical or physical. Every control has both a type and a category.
- ISO/IEC 27002:2022 groups controls into four themes (organizational, people, physical, technological) and tags each with attributes, including a control type of preventive, detective or corrective.
- **Practical takeaway:** for any critical risk, list its controls by type. If you find only preventive controls, ask how you would know they had failed, and add a detective control.

## References

- ISO/IEC 27002:2022 *Information security, cybersecurity and privacy protection — Information security controls*, ISO/IEC: https://www.iso.org/standard/75652.html
- ISO/IEC 27001:2022 *Information security management systems — Requirements*, ISO/IEC: https://www.iso.org/standard/27001
- NIST Computer Security Resource Center glossary, "compensating controls" (from SP 800-53 Rev. 5 and SP 800-53B), NIST: https://csrc.nist.gov/glossary/term/compensating_controls
