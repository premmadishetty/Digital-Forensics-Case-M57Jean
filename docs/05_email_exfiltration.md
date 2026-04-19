# 05 - Email Exfiltration: Who Jean Sent It To

## The Email That Breaks the Case

On July 20, 2008, at exactly 17:46:00 PDT, Jean Jones hit send.

Here is the full email as recovered from Jean's Outlook PST archive:

```
+---------------------------------------------------------------------+
|  FROM:     Jean User <jean@m57.biz>                                 |
|  TO:       bob@m57.biz                                              |
|  CC:       tuckgorge@gmail.com                                      |
|  DATE:     2008-07-20 17:46:00 PDT                                  |
|  SUBJECT:  RE: Hi Jean                                              |
|  ATTACH:   m57biz.xls                                               |
+---------------------------------------------------------------------+
|                                                                     |
|  "Jean, it is very difficult for me to tell the difference between  |
|  what I'm sending to you and what you are sending back to me.       |
|                                                                     |
|  Since this email might be used as evidence in a court of law,      |
|  could you please just answer the question:                         |
|                                                                     |
|  1. Is your SSN 432-34-6432?"                                       |
|                                                                     |
+---------------------------------------------------------------------+
```

> See screenshot: `screenshots/autopsy_timeline_email_sent.png`

---

## Who Received the File

| Recipient | Type | Domain | Affiliation | Risk Level |
|---|---|---|---|---|
| bob@m57.biz | TO (primary) | M57.Biz (internal) | Company programmer | Internal |
| tuckgorge@gmail.com | CC (copy) | Gmail (external) | **No M57 affiliation** | **CRITICAL** |

The internal recipient (Bob) being in the TO field while the unknown external address is CC'd is actually a classic social engineering maneuver. It makes the email look like an internal conversation. The external party is quietly along for the ride.

---

## Who Is tuckgorge@gmail.com?

That is the question that needs a subpoena to fully answer. From the disk image alone, we know:

```
WHAT WE KNOW:
  - The address exists and received Jean's email with m57biz.xls attached
  - The address is not associated with any M57.Biz employee
  - The address has a Gmail domain (consumer email, no corporate ties)
  - The spreadsheet content ended up on a competitor's website after this email was sent

WHAT WE DON'T KNOW (yet):
  - The real name behind the account
  - The IP addresses used to access the account
  - Whether this person has any connection to the competitor

HOW TO FIND OUT:
  - Subpoena Google for account registration details
  - Subpoena Google for IP login records
  - Cross-reference with the competitor's website hosting and posting metadata
```

The name "tuckgorge" has no obvious M57 connection. Given that the spreadsheet appeared on a competitor's site shortly after this email was sent, the most reasonable inference is that `tuckgorge@gmail.com` is either a competitor employee or someone acting on their behalf.

---

## The Email Thread: What Was Going On

The email Jean sent was a reply in an existing thread. The original email in the thread purports to be from `alison@m57.biz` requesting employee information. Alison Smith says she never sent that email.

Here are the two competing explanations:

```
THEORY A: Jean Was Phished
+----------------------------------------------+
|  Someone spoofed alison@m57.biz              |
|  and tricked Jean into sending the file      |
+----------------------------------------------+
Supporting: Jean could have been deceived
Contradicted by:
  - tuckgorge@gmail.com was visible in the reply-to field
    Jean would have seen this address before hitting send
  - Jean is the CFO. Sending all employee SSNs based on
    one unverified email request is gross negligence at minimum
  - Jean's email language (referencing courts of law) is not
    the language of a confused victim. It is the language of
    someone who knows exactly what they did.
  - Jean never reported the suspicious request to IT or Alison
  - Jean never called Alison to verify the request

THEORY B: Jean Did It Deliberately
+----------------------------------------------+
|  Jean intentionally sent m57biz.xls          |
|  to an external contact via CC on a          |
|  thread that gave her plausible deniability  |
+----------------------------------------------+
Supporting:
  - LNK file proves she opened the file herself
  - AIM usage around the same time (unsanctioned channel)
  - She included tuckgorge@gmail.com as a CC (not an accident)
  - Her legal-aware email language shows premeditation
  - She made no attempt to alert anyone about the request
  - The file ended up on a competitor's site

VERDICT: Theory B is more consistent with the totality of evidence.
```

---

## Timeline of the Email Events

> See screenshot: `screenshots/autopsy_timeline_email_sent.png`

The Autopsy Timeline module shows 269 email events in the July 17 to 21 window. Here are the key moments:

```
DATE / TIME (PDT)         EVENT
----------------------------------------------------------
July 17-20 (multiple)     Google Alert emails received
                          "Google Alert - skin in the office"

~July 19 (estimated)      Email received purportedly from
                          alison@m57.biz requesting employee data

July 19, daytime          Jean opens m57biz.xls on her Desktop
                          (LNK file created, Prefetch updated)

July 20, 17:46:00         Jean sends reply:
                          - TO: bob@m57.biz
                          - CC: tuckgorge@gmail.com
                          - Attachment: m57biz.xls

Unknown date after        m57biz.xls appears on competitor website
----------------------------------------------------------
```

---

## What the Sent Email Proves

```
ELEMENT                    PROVEN?    HOW
-------------------------------------------------------------
Jean had the file            YES      File on her Desktop (filesystem)
Jean opened the file         YES      LNK file + Prefetch
Jean composed an email       YES      PST archive, Autopsy Email Parser
Jean attached m57biz.xls     YES      PST attachment record
Jean sent to external addr   YES      tuckgorge@gmail.com in CC field
Jean was aware of legal risk YES      "evidence in a court of law" language
-------------------------------------------------------------
```

---

## PII Exposed in This Exfiltration

Every person on this list had their personal data sent to an unknown external Gmail address:

| Employee | Data Exposed |
|---|---|
| Alison Smith | Full name, job title, salary, SSN |
| Jean Jones | Full name, job title, salary, SSN (her own data too) |
| Bob Blackman | Full name, job title, salary, SSN |
| Carol Canfred | Full name, job title, salary, SSN |
| Dave Daubert | Full name, job title, salary, SSN |
| Emmy Arlington | Full name, job title, salary, SSN |
| Gina Tangers | Full name, job title, salary, SSN |
| Harris Jenkins | Full name, job title, salary, SSN |
| Indy | Full name, job title, salary, SSN |

Nine people. None of them gave consent. None of them were notified. Their Social Security Numbers went to a Gmail address with zero corporate accountability or security controls.
