# S01-L04 — Who does what: classifying GRC tasks by line

## Overview

Knowing the Three Lines Model is not the same as using it. In practice, GRC professionals are constantly asked "Whose job is this?", when a regulator raises an issue, when a new control is designed or when two teams both think the other owns a risk. This lesson gives you a short method for classifying any GRC task by line, and practises it on worked examples from Gulf Meridian Bank.

## Learning objectives

- **GRC101-S01-O4** Classify everyday GRC tasks by the line that owns them
- **GRC101-S01-O2** Describe the IIA Three Lines Model (2026): board, management, second-line roles, internal audit

## 1. A five-question method

Read the task, then ask these questions in order. Stop at the first "yes", unless question 1 sends you on to the next question.

1. **Is the work done by someone outside the organisation?** If an outside firm is engaged and directed by one of the lines, classify the work by that engaging function and go on to question 2 for that function. If it is an outside party serving an outside audience, such as a statutory external auditor or a regulator's inspection, it is an **other provider of assurance or advice**.
2. **Is this setting direction, approving appetite or charters, or overseeing results?** Then it is a **board** task (often done through a committee).
3. **Does the person or team own the risk, deliver the service, or design and operate the process or control?** Then it is a **first-line** (management) task.
4. **Does a role within management provide specialist expertise, support, monitoring or challenge on a risk-related matter, without owning the risk?** Then it is a **second-line role**.
5. **Is it independent, objective assurance or advice from the function that reports functionally to the board?** Then it is **internal audit** (third line).

Two rules apply throughout:

- **Classify the activity, not the job title.** The 2026 Three Lines Model is about roles. The same title can be first line in one bank and second line in another.
- **Outsourcing does not move a line.** The IIA's 2026 statement is clear that outsourcing changes neither an activity's role in the model nor the board's accountability, which is why question 1 sends outsourced work back to the function that directs it.

## 2. Worked examples at Gulf Meridian Bank

Gulf Meridian Bank is a fictional UAE bank. It has a board with an audit committee and a risk committee, a **chief risk officer (CRO)**, the senior manager who leads the organisation's risk management function, and a **chief information security officer (CISO)**, the senior manager who leads an organisation's information security programme. At Gulf Meridian Bank the CISO reports to the CRO and sets security policy and monitors compliance with it, while IT Operations runs the security tools.

| Task | Line | Why |
|---|---|---|
| The audit committee approves the internal audit charter and the annual audit plan | Board | Oversight: the board, through its committee, sets internal audit's mandate and scope |
| Branch managers perform a daily cash count under dual control | First line | They operate a control in the process they run |
| The **security operations centre (SOC)**, the team that monitors systems for security events, investigates alerts and responds to incidents, contains malware on a branch workstation. At Gulf Meridian Bank it sits in IT Operations | First line | It operates detective controls (which spot unwanted events) and corrective controls (which limit the damage and fix the cause) day to day |
| The operational risk team designs the bank-wide risk rating method and trains business units to use it | Second-line role | Specialist expertise and support on a risk-related matter; it does not own the business risks |
| Financial crime compliance tests a monthly sample of customer due diligence files and reports trends | Second-line role | Monitoring of first-line compliance |
| Internal audit follows up last year's audit actions and reports overdue items to the audit committee | Internal audit | Part of independent assurance; it reports functionally to the board |
| The CISO hires a penetration testing firm to test the mobile banking app before launch | Second-line role (outsourced) | The firm's work is engaged and directed by the CISO, a second-line role at this bank, so it takes that line |

Notice the last row. If the head of digital banking had hired the same firm, the test would support the first line. The firm is the same; the classification follows whoever engages and directs the work.

## 3. Common traps

**Trap 1: "Information security is always second line."** Not so. Running firewalls, managing antivirus or approving firewall rule changes is operating controls, which is first-line work, wherever the team sits on the organisation chart. Setting security policy, monitoring compliance with it and challenging IT's risk assessments are second-line activities. Many organisations split security this way. In others, the CISO reports to the chief information officer and runs operations as well, and so works mainly in the first line.

**Trap 2: "Support functions are second line."** The IIA's 2026 statement acknowledges that some consider support functions such as HR, administration and building services to be second-line roles, but the model regards first-line roles as including back-office activities. Second-line roles are those focused on risk-related matters.

**Trap 3: "Whoever writes the policy owns it."** A second-line team often drafts a policy, but approval comes from the board or an executive committee, and the first line implements it. Drafting, approving and implementing are three different tasks in three different lines.

**Trap 4: "The person who checks can also do."** If the same person both operates a control and reports that it works, the check is worthless. This is why GRC relies on **segregation of duties**: splitting a task between different people so that no one person can both carry out and approve, or both do and check, the same activity. A second-line team that operates a control should not also be the only one monitoring it.

**Trap 5: "Internal audit fixes what it finds."** Internal audit recommends; management decides and acts. If an auditor designs the fix, the auditor cannot later give objective assurance on it.

## 4. When one person performs two roles

Small organisations and lean teams often combine roles. The 2026 statement accepts that overlaps happen and asks for safeguards, not purity:

- write down who does what (for example in a charter or role description);
- get board approval of any expanded remit;
- arrange an independent review of the overlapping area;
- tell the board promptly when objectivity could be at risk.

When you classify a task performed by someone with two roles, classify the task by the role being performed at that moment, then name the safeguard that should be in place.

## GCC case

Gulf Meridian Bank is moving its customer onboarding application to a cloud service provider. The following happens over three months:

1. The head of digital banking sponsors the project and signs off the business case.
2. The IT project team configures the cloud environment and writes the access control procedures.
3. The information security risk team, reporting to the CRO, reviews the project's risk assessment and challenges the rating of the data residency risk.
4. Compliance checks the arrangement against the CBUAE Outsourcing Regulation for Banks and records the obligation in the obligations register.
5. The head of digital banking formally accepts a residual risk about the provider's log retention, for six months, within appetite.
6. The board risk committee receives a summary of the material outsourcing and notes it.
7. Internal audit is asked by the project team to "approve the design" of the controls before go-live.

Questions:

1. Classify steps 1 to 6 by line, with a one-line reason for each.
2. How should internal audit respond to the request in step 7, and why?
3. Who remains accountable for the outsourced service if the cloud provider fails?

## Knowledge check

1. Gulf Meridian Bank's HR department runs annual security awareness training enrolment for all new staff. Which line is this?

Answer: First line. HR is a support function, and the 2026 model regards first-line roles as including back-office activities, keeping second-line roles for risk-related matters. If the information security function designs the training content and monitors completion, that part is a second-line role.

2. The compliance team operates the bank's sanctions screening tool and also reports to the board that screening is effective. What is the problem?

Answer: It is operating the control and reporting on its own effectiveness, which breaks segregation of duties and creates a self-review threat. Either the operation should move to the first line, or someone independent, such as internal audit, should give assurance over it.

3. Internal audit engages an external firm to perform the cybersecurity audit in its annual plan. Which line does the firm's work belong to?

Answer: The third line. Outsourced work is classified by the function that engages and directs it, here internal audit.

## Key terms

- **Chief information security officer (CISO)** — The senior manager who leads an organisation's information security programme.
- **Chief risk officer (CRO)** — The senior manager who leads the organisation's risk management function.
- **Security operations centre (SOC)** — The team that monitors systems for security events, investigates alerts and responds to incidents.
- **Segregation of duties** — Splitting a task between different people so that no one person can both carry out and approve, or both do and check, the same activity.

## Summary

- Classify a task with five questions: outside party or outsourced work first, then oversight (board), ownership and operation (first line), expertise, support, monitoring and challenge within management (second-line role), and independent assurance or advice (internal audit).
- Classify the activity, not the job title or the department.
- Outsourced work takes the line of the function that engages and directs it; accountability does not move.
- Drafting, approving and implementing are different tasks, often in different lines; segregation of duties keeps "doing" and "checking" apart.
- **Practical takeaway:** when someone asks "whose job is this?", answer with the line, the accountable person and, if roles overlap, the safeguard.

## References

- *Assurance and Advice in Support of Effective Governance: Three Lines Model*, Statement of Position, 8 July 2026, The Institute of Internal Auditors: https://www.theiia.org/globalassets/site/resources/statements-of-position/tlm_assurance_advice_support_effective_gov_en.pdf
- CBUAE Rulebook (Outsourcing Regulation for Banks), Central Bank of the UAE: https://rulebook.centralbank.ae/en
