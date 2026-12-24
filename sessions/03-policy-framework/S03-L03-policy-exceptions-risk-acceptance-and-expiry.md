# S03-L03 — Policy exceptions: risk acceptance and expiry

## Overview

No policy fits every system and every situation. A legacy application cannot support the password standard; a surgeon needs to share an image urgently; a supplier's tool only works one way. Organisations that have no exception process get exceptions anyway, silently and without anyone accepting the risk. This lesson shows how to run an exception process that keeps deviations visible, risk-assessed, approved by the right person and time-limited.

## Learning objectives

- **GRC101-S03-O3** Apply an exception process with risk acceptance and expiry

## 1. What an exception is, and what it is not

A **policy exception** is a documented, approved and time-limited permission not to meet a specific policy or standard requirement, granted after the risk has been assessed and accepted; also called a waiver or dispensation.

Four features make something an exception rather than a breach:

1. **Specific.** It names the exact requirement (for example "Authentication Standard, requirement 3.2: minimum 14-character passwords"), the system or people affected, and nothing more.
2. **Risk-assessed.** Someone has assessed the risk of not meeting the requirement, including any compensating controls.
3. **Approved and accepted.** A person with the authority to do so has approved the deviation, and the **risk owner** (the person with the accountability and authority to manage a particular risk) has formally accepted the remaining risk.
4. **Time-limited.** It has an expiry date and a plan to return to compliance.

It is useful to separate exceptions from four situations that look similar:

| Situation | What it is | What to do |
|---|---|---|
| A requirement is not met and nobody approved it | Non-compliance | Report it, assess it, fix it or raise an exception |
| The same exception is requested by many teams for the same reason | A sign that the requirement is wrong or unsupported | Review the standard (Lesson S03-L02, triggered review) |
| A deviation is wanted permanently | A policy change, not an exception | Change the policy or standard through the lifecycle |
| An emergency forces immediate action | An emergency exception | Allow it with short validity (days, not months), record it and complete the full process afterwards |

## 2. The exception process

```text
1 REQUEST       requester states the requirement, scope, reason, period and plan
      |
2 ASSESS RISK   a second-line role assesses the risk, with the requester
      |
3 COMPENSATING  controls agreed and in place before approval
  CONTROLS
      |
4 DECIDE        approver confirms the deviation; risk owner accepts the risk
      |
5 RECORD        entry in the exception register
      |
6 MONITOR       owner and a second-line role track controls and remediation
      |
7 EXPIRE        close, renew after a new assessment, or escalate
```

1. **Request.** The requester explains which requirement cannot be met, why, for which systems or people, for how long, and what the plan is to comply. "It is inconvenient" is not a justification; "the vendor does not support it until version 9, due in March" is.
2. **Assess the risk.** A second-line role (for example, the GRC or information-risk team) assesses the risk of the deviation using the organisation's normal risk method: what could happen, how likely, how bad.
3. **Compensating controls.** A **compensating control** is a control put in place to reduce a risk when the control normally required cannot be applied, so that the risk stays close to the level the requirement intended. Examples: extra monitoring, network isolation, restricting who can use the system. Compensating controls must actually be in place before approval, not promised.
4. **Decide.** Two decisions are needed, and they are often confused:
   - **Approval of the deviation** by the policy owner, their delegate or the authority the approval matrix requires, who confirms that the deviation is justified and the compensating controls are adequate.
   - **Risk acceptance**: a documented decision, by someone with the authority to make it, to keep a risk without further treatment, usually within risk appetite and for a set period. Acceptance is given by the risk owner, at a level that matches the size of the residual risk.
5. **Record.** Every exception goes into the **exception register**: the record of every policy exception requested, with its reference, requirement, risk rating, compensating controls, approver, expiry date and status. Rejected requests are recorded too.
6. **Monitor.** The owner checks that compensating controls keep operating and the remediation plan is on track; a second-line role reports open and overdue exceptions.
7. **Expire.** At expiry, the exception is closed (because the system now complies), renewed only after a fresh risk assessment, or escalated. An expired exception that is still in use is non-compliance.

**Who accepts the risk?** The security team should not accept business risk on the business's behalf. Security assesses and advises; the risk owner, who benefits from keeping the system, accepts. This mirrors the Three Lines Model from Session 01: management (first line) owns risk, second-line roles provide expertise and challenge. ISO/IEC 27005:2022 gives guidance on risk acceptance as part of risk treatment.

**Approval matrix.** Authority should rise with residual risk. A typical matrix, linked to the organisation's risk appetite:

| Residual risk after compensating controls | Approves the deviation | Accepts the risk | Maximum term |
|---|---|---|---|
| Low | Policy owner's delegate (for example, security architect) | Risk owner (head of department) | 12 months |
| Medium | Policy owner (for example, CISO) | Risk owner at senior management level | 6 months |
| High, within appetite | Executive risk committee | Chief executive or executive risk committee | 3 months, reported to the board risk committee |
| Critical or outside appetite | Not normally approved | Board risk committee only, by explicit decision | Exceptional |

The figures above are course examples. Each organisation sets its own, but the principle (higher risk, more senior acceptance, shorter term) is universal.

## 3. Expiry: why every exception needs an end date

Exceptions without expiry dates become permanent, invisible weaknesses. Expiry forces three healthy things:

- **A remediation plan.** If the requester knows the exception ends in six months, they plan the upgrade.
- **Re-assessment.** Threats change. A deviation that was low risk last year may be high risk after a new attack technique appears.
- **Pressure on the policy.** If the same exception is renewed again and again, the requirement may be unrealistic and should be reviewed.

Good practice is a maximum term (often 12 months or less), no automatic renewal, reminders to the owner before expiry and a report of overdue exceptions to the risk committee. A renewal is a new request with a new assessment, not a date change in a spreadsheet.

## 4. Worked example: an exception request at Gulf Meridian Bank

The bank's branch cash-management application cannot enforce the Authentication Standard's 14-character password rule. The vendor supports longer passwords and single sign-on (SSO) from version 9, due in the first quarter of 2027. The head of branch banking requests an exception.

```text
EXCEPTION REQUEST                      Ref: EX-2026-031
Requester:        Head of Branch Banking
Requirement:      Authentication Standard (GMB-STD-011) req. 3.2:
                  passwords of at least 14 characters
System / scope:   Branch cash-management application, 46 branch users
Reason:           Application supports a maximum of 10 characters;
                  vendor fix in version 9 (expected Q1 2027)
Risk if unmet:    Weaker passwords could be guessed or cracked, giving
                  access to cash-position data and limit changes
Compensating      1. Access only from branch network segment
controls:         2. Account lockout after 5 failed attempts
                  3. SOC alert on any login outside branch hours
                  4. Limit changes need a second approver (four-eyes)
Residual risk:    Medium (assessed by IS Risk, 12 Oct 2026)
Approved by:      CISO (policy owner), 15 Oct 2026
Risk accepted by: Chief Operating Officer (risk owner, senior level)
Expiry:           15 Apr 2027 (6 months; matrix maximum for Medium)
Remediation:      Upgrade to version 9 and enable SSO by 15 Mar 2027
Status:           Open, register entry created 15 Oct 2026
```

Points to notice:

- The request names one requirement, one system and a known number of users.
- The compensating controls reduce the chance of misuse (network restriction, lockout) and the impact (four-eyes on limit changes), and add detection (SOC alert).
- The CISO approves the deviation; the risk is accepted by a senior manager in the business, not by security.
- The expiry date gives one month after the planned upgrade, not an open-ended margin.

## 5. Running the exception register

The register is how the organisation sees its exceptions as a whole. Useful measures for the risk committee:

- number of open exceptions, by risk level and by policy;
- exceptions past their expiry date (each one is non-compliance);
- exceptions renewed more than once (a sign the remediation is not happening or the rule is wrong);
- average age of open exceptions.

Auditors often sample the register: they check that each exception has an approver with the right authority, compensating controls that actually operate, and an expiry date that has not passed.

## GCC case

Al Noor Health, the fictional Abu Dhabi hospital group, runs a laboratory analyser whose embedded computer uses an operating system that no longer receives security updates. The manufacturer will not support an upgrade, and a replacement analyser is in the 2027 budget. The Patching Standard requires all systems to run supported, patched operating systems. The laboratory director emails the security team: "Please add this to your exception list, it is a medical device so it is exempt."

1. What is wrong with the laboratory director's request as written?
2. Suggest three compensating controls suitable for a networked laboratory device.
3. Who should accept the risk, and what expiry date would you propose? Justify both.

## Knowledge check

1. A team asks for an exception "until further notice". Why should the security team refuse to process it in that form?

Answer: Every exception must have an expiry date and a plan to comply. Without one, the deviation becomes a permanent, unmanaged weakness. If the team believes the requirement can never be met, that is a request to change the policy or standard, not an exception.

2. The CISO assesses an exception as medium risk and signs it as "risk accepted". What is the problem?

Answer: The CISO can approve the deviation as policy owner, but risk acceptance belongs to the risk owner in the business, at a level that matches the residual risk. Security assesses and advises; it does not accept business risk on the business's behalf.

3. An exception expired two months ago and the system still does not comply. What is its status, and what should happen?

Answer: It is now non-compliance, not an exception. It should be reported as overdue and escalated; the owner either fixes the system or submits a new request with a fresh risk assessment.

## Key terms

- **Compensating control** — A control put in place to reduce a risk when the control normally required cannot be applied, so that the risk stays close to the level the requirement intended.
- **Exception register** — The record of every policy exception requested, with its reference, requirement, risk rating, compensating controls, approver, expiry date and status.
- **Policy exception** — A documented, approved and time-limited permission not to meet a specific policy or standard requirement, granted after the risk has been assessed and accepted; also called a waiver or dispensation.
- **Residual risk** — The level of risk that remains after existing controls and treatment.
- **Risk acceptance** — A documented decision, by someone with the authority to make it, to keep a risk without further treatment, usually within risk appetite and for a set period.
- **Risk owner** — The person with the accountability and authority to manage a particular risk.

## Summary

- An exception is specific, risk-assessed, approved and time-limited; anything else is non-compliance or a policy change.
- Seven steps: request, assess, compensating controls, decide, record, monitor, expire.
- Two decisions: the policy owner, or the authority the approval matrix requires, approves the deviation; the risk owner accepts the residual risk, at a level that matches it.
- Expiry forces remediation and re-assessment; repeated renewals signal a rule to review.
- **Practical takeaway:** never sign an exception that lacks an expiry date, compensating controls already in place, and a named risk owner with the authority to accept the residual risk.

## References

- ISO/IEC 27005:2022 *Information security, cybersecurity and privacy protection — Guidance on managing information security risks*, ISO/IEC: https://www.iso.org/standard/80585.html
- ISO/IEC 27001:2022 *Information security, cybersecurity and privacy protection — Information security management systems — Requirements*, ISO/IEC: https://www.iso.org/standard/27001
- *Assurance and Advice in Support of Effective Governance: Three Lines Model*, Statement of Position, 8 July 2026, The Institute of Internal Auditors: https://www.theiia.org/globalassets/site/resources/statements-of-position/tlm_assurance_advice_support_effective_gov_en.pdf
