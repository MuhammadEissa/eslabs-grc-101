# Lab 03 — Acceptable Use Policy for Al Noor Health

## Objectives

By the end of this lab you will be able to:

- **GRC101-S03-O4** Write an Acceptable Use Policy for a fictional GCC organisation using the course template.
- **GRC101-S03-O3** Apply the exception process to a real request, deciding on risk acceptance and expiry.
- **GRC101-S03-O5** Use the ten-point review checklist to find and fix common policy-writing mistakes in your own draft.

Time: about 1.5 hours. Allow about 50 minutes for Part A, 10 for Part B, 5 for Part C and 5 for the second look, and the rest to finish any remaining sections.

## Scenario

Al Noor Health is a fictional hospital group in the Emirate of Abu Dhabi: three hospitals and nine outpatient clinics, about 4,500 staff. The people who use its systems include doctors, nurses, allied health and administrative staff, IT and facilities contractors, visiting consultants, and medical and nursing students on placement.

Its main systems are the **electronic medical record (EMR)**, the clinical system that holds each patient's medical history, results and treatment notes; a medical imaging system; email and collaboration tools; shared ward workstations; staff and guest Wi-Fi; and a remote-access service for doctors on call.

Al Noor Health runs an ISMS aligned with ISO/IEC 27001:2022 and must meet the Department of Health – Abu Dhabi's healthcare information and cyber security standard (ADHICS) and UAE law. Its current AUP is a two-page document from 2019 that covers email and internet use only. The Chief Information Security Officer (CISO), the policy owner, has asked you to write a new one. It will go to the Executive Information Governance Committee for approval.

**What has gone wrong in the last 12 months** (from the incident log and the risk register):

1. Doctors and nurses sent photos of wounds, X-rays and lab results to colleagues on personal consumer messaging apps from their own phones.
2. On two wards, nurses shared one EMR login on a ward workstation "to save time at handover".
3. An unencrypted USB stick containing a clinic's appointment list (patient names and phone numbers) was lost.
4. Administrative staff pasted parts of discharge letters into a free public generative AI tool to "tidy the English".
5. A student posted a photo from a ward on social media; a patient's face was visible in the background.
6. Two staff clicked phishing links but did not report them until IT detected the activity three days later.

**What already exists** (refer to these documents; do not rewrite them):

| Document | ID | What it covers |
|---|---|---|
| Information Security Policy | ANH-ISP-001 | Top-level policy |
| Information Classification Standard | ANH-STD-002 | Four levels: Public, Internal, Confidential, Restricted. All patient information is Restricted |
| Authentication Standard | ANH-STD-003 | Password, MFA and session settings |
| Mobile Device Standard | ANH-STD-005 | Requirements for enrolling personal phones in the device management service |
| Exception Procedure | ANH-PRO-012 | How to request a policy exception |
| Disciplinary Procedure | HR-PRO-07 | HR's disciplinary process |

**Tools staff already have:** "Al Noor Secure Chat", an approved clinical messaging app that works on hospital phones and on personal phones enrolled under the Mobile Device Standard; encrypted USB drives issued by IT on request; "Al Noor Assist", an approved AI writing tool hosted for the group; and a "Report phishing" button in the email client.

## Instructions

### Part A: write the AUP (about 50 minutes)

1. Download `S03-aup-template.txt` from this lesson's resources. It contains the 13 sections from Lesson S03-L04 (0–12), each with guidance prompts.
2. Complete every section for Al Noor Health. Replace each prompt with your own text; delete the prompts when you finish.
3. In section 5, write rules that address **all six problems** in the scenario, plus any other topics you judge important (for example remote access or software installation). Group the rules by topic.
4. Write every rule with "must", "must not" or "may". Keep settings and technical details in the existing standards and refer to them by ID.
5. Write section 7 (monitoring and privacy) to say what is monitored and why, without claiming unlimited rights. Note in your cover note which sections legal and HR should review.
6. Aim for an AUP that most staff can read in about ten minutes (roughly 1,200–1,800 words).

### Part B: decide an exception request (about 10 minutes)

The CISO forwards you this request. Use `S03-exception-request-form.txt` to record your recommendation.

> "I am a consultant cardiologist on the night on-call rota. I need to keep sending ECG images to the on-call registrar from my personal phone using my usual messaging app, because Secure Chat takes too long to open on my old phone. Please grant me an exception to the new AUP for one year."

Decide whether to recommend approval, rejection, or approval with conditions. Complete the form, including the requirement affected, the risk, any compensating controls or alternatives, who would need to accept the risk, and the expiry you would set if any.

### Part C: self-review (about 5 minutes)

Run the ten-point review checklist from Lesson S03-L05 on your AUP. For each check, write "Met" or "Fixed", and for each "Fixed" write one line on what you changed.

### Second look (about 5 minutes)

Take a break, then read your section 5 as if someone else wrote it. Mark one rule that is vague, untestable or at the wrong level, and rewrite it.

## Deliverable checklist

Submit everything as text in the **Lab 03 deliverable** practical.

- Cover note (3–5 sentences): what the AUP covers, which existing documents it relies on, and which sections need legal and HR review.
- AUP sections 0–12 completed, with no template prompts left in.
- Document control block complete (ID, version, owner, approver, effective date, next review, related documents).
- Section 5 rules address all six scenario problems, each with "must", "must not" or "may".
- Technical settings referenced to the existing standards, not copied in.
- Exception request form completed with a recommendation and reasons.
- Ten-point checklist completed with "Met" or "Fixed" for every item.
- Only the fictional organisation used; no real employer names or real internal documents.

## References

- ISO/IEC 27001:2022 *Information security, cybersecurity and privacy protection — Information security management systems — Requirements*, ISO/IEC: https://www.iso.org/standard/27001
- ISO/IEC 27002:2022 *Information security, cybersecurity and privacy protection — Information security controls*, ISO/IEC: https://www.iso.org/standard/75652.html
- Department of Health – Abu Dhabi: https://www.doh.gov.ae
- Lessons S03-L01 (policy hierarchy), S03-L03 (exceptions), S03-L04 (anatomy of an AUP) and S03-L05 (common mistakes and the review checklist) in this session.
