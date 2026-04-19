# Artifact Summary: Quick Reference

Everything found on Jean's laptop, organized for fast reference.

---

## Primary File Artifacts

| Artifact | Full Path | Timestamp | What It Proves |
|---|---|---|---|
| m57biz.xls | C:\Documents and Settings\jean\Desktop\ | 2008-07-19 | The exfiltrated file existed on Jean's Desktop |
| m57biz.LNK | C:\Documents and Settings\jean\Recent\ | 2008-07-19 | Jean personally opened the file |
| EXCEL.EXE-1C75F8D6.pf | C:\WINDOWS\Prefetch\ | 2008-07-19 | Excel ran and opened m57biz.xls |
| NTUSER.DAT | C:\Documents and Settings\jean\ | 2008-07-19 | AIM linked to m57biz.xls in registry |

---

## Email Artifacts

| From | To | CC | Date/Time | Subject | Attachment | Significance |
|---|---|---|---|---|---|---|
| jean@m57.biz | bob@m57.biz | tuckgorge@gmail.com | 2008-07-20 17:46:00 PDT | RE: Hi Jean | m57biz.xls | KEY EVIDENCE: file sent to external party |

---

## Deleted and Recovered Artifacts

| Artifact | Recovery Location | Content | Significance |
|---|---|---|---|
| Unalloc_56142_40448_2907565568 | $Unalloc (unallocated space) | Reference to \jean\locals~1\temp\m57biz.xls | Deleted Excel temp copy |
| Unalloc_56142_4328603136_6097866240 | $Unalloc (unallocated space) | Reference to \jean\locals~1\temp\m57biz.xls | Deleted Excel temp copy |
| m57biz.xls-slack | Slack space | m57biz.xls data fragment | File left sub-cluster traces |

---

## Application Artifacts

| Application | Evidence Location | What It Shows |
|---|---|---|
| AIM (AOL Instant Messenger) | Run Programs (126 entries) | AIM was deliberately launched by Jean |
| AIM | Registry (NTUSER.DAT) | AIM domain linked to m57biz.xls |
| AIM | Web History (5,339 entries) | AIM web logins confirmed |
| Microsoft Excel | Prefetch (EXCEL.EXE-1C75F8D6.pf) | Excel opened m57biz.xls on July 19 |
| Microsoft Outlook | PST archive (259 emails) | Sent email with m57biz.xls confirmed |

---

## Data Artifacts Panel Totals (from Autopsy)

| Category | Count | Relevance to Case |
|---|---|---|
| Communication Accounts | 11 | AIM account traced here |
| E-Mail Messages | 259 | Sent email with m57biz.xls found here |
| Installed Programs | 40 | AIM installation confirmed |
| Metadata | 74 | Supporting file metadata |
| Operating System Information | 1 | System configuration |
| Recent Documents | 9 | m57biz.xls listed as recent document |
| Run Programs | 126 | AIM and Excel execution confirmed |
| Shell Bags | 42 | Folder navigation by Jean |
| USB Devices Attached | 14 | Multiple external devices connected |
| Web Bookmarks | 97 | General browsing habits |
| Web Cookies | 406 | Personal accounts used on device |
| Web Downloads | 3 | Files downloaded via browser |
| Web Form Autofill | 80 | Personal accounts and forms |
| Web History | 5,339 | AIM logins and general activity |
| Web Search | 238 | Search queries |

---

## Timeline of Key Events

```
JULY 17, 2008
  |---- Google Alert email arrives ("skin in the office")
  |---- Google Alert email arrives
  |---- Google Alert email arrives

JULY 18, 2008
  |---- Google Alert email arrives
  |---- Google Alert email arrives
  |---- Google Alert email arrives

JULY 19, 2008
  |---- Email received (purportedly from alison@m57.biz)
  |       requesting employee SSN data
  |
  |---- Jean opens m57biz.xls on her Desktop
  |       --> LNK file created: m57biz.LNK
  |       --> Prefetch updated: EXCEL.EXE-1C75F8D6.pf
  |       --> Temp copies created (later deleted)
  |
  |---- AIM usage on device (exact conversations unrecoverable)
  |---- Google Alert email arrives

JULY 20, 2008
  |---- Google Alert email arrives
  |---- AIM usage continues
  |
  |---- 17:46:00 PDT: Jean sends email
          FROM: jean@m57.biz
          TO:   bob@m57.biz
          CC:   tuckgorge@gmail.com
          ATTACHMENT: m57biz.xls
          BODY: references "evidence in a court of law"

UNKNOWN DATE AFTER JULY 20
  |---- m57biz.xls content appears on competitor's website
```

---

## Victims: PII Exposed

| Employee | SSN Exposed | Salary Exposed | Consented | Notified |
|---|---|---|---|---|
| Alison Smith | YES | YES | NO | Pending |
| Jean Jones | YES (her own) | YES | N/A (she did it) | N/A |
| Bob Blackman | YES | YES | NO | Pending |
| Carol Canfred | YES | YES | NO | Pending |
| Dave Daubert | YES | YES | NO | Pending |
| Emmy Arlington | YES | YES | NO | Pending |
| Gina Tangers | YES | YES | NO | Pending |
| Harris Jenkins | YES | YES | NO | Pending |
| Indy | YES | YES | NO | Pending |

**Total victims (excluding Jean): 8 employees**
**Total SSNs exposed to unauthorized party: 9**
**Total salaries exposed: 9**
