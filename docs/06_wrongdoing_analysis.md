# 06 - Wrongdoing Analysis: Everything Jean Did Wrong

This section breaks down every violation, red flag, and questionable behavior identified across Jean's digital artifacts. Some of these are clear-cut legal violations. Others are serious policy failures. Together they paint a picture of a CFO who had no regard for the security of her employees' most sensitive personal data.

---

## Overview: The Violation Scorecard

```
VIOLATION                                    TYPE          SEVERITY
--------------------------------------------------------------------
1. Unprotected PII sitting on Desktop        Security      CRITICAL
2. SSN data sent via unencrypted email       Legal/Policy  CRITICAL
3. Sent file to unauthorized external party  Legal/Criminal CRITICAL
4. Used AIM (unsanctioned app)               Policy        HIGH
5. Legally evasive language in email         Obstruction   HIGH
6. Google Alerts monitoring competitor       Suspicious    MEDIUM
7. No file-level encryption on m57biz.xls   Security      HIGH
8. Personal app use on corporate device      Policy        MEDIUM
--------------------------------------------------------------------
COUNT: 8 identified violations or red flags
```

---

## Violation 1: Unprotected PII Stored on the Desktop

**What was found:**
`m57biz.xls` was stored directly on Jean's Desktop with no password protection and no encryption. The file was completely open to anyone who touched her laptop.

**Why this is wrong:**

```
WHAT JEAN HAD ON HER DESKTOP:
  9 employee Social Security Numbers
  9 employee salaries
  All job titles and positions
  Complete internal compensation structure

WHAT PROTECTION WAS IN PLACE:
  Password on the file:  None
  Encryption:            None
  Access controls:       None
  Secure storage:        None
```

A CFO's laptop is one of the highest-risk devices in any organization. It typically contains the most sensitive financial and HR data in the company. Storing unencrypted SSN data on the Desktop is the equivalent of leaving a folder of passports and Social Security cards on your kitchen counter with the front door unlocked.

**Standards violated:**
- NIST SP 800-122: Guide to Protecting the Confidentiality of Personally Identifiable Information
- IRS Publication 4557: Safeguarding Taxpayer Data (SSNs are taxpayer identifiers)
- Basic fiduciary duty as CFO to protect employee data

---

## Violation 2: Sending SSN Data Over Unencrypted Email

**What happened:**
Jean attached m57biz.xls, containing 9 employees' SSNs and salaries, to a plain email with no encryption on the attachment and no secure delivery mechanism.

**Why this is wrong:**

```
STANDARD EMAIL:
  Encryption at rest:    NOT guaranteed
  Encryption in transit: Depends on server config, not guaranteed end-to-end
  Access controls:       None after delivery
  Recipient verification: None built in
  Audit trail:           Only what sender's mail server retains

PROPER SECURE DOCUMENT DELIVERY WOULD INCLUDE:
  Password-protected attachment (minimum)
  Encrypted email (PGP or S/MIME)
  Verified recipient identity before sending
  Confirmation of legitimate business need
```

A CFO sending SSN data via a standard email attachment would be considered unacceptable practice under virtually any corporate security policy or compliance framework (SOC 2, ISO 27001, HIPAA adjacent policies, etc.).

---

## Violation 3: Sending the File to an Unauthorized External Recipient

**What happened:**
Jean included `tuckgorge@gmail.com` in the CC field of her email. This is not an M57.Biz address. This person had no business reason to receive 9 employees' SSNs and salaries. The file then appeared on a competitor's website.

**Why this is the most serious violation:**

```
RECIPIENT ANALYSIS:
  bob@m57.biz          --> Internal, has some business context
  tuckgorge@gmail.com  --> EXTERNAL, unknown, no M57 affiliation
                           No verification performed
                           No authorization obtained
                           Data ended up on competitor's website

WHAT A RESPONSIBLE CFO SHOULD HAVE DONE:
  Step 1: Verify the identity of anyone requesting SSN data by phone
  Step 2: Confirm a legitimate business need exists
  Step 3: Obtain written authorization from appropriate authority
  Step 4: Send only through a secure, encrypted channel
  Step 5: Never include any external party without verified authorization
```

Jean did none of these things. She forwarded a document containing the SSNs of everyone she worked with to a Gmail address she apparently did not question.

---

## Violation 4: Using AOL Instant Messenger on a Corporate Device

**What was found:**
- AIM appeared in Run Programs artifacts (it was deliberately launched)
- Registry entries link AIM's domain (x.aim.com) to m57biz.xls
- AIM web logins confirmed in Web History (5,339 entries)
- AIM activity occurred during the same window as the document exfiltration

**Why this matters:**

```
AIM vs. CORPORATE COMMUNICATION TOOLS
                         AIM          Corporate Email/Slack
  Message logging:       NO           YES
  IT monitoring:         NO           YES
  Legal hold capability: NO           YES
  Archiving:             NO           YES
  Access controls:       NO           YES
  End-to-end security:   NO           YES (for proper tools)

Result of Jean using AIM:
  Any conversations about m57biz.xls she had over AIM
  are completely gone. Unrecoverable. Unreviewed.
  That gap in the record is itself suspicious.
```

AIM is a consumer app designed for casual personal use. It has no place on a device that handles employee PII. For a CFO, using an unmonitored, unarchived messaging platform is a serious security and compliance failure.

---

## Violation 5: Legally Evasive Language in Email

**The email Jean sent (body text):**

> "Jean, it is very difficult for me to tell the difference between what I'm
> sending to you and what you are sending back to me.
>
> Since this email might be used as evidence in a court of law, could you
> please just answer the question:
>
> 1. Is your SSN 432-34-6432?"

Let's break this down phrase by phrase:

```
PHRASE 1:
"It is very difficult for me to tell the difference between
what I'm sending to you and what you are sending back to me."

ANALYSIS:
This is deliberate confusion. Jean is obfuscating the communication
flow. This reads like someone setting up a "who can tell what happened"
defense rather than someone trying to honestly resolve a data leak.
An innocent person would write: "I got your email and I sent you
the file you asked for. Can you confirm you received it?"
Not this.

PHRASE 2:
"Since this email might be used as evidence in a court of law..."

ANALYSIS:
This is the most damning phrase in the entire email.
Jean was anticipating legal proceedings BEFORE any investigation began.
She was already thinking about how this email would look in court.
Innocent people who have been hacked do not compose emails like this.
People who know they have done something wrong do.

PHRASE 3:
"Could you please just answer the question: Is your SSN 432-34-6432?"

ANALYSIS:
This is bizarre. As CFO, Jean has legitimate HR and payroll access
to employee SSNs through proper channels. She does not need to ask
Bob to confirm his own SSN via email.

Possible interpretations:
  a) She is trying to normalize SSN discussion in email to make
     the earlier exfiltration look routine
  b) She is trying to get Bob on record confirming his SSN
     as part of some narrative she is constructing
  c) She is deflecting and creating noise around the actual
     incident to confuse investigators
```

Any one of these interpretations suggests Jean was operating with awareness of legal risk and deliberately shaping the record. All three together point to consciousness of guilt.

---

## Violation 6: Google Alerts Monitoring Competitor Activity

**What was found:**
Multiple Google Alert emails appearing in Jean's inbox during July 17 to 20, 2008, with the subject line: "Google Alert - skin in the office"

**What this means:**

```
GOOGLE ALERTS:
  Jean had set up automated monitoring for specific keywords.
  The alerts were triggering during the same window as the
  document exfiltration.

  Timeline:
    July 17-20 --> Multiple Google Alerts arrive
    July 19    --> Jean opens m57biz.xls
    July 20    --> Jean emails file to external party

WHY THIS IS A RED FLAG:
  A CFO monitoring competitor activity via Google Alerts
  at the same time she is leaking internal documents
  raises the question: Was she feeding information to
  someone who was tracking their coverage?

  This does not prove additional wrongdoing on its own,
  but it warrants further investigation.
```

---

## Violation 7: No File-Level Encryption on m57biz.xls

**What was found:**
The Analysis Results > Encryption Suspected module flagged only 2 files on Jean's disk as potentially encrypted. m57biz.xls was not one of them.

**The standard:**

```
DOCUMENTS CONTAINING SSNs SHOULD HAVE:
  At minimum:
    [ ] Password protection on the file itself
    [x] m57biz.xls: NO PASSWORD (FAIL)

  Recommended:
    [ ] AES-256 file encryption
    [x] m57biz.xls: NOT ENCRYPTED (FAIL)

  For transmission:
    [ ] Encrypted email or secure file transfer
    [x] Jean used plain email attachment (FAIL)
```

---

## Violation 8: Personal Application Use on a Corporate Device

**What was found:**
AIM (a consumer messaging app) was actively installed and used on Jean's corporate laptop. The Web History shows 5,339 entries with AIM logins present. Web Form Autofill shows 80 entries, suggesting personal accounts and forms were filled on this machine.

USB Device Attached shows 14 entries, meaning multiple external devices were connected to Jean's laptop over time.

**Why it matters:**

```
PERSONAL APP USE + CORPORATE DEVICE + SENSITIVE DATA = RISK

Jean's laptop contained:
  - 9 employees' SSNs and salaries
  - 259 emails from a corporate account
  - 97 web bookmarks
  - 406 web cookies (tracking personal accounts)
  - 14 USB devices connected at various times

Mixing personal and professional activity on a device holding
Category 1 PII is a security policy violation regardless of
whether anything bad happened as a direct result.

In this case, something very bad did happen.
```

---

## Summary: Everything in One Table

| # | Violation | Category | Evidence | Severity |
|---|---|---|---|---|
| 1 | Unprotected SSN file on Desktop | Security | Filesystem artifact | CRITICAL |
| 2 | SSN data sent via unencrypted email | Legal / Policy | PST email + attachment | CRITICAL |
| 3 | File sent to unauthorized external party | Legal / Criminal | tuckgorge@gmail.com in CC | CRITICAL |
| 4 | AIM (unsanctioned app) used on corporate device | Policy / Shadow IT | Registry, Prefetch, Web History | HIGH |
| 5 | Legally evasive language in email | Obstruction indicator | PST email body text | HIGH |
| 6 | Google Alerts monitoring competitor activity | Suspicious behavior | Email inbox (Timeline view) | MEDIUM |
| 7 | No encryption on sensitive file | Security / Compliance | Encryption Suspected module | HIGH |
| 8 | Personal app use on corporate device | Policy | Web History, Run Programs, USB | MEDIUM |
