# Screenshots

This folder contains screenshots taken directly from Autopsy 4.22.1 during the investigation of the M57-Jean case.

---

## Screenshot Index

| File | What It Shows | Referenced In |
|---|---|---|
| autopsy_keyword_search_m57biz.png | Keyword search results for "m57biz" returning 20 hits. The m57biz.xls file is highlighted in the results list, with the Text tab showing the full spreadsheet contents including all employee SSNs and salaries. | docs/04_artifact_discovery.md |
| autopsy_timeline_email_sent.png | Timeline view set to Details mode, zoomed to July 17-21, 2008. The bottom panel shows the critical email sent on 2008-07-20 at 17:46:00 PDT from jean@m57.biz, with the email body visible in the preview pane. Jean's text referencing "evidence in a court of law" is readable. | docs/05_email_exfiltration.md |

---

## What to Look at in Each Screenshot

### autopsy_keyword_search_m57biz.png

```
THINGS TO NOTICE:
  Top panel:
    - "20 Results" shown in top right
    - m57biz.xls is highlighted (active selection) in Documents and Settings
    - Modified date: 2008-07-19
    - LNK file, Prefetch file, and NTUSER.DAT all visible in the results

  Bottom panel (Text tab):
    - Full content of m57biz.xls is rendered
    - You can see the company name, column headers including "SSN (for background check)"
    - Employee data visible including names, positions, and salaries

  Left panel (Data Sources):
    - Complete Autopsy artifact tree visible
    - Recent Documents (9), Run Programs (126), Web History (5339) all visible
```

### autopsy_timeline_email_sent.png

```
THINGS TO NOTICE:
  Top section:
    - Timeline chart showing event density July 17 to 21, 2008
    - Multiple Google Alert events visible as a cluster of activity
    - View mode set to "Details"

  Left panel:
    - Time Units slider zoomed to Minutes level
    - Date range: Jul 17, 2008 9:38:30 AM to Jul 21, 2008 1:30:45 AM

  Bottom left:
    - "1 Results" for the filtered timestamp
    - Event: 2008-07-20 17:46:00 to 17:46:01
    - Event type: Email Sent
    - Description: Sent from Jean User jean@m57.biz

  Bottom right (email preview):
    - From: Jean User <jean@m57.biz>
    - Date: 2008-07-20 17:46:00 PDT
    - Subject: RE: Hi Jean
    - Body: Includes the phrase "evidence in a court of law"
    - Question about SSN 432-34-6432 (Jean's own SSN)
```

---

## How to Replicate These Screenshots

If you want to reproduce this investigation yourself:

1. Download the disk images (links in docs/02_evidence_acquisition.md)
2. Load nps-2008-jean.E01 into Autopsy 4.22.1
3. Run all ingest modules
4. For the keyword search screenshot: type "m57biz" in the search bar, click the m57biz.xls result, click the Text tab in the bottom panel
5. For the timeline screenshot: go to Tools > Timeline, set View Mode to Details, zoom to Minutes, navigate to July 20, 2008, filter to Email Sent events
