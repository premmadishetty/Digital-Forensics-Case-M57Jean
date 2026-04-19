# M57-Jean Digital Forensics Case

**A full investigation walkthrough of the M57-Jean corporate data exfiltration scenario**

![Case Status](https://img.shields.io/badge/Case%20Status-SOLVED-red)
![Tool](https://img.shields.io/badge/Tool-Autopsy%204.22.1-blue)
![Platform](https://img.shields.io/badge/Platform-Windows%2010-lightgrey)
![Evidence](https://img.shields.io/badge/Evidence-EnCase%20E01-orange)
![PII Victims](https://img.shields.io/badge/PII%20Victims-9%20Employees-critical)

> **Educational Use Only.** This repo documents analysis of the M57-Jean forensic training scenario, a publicly available dataset created by Dr. Simson Garfinkel and hosted by [Digital Corpora](https://digitalcorpora.org/corpora/scenarios/m57-jean/). All persons and events are fictional.

---

## What Happened (The Short Version)

Jean Jones was the CFO of a small startup called M57.Biz. A spreadsheet containing every employee's name, salary, job title, and Social Security Number ended up posted on a competitor's website. Jean claimed she had no idea how it got there and that she must have been hacked. She was not hacked. This repo walks through exactly how we proved it, artifact by artifact.

```
+------------------+       +--------------------+       +-----------------------+
|   m57biz.xls     |       |  Jean opens file   |       |  Jean emails it out   |
|  (on her Desktop)| ----> |  July 19, 2008     | ----> |  July 20, 17:46 PDT   |
|  9 employees     |       |  (LNK file proves) |       |  to tuckgorge@        |
|  SSNs + salaries |       |  (Prefetch proves) |       |  gmail.com (EXTERNAL) |
+------------------+       +--------------------+       +-----------------------+
                                                                   |
                                                                   v
                                                      +------------------------+
                                                      |  File appears on       |
                                                      |  competitor's website  |
                                                      +------------------------+
```

---

## Repository Structure

```
m57-jean-forensics/
|
+-- README.md                        (this file)
|
+-- docs/
|   +-- 01_case_background.md        (who, what, where, why)
|   +-- 02_evidence_acquisition.md   (disk images + download links)
|   +-- 03_autopsy_setup.md          (tool setup + features used)
|   +-- 04_artifact_discovery.md     (step-by-step finding the file)
|   +-- 05_email_exfiltration.md     (who she sent it to + full analysis)
|   +-- 06_wrongdoing_analysis.md    (every violation documented)
|   +-- 07_legal_assessment.md       (legal routes + recommendations)
|
+-- report/
|   +-- FINAL_FORENSIC_REPORT.md     (formal investigator report)
|
+-- evidence/
|   +-- artifact_summary.md          (quick-reference artifact table)
|
+-- screenshots/
    +-- autopsy_keyword_search_m57biz.png    (Autopsy keyword results)
    +-- autopsy_timeline_email_sent.png      (Timeline showing sent email)
    +-- README.md                            (screenshot index)
```

---

## Case at a Glance

| Field | Detail |
|---|---|
| Case Name | M57-Jean Corporate Data Exfiltration |
| Subject | Jean Jones, CFO, M57.Biz |
| Incident Dates | July 19 to 20, 2008 |
| File at Center | m57biz.xls (employee SSNs and salaries) |
| Number of Victims | 9 employees |
| Disk Image | nps-2008-jean.E01 and nps-2008-jean.E02 |
| OS on Image | Windows XP (NTFS) |
| Analysis Tool | Autopsy 4.22.1 |
| Verdict | Deliberate exfiltration, strongly supported by evidence |

---

## Evidence Strength Dashboard

```
ARTIFACT                          FOUND?   STRENGTH
------------------------------------------------------
m57biz.xls on Desktop              YES    [##########] Critical
LNK file (proves she opened it)    YES    [##########] Critical
Prefetch (Excel ran on the file)   YES    [#########-] Very Strong
Sent email with attachment         YES    [##########] Critical
External recipient confirmed       YES    [##########] Critical
AIM usage during incident window   YES    [#######---] Strong
Registry links AIM to the file     YES    [#######---] Strong
Deleted temp copies recovered      YES    [######----] Strong
Evasive, legal-aware language      YES    [######----] Strong
Google Alert activity              YES    [####------] Moderate
------------------------------------------------------
OVERALL CASE STRENGTH                     [#########-] VERY STRONG
```

---

## Navigate the Case

| Step | Document | What You Will Find |
|---|---|---|
| 1 | [Case Background](docs/01_case_background.md) | Company overview, all parties, the file contents |
| 2 | [Evidence Acquisition](docs/02_evidence_acquisition.md) | Download links, disk structure, chain of custody |
| 3 | [Autopsy Setup](docs/03_autopsy_setup.md) | How to replicate this investigation yourself |
| 4 | [Artifact Discovery](docs/04_artifact_discovery.md) | Finding the file piece by piece |
| 5 | [Email Exfiltration](docs/05_email_exfiltration.md) | Who received it and what the email said |
| 6 | [Wrongdoing Analysis](docs/06_wrongdoing_analysis.md) | Every violation documented |
| 7 | [Legal Assessment](docs/07_legal_assessment.md) | Criminal and civil routes available |
| -- | [Final Report](report/FINAL_FORENSIC_REPORT.md) | Formal investigator report |

---

## Screenshots from This Investigation

### Screenshot 1: Keyword Search Results for "m57biz" in Autopsy

![Autopsy Keyword Search](screenshots/autopsy_keyword_search_m57biz.png)

The keyword search returned 20 hits across registry entries, prefetch files, the actual Excel file, LNK shortcuts, slack space, and unallocated fragments. Every single one ties directly back to Jean and the spreadsheet.

### Screenshot 2: Timeline View Pinpointing the Sent Email

![Autopsy Timeline](screenshots/autopsy_timeline_email_sent.png)

Autopsy's Timeline module locks down the exact moment Jean sent the email: **July 20, 2008 at 17:46:00 PDT**. Notice the email body visible in the preview panel. Jean references court admissibility in her own message. That tells you a lot about her state of mind.

---

## Source and Credit

This scenario was created by **Dr. Simson Garfinkel** (Naval Postgraduate School) as a standardized forensic training corpus.

- Official case page: https://digitalcorpora.org/corpora/scenarios/m57-jean/
- Research paper: Garfinkel, Farrell, Roussev and Dinolt, *Bringing Science to Digital Forensics with Standardized Forensic Corpora*, DFRWS 2009
- Hosted by Digital Corpora under the AWS Open Data Sponsorship Program
