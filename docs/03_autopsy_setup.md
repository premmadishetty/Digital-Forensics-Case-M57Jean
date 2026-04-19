# 03 - Autopsy Tool Setup and Investigation Approach

## The Tool: Autopsy 4.22.1

Autopsy is the industry-standard open-source digital forensics platform built on The Sleuth Kit. It is free, widely used in law enforcement and academia, and produces court-admissible results when used correctly. This is what we used for the entire M57-Jean investigation.

| Property | Detail |
|---|---|
| Tool Name | Autopsy 4.22.1 |
| Built On | The Sleuth Kit |
| Platform | Windows 10 |
| Developer | Basis Technology |
| Download | https://www.autopsy.com/download/ |
| License | Open Source (Apache / LGPL) |
| Cost | Free |

---

## Autopsy Features Used in This Investigation

Not all of Autopsy's features were equally important here. This table shows what we used and how valuable it turned out to be.

| Feature | Where to Find It | What We Used It For | Value in This Case |
|---|---|---|---|
| Keyword Search | Top-right search bar | Searching "m57biz" across the entire image | Critical - 20 hits |
| Timeline | Tools menu | Reconstructing Jean's actions chronologically | Critical |
| Email Parser | Data Artifacts > E-Mail Messages | Reading Jean's Outlook inbox and sent mail | Critical |
| Recent Documents | Data Artifacts > Recent Documents | Confirming Jean opened the file | Very High |
| Run Programs | Data Artifacts > Run Programs | Confirming AIM and Excel were executed | High |
| Shell Bags | Data Artifacts > Shell Bags | Confirming folder navigation | High |
| Prefetch | Data Artifacts > Recent Activity | Confirming Excel ran on m57biz.xls | High |
| Web History | Data Artifacts > Web History | Confirming AIM web logins | Medium |
| Web Bookmarks | Data Artifacts > Web Bookmarks | General browsing behavior | Low |
| Encryption Suspected | Analysis Results | Flagging unusual files | Low |

---

## How the Keyword Search Works (and Why It Matters)

The keyword search in Autopsy does a full-text index of the entire disk image. When we searched for "m57biz", it did not just look for files named m57biz. It looked inside every file, registry hive, email, prefetch entry, and unallocated sector for that string.

That is why we got 20 hits from a single search term. Here is a breakdown of where those hits came from:

```
KEYWORD SEARCH RESULTS: "m57biz"
Total Results: 20

By Location:
  Documents and Settings (Jean's profile)  ....  12 hits
  WINDOWS\Prefetch                         ....   2 hits
  System Volume Information                ....   1 hit
  $Unalloc (deleted/unallocated space)     ....   3 hits
  $CarvedFiles                             ....   1 hit
  Other                                    ....   1 hit

By Artifact Type:
  Actual file (m57biz.xls)                 ....   2 hits
  LNK shortcut (m57biz.LNK)               ....   1 hit
  Prefetch entry                           ....   1 hit
  Registry references (NTUSER.DAT)         ....   2 hits
  Recent Documents artifact               ....   2 hits
  Slack space                              ....   1 hit
  Unallocated fragments                    ....   2 hits
  Email artifact                           ....   1 hit
  Other                                    ....   8 hits
```

---

## Timeline Feature: How It Was Used

The Timeline module in Autopsy aggregates events from across the entire disk image and plots them on a time axis. You can zoom from years down to individual minutes. For this case, we zoomed to the window of July 17 to 21, 2008, and switched to Details view to see individual events.

```
TIMELINE VIEW SETTINGS USED
  Display Times In: Local Time Zone
  View Mode:        Details
  Zoom Level:       Minutes
  Date Range:       July 17, 2008 to July 21, 2008
  Filter Applied:   Email Sent events
  Results Found:    269 email events in window
  Key Event:        2008-07-20 17:46:00 PDT (Jean sends the file)
```

The timeline confirmed that the email sending event was not isolated. It was preceded by document access events on July 19 and surrounded by a pattern of Google Alert emails that suggest Jean was monitoring external activity throughout this window.

---

## Investigation Workflow: The Full Process

Here is the exact sequence we followed, from loading the image to building the case:

```
START
  |
  v
Load nps-2008-jean.E01 into Autopsy
  |
  v
Run all ingest modules (allow 10-20 min)
  |
  v
Keyword search: "m57biz"
  |                   20 hits returned
  v
Locate m57biz.xls in Documents and Settings/jean/Desktop
  |                   File confirmed present
  v
Check Recent Documents artifact
  |                   m57biz.xls listed (Jean accessed it)
  v
Find m57biz.LNK in Recent/ folder
  |                   Windows auto-created shortcut proves she opened it
  v
Check Prefetch: EXCEL.EXE-1C75F8D6.pf
  |                   References m57biz.xls in temp path
  v
Check Registry (NTUSER.DAT)
  |                   Links AIM (x.aim.com) to m57biz.xls
  v
Open Email Parser results (259 total emails)
  |                   Find sent email dated 2008-07-20 17:46:00
  v
Confirm recipients: bob@m57.biz AND tuckgorge@gmail.com
  |                   External recipient identified
  v
Open Timeline, filter to July 17-21 window
  |                   Confirms sequence of events, Google Alerts visible
  v
Review AIM artifacts in Run Programs and Web History
  |                   AIM confirmed as active application
  v
Check unallocated space for deleted fragments
  |                   Two temp copies of m57biz.xls recovered
  v
Document all findings and generate report
  |
  v
END
```

---

## Autopsy Data Artifacts Panel: What We Saw

Here is the left-panel breakdown after ingest completed:

```
Data Sources
+-- nps-2008-jean.E01_1 Host
    +-- nps-2008-jean.E01
        +-- vol1 (Unallocated: 0-62)
        +-- vol2 (NTFS/exFAT 0x07: 63-20948759)
        |   +-- $OrphanFiles (0)
        |   +-- $CarvedFiles (1)
        |   +-- $Extend (5)
        |   +-- $Unalloc (8)
        |   +-- Documents and Settings (9)
        |   +-- Program Files (26)
        |   +-- RECYCLER (3)
        |   +-- System Volume Information (5)
        |   +-- WINDOWS (140)
        +-- vol3 (Unallocated: 20948760-20971519)

Views
+-- File Views
+-- Data Artifacts
    +-- Communication Accounts (11)
    +-- E-Mail Messages (259)
    |   +-- Default [Default] (259)
    +-- Installed Programs (40)
    +-- Metadata (74)
    +-- Operating System Information (1)
    +-- Recent Documents (9)        <-- m57biz.xls found here
    +-- Run Programs (126)          <-- AIM confirmed here
    +-- Shell Bags (42)
    +-- USB Device Attached (14)
    +-- Web Bookmarks (97)
    +-- Web Cookies (406)
    +-- Web Downloads (3)
    +-- Web Form Autofill (80)
    +-- Web History (5,339)         <-- AIM web logins confirmed
    +-- Web Search (238)
+-- Analysis Results
    +-- Encryption Suspected (2)
    +-- EXIF Metadata (86)
```
