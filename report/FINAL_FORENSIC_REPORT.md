# DIGITAL FORENSIC INVESTIGATION REPORT

```
=====================================================================
  CASE:     M57.Biz Corporate Data Exfiltration
  SUBJECT:  Jean Jones, Chief Financial Officer
  CASE NO:  M57-JEAN-2008
  STATUS:   COMPLETE
  CLASSIFICATION: CONFIDENTIAL - FOR LEGAL PROCEEDINGS
=====================================================================
```

| Field | Detail |
|---|---|
| Case Name | M57.Biz Corporate Data Exfiltration |
| Case Number | M57-JEAN-2008 |
| Report Date | (Investigation date) |
| Examiner | (Examiner name) |
| Evidence Image | nps-2008-jean.E01 and nps-2008-jean.E02 |
| Analysis Tool | Autopsy 4.22.1 (The Sleuth Kit) |
| OS on Image | Windows XP (NTFS, vol2) |

---

## Executive Summary

A forensic examination of the disk image recovered from the laptop of Jean Jones, Chief Financial Officer of M57.Biz, was conducted in connection with the unauthorized disclosure of a confidential employee spreadsheet. The spreadsheet, `m57biz.xls`, contained the names, positions, salaries, and Social Security Numbers of all nine M57.Biz employees. It was found posted on a competitor's website.

This examination confirms:

1. The file `m57biz.xls` was present on Jean's laptop desktop on July 19, 2008
2. Jean personally opened and accessed the file using Microsoft Excel
3. Jean transmitted the file via email on July 20, 2008 to at least one unauthorized external recipient
4. Jean used an unsanctioned consumer messaging application (AIM) during the same time window
5. Jean's own email language demonstrates awareness of potential legal proceedings

Jean's claim that she was hacked and had no knowledge of how the data left her laptop is not supported by the evidence.

**Recommendation: Refer to law enforcement and engage civil counsel immediately.**

---

## 1. Scope of Examination

The examination covered the following areas of the disk image:

| Area | What Was Examined |
|---|---|
| File system (vol2, NTFS) | All files and folders, metadata, timestamps |
| Windows Registry | NTUSER.DAT and system hives, application traces |
| Internet history | Browser history, cookies, AIM web logins |
| Email archive | Microsoft Outlook PST (259 emails parsed) |
| Prefetch files | Application execution records |
| LNK shortcut files | Recent document access records |
| Unallocated space | Deleted file fragments and recovery |
| Slack space | Sub-cluster data remnants |
| Timeline | Full event chronology, July 17 to 21, 2008 |

---

## 2. Evidence Items

| Item | Description | Verified |
|---|---|---|
| nps-2008-jean.E01 | EnCase disk image, Part 1 | Yes (per Digital Corpora published hashes) |
| nps-2008-jean.E02 | EnCase disk image, Part 2 | Yes (per Digital Corpora published hashes) |

Both files were loaded into Autopsy 4.22.1. The image mounted without errors. All ingest modules were run prior to analysis.

---

## 3. Key Findings

### Finding 1: The File Was Present on the Suspect's Laptop

```
File name:    m57biz.xls
Full path:    C:\Documents and Settings\jean\Desktop\m57biz.xls
Modified:     2008-07-19
Content:      Names, positions, salaries, and SSNs for 9 M57.Biz employees
Protection:   None (no password, no encryption)
```

The file was not buried. It was on Jean's Desktop, the most accessible location on a Windows system.

---

### Finding 2: Jean Personally Accessed the File

Two independent artifacts confirm Jean opened this file herself:

**LNK File:**
```
File:    m57biz.LNK
Path:    C:\Documents and Settings\jean\Recent\m57biz.LNK
Created: 2008-07-19
Meaning: Windows auto-created this shortcut when Jean opened m57biz.xls
         A remote attacker would not generate a local LNK file
```

**Prefetch File:**
```
File:    EXCEL.EXE-1C75F8D6.pf
Path:    C:\WINDOWS\Prefetch\EXCEL.EXE-1C75F8D6.pf
Updated: 2008-07-19
Content: Contains reference to \jean\locals~1\temp\m57biz.xls
Meaning: Excel was launched and opened m57biz.xls
```

These two artifacts together make it impossible to credibly argue that Jean had no involvement in accessing the file.

---

### Finding 3: The File Was Transmitted to an External, Unauthorized Party

```
Email recovered from Jean's Outlook PST archive:

FROM:      jean@m57.biz
TO:        bob@m57.biz
CC:        tuckgorge@gmail.com     <--- NOT AN M57.BIZ ADDRESS
DATE:      2008-07-20 17:46:00 PDT
SUBJECT:   RE: Hi Jean
ATTACHMENT: m57biz.xls
```

`tuckgorge@gmail.com` has no affiliation with M57.Biz. No legitimate business justification exists for an unknown external Gmail address to receive a document containing all employees' SSNs and salaries. This email is confirmed in both the PST archive and the Autopsy Timeline module.

---

### Finding 4: Unsanctioned Communication Application Was Active

```
Application:    AIM (AOL Instant Messenger)
Evidence from:  Run Programs artifact (deliberately launched)
                Registry (NTUSER.DAT links x.aim.com to m57biz.xls)
                Web History (AIM web logins confirmed)
Significance:   AIM does not retain logs. Any conversations about
                m57biz.xls that occurred over AIM are unrecoverable.
                The gap this creates is itself a forensic concern.
```

---

### Finding 5: Email Language Indicates Consciousness of Guilt

```
From Jean's sent email (2008-07-20 17:46:00):

"Since this email might be used as evidence in a court of law,
could you please just answer the question:
1. Is your SSN 432-34-6432?"

Significance:
  Jean was anticipating legal proceedings before any investigation began.
  This language was not accidental. She was crafting the email record.
  Innocent people who believe they were hacked do not write like this.
```

---

### Finding 6: Deleted File Fragments Recovered from Unallocated Space

```
Artifacts recovered:
  Unalloc_56142_40448_2907565568
  Unalloc_56142_4328603136_6097866240

Both contain:  \jean\locals~1\temp\m57biz.xls references

Meaning:
  Excel created temporary working copies of m57biz.xls.
  Those copies were deleted.
  Autopsy recovered them from unallocated disk space.
  This confirms active use of the file, not passive presence.
```

---

## 4. Event Timeline

| Date and Time (PDT) | Event | Artifact Source |
|---|---|---|
| July 17 to 20, 2008 (multiple) | Google Alert emails received | PST archive, Timeline |
| ~July 19, 2008 (estimated) | Email received requesting employee data | PST archive |
| July 19, 2008 | Jean opens m57biz.xls | LNK file and Prefetch |
| July 19, 2008 | Excel creates temp copies of m57biz.xls | Unallocated space |
| July 19 to 20, 2008 | AIM usage on device | Registry, Run Programs, Web History |
| **July 20, 2008, 17:46:00 PDT** | **Jean sends m57biz.xls to bob@m57.biz and tuckgorge@gmail.com** | **PST sent items, Timeline** |
| Unknown date after | m57biz.xls appears on competitor website | External report |

---

## 5. Conclusions

Based on the forensic evidence recovered from the disk image of Jean Jones's laptop, this examiner concludes:

**Conclusion 1:** Jean Jones had possession of m57biz.xls on her Desktop on July 19, 2008.

**Conclusion 2:** Jean Jones personally opened the file using Microsoft Excel, as proven independently by LNK and Prefetch artifacts.

**Conclusion 3:** Jean Jones transmitted m57biz.xls via email to an external, unauthorized Gmail address on July 20, 2008 at 17:46:00 PDT.

**Conclusion 4:** Jean Jones was using AOL Instant Messenger (an unsanctioned application) on her corporate laptop during the incident window, creating an unrecoverable communication gap.

**Conclusion 5:** Jean Jones demonstrated awareness of potential legal proceedings through her own email language, suggesting consciousness of guilt rather than innocent victimhood.

**Conclusion 6:** Jean Jones failed to apply any meaningful security controls to a document containing Category 1 PII (SSNs) for nine employees.

**Jean's claim that she was hacked and had no knowledge of how the data left her laptop is not supported by any artifact recovered from the evidence.** The pattern of LNK files, Prefetch records, the sent email with attachment, and her own communications are entirely consistent with deliberate action.

---

## 6. Recommendations

| Priority | Action | Rationale |
|---|---|---|
| Immediate | Preserve evidence with verified hashes | Prevent tampering, satisfy chain of custody |
| Immediate | Revoke Jean's access to all M57 systems | Prevent further damage or spoliation |
| Immediate | Engage legal counsel (computer crime + employment law) | Begin both tracks simultaneously |
| Immediate | Notify affected employees of SSN exposure | Legal obligation under state notification laws |
| Short-term | Refer to FBI Cyber Division (CFAA) | Criminal track, no cost to M57 |
| Short-term | Subpoena Google for tuckgorge@gmail.com | Identity and IP records of external recipient |
| Short-term | Subpoena competitor's website | Establish posting date, user, and method |
| Medium-term | File civil suit | Breach of fiduciary duty, DTSA, breach of NDA |
| Medium-term | Provide credit monitoring to employees | Remediation for the 9 affected individuals |

---

## 7. Examiner Certification

I certify that this report accurately reflects the findings of the forensic examination conducted on the evidence described herein. All findings were obtained using accepted forensic methodologies and the industry-standard Autopsy 4.22.1 platform. The evidence image was handled in read-only mode throughout the analysis.

```
Examiner Name:  ________________________________
Date:           ________________________________
Signature:      ________________________________
```

---

*This report was prepared as part of a digital forensics training exercise using the publicly available M57-Jean scenario from Digital Corpora (https://digitalcorpora.org). All findings pertain to a fictional training scenario.*
