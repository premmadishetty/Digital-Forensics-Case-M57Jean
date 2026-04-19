# 04 - Artifact Discovery: Finding m57biz.xls Step by Step

This is the heart of the investigation. We go through every artifact in the order it was found, explaining what it means and why it matters. By the end of this document, Jean's claim that she was hacked falls completely apart.

---

## Step 1: The Keyword Search

**Action:** In Autopsy, type "m57biz" into the keyword search bar and run the search.

**Result:** 20 hits.

> See screenshot: `screenshots/autopsy_keyword_search_m57biz.png`

Here is the full results table as it appeared in Autopsy:

| File Name | Keyword Preview | Location | Modified |
|---|---|---|---|
| _REGISTRY_USER_NTUSER_S-1-5-21-... | ://x.aim.com/music <<m57biz.xls>> | System Volume Info | 2008-07-20 |
| EXCEL.EXE-1C75F8D6.pf | \jean\locals~1\temp\m57biz.xls device/harddiskvol | WINDOWS\Prefetch | 2008-07-19 |
| **m57biz.xls** | **<<m57biz.xls<<** | **Documents and Settings** | **2008-07-19** |
| m57biz.LNK | ://x.aim.com/music <<m57biz.xls>> | Documents and Settings | 2008-07-19 |
| NTUSER.DAT | ://x.aim.com/music <<m57biz.xls>> | Documents and Settings | 2008-07-19 |
| Recent Documents Artifact | \jean\desktop\<<m57biz.xls<< path id: 4014 | Documents and Settings | 2008-07-19 |
| m57biz.xls | <<m57biz.xls<< | Documents and Settings | 2008-07-19 |
| m57biz.xls-slack | <<m57biz.xls<<-slac | Documents and Settings | 2008-07-19 |
| Unalloc_56142_40448_2907565568 | \jean\locals~1\temp\m57biz.xls | $Unalloc | 0000-00-00 |
| Unalloc_56142_4328603136_... | \jean\locals~1\temp\m57biz.xls | $Unalloc | 0000-00-00 |
| Recent Documents Artifact | \jean\desktop\<<m57biz.xls<< path id: 4014 | Documents and Settings | 2008-07-19 |

Twenty hits. The file is everywhere on this disk. It is in the live filesystem, in the registry, in prefetch, in slack space, and in unallocated fragments from deleted temp copies. That is not what a passive hack looks like. That is what active use looks like.

---

## Step 2: The File Itself

**Full path:** `/img_nps-2008-jean.E01/vol_vol2/Documents and Settings/jean/Desktop/m57biz.xls`

The spreadsheet was sitting right on Jean's Desktop. Not buried in a folder. Not in a shared network location. On her personal Desktop, ready to open.

When we click through to the Text tab in Autopsy, this is what the file contains:

```
M57.biz company
Sheet1

Name            Position         Salary     SSN (for background check)
Alison Smith    President        $140,000   103-44-3134
Jean Jones      CFO              $120,000   432-34-6432

Programmers:
Bob Blackman    Apps 1           90,000     493-46-3329
Carol Canfred   Apps 2           110,000    894-33-4560
Dave Daubert    Q&A              67,000     331-95-1020
Emmy Arlington  Entry Level      57,000     404-98-4079

Marketing:
Gina Tangers    Creative 1       80,000     980-97-3311
Harris Jenkins  G & C            105,000    887-33-5532

BizDev:
Indy            Counterching     240,000    123-45-6789
```

Nine employees. Nine SSNs. Completely unprotected, no password, no encryption, sitting on a Desktop.

---

## Step 3: The LNK File (Proof She Opened It)

**File found:** `m57biz.LNK`
**Full path:** `C:\Documents and Settings\jean\Recent\m57biz.LNK`
**Modified date:** 2008-07-19

Windows XP automatically creates a shortcut file (`.LNK`) in the `Recent` folder every time a user opens a document. This is not optional. It is built into how Windows tracks recently accessed files.

The presence of `m57biz.LNK` tells us:
- Jean opened `m57biz.xls` herself
- She did this on July 19, 2008
- A remote attacker exfiltrating data would not generate a local LNK file on Jean's machine

```
LNK FILE = Windows says: "A user sitting at this computer
           opened this file on this date."

Jean's LNK file = Jean opened m57biz.xls on July 19, 2008.
                  Full stop.
```

This single artifact directly contradicts her claim that she was hacked.

---

## Step 4: The Prefetch File (Proof Excel Ran on the File)

**File found:** `EXCEL.EXE-1C75F8D6.pf`
**Full path:** `C:\WINDOWS\Prefetch\EXCEL.EXE-1C75F8D6.pf`
**Modified date:** 2008-07-19
**Content preview:** contains `\jean\locals~1\temp\m57biz.xls`

Windows Prefetch files are created the first time an application launches and updated on every subsequent run. The file stores references to files that were loaded during execution.

The fact that this Prefetch entry contains a reference to `m57biz.xls` in Jean's Temp directory tells us:
- Microsoft Excel was launched on Jean's laptop
- Excel opened `m57biz.xls` (a temp working copy was created in `\locals~1\temp\`)
- This happened on July 19, 2008

```
PREFETCH FILE TELLS US:
  Application:  Microsoft Excel
  File Opened:  m57biz.xls
  Temp Path:    C:\Documents and Settings\jean\Local Settings\Temp\m57biz.xls
  Date:         July 19, 2008
```

---

## Step 5: Registry Entry (AIM Connected to the File)

**File:** `NTUSER.DAT` and `_REGISTRY_USER_NTUSER_S-1-5-21-484763869-796845957-839522115-1004`
**Content preview:** `://x.aim.com/music <<m57biz.xls>>`

Jean's registry contains a reference that links AIM (AOL Instant Messenger) to `m57biz.xls`. The domain `x.aim.com` appears in the same context as the file name.

This is significant for two reasons:
1. AIM was an unsanctioned, consumer-grade messaging app running on a corporate device
2. The fact that AIM's fingerprint appears in the same registry entry as `m57biz.xls` suggests the file may have been accessed or referenced through AIM

We cannot recover the actual AIM messages from the disk image alone. That is exactly the problem. AIM did not log or archive conversations locally in a recoverable way. Any discussion Jean had about this file over AIM is gone.

---

## Step 6: Unallocated Space (Deleted File Fragments Recovered)

**Files found:**
- `Unalloc_56142_40448_2907565568`
- `Unalloc_56142_4328603136_6097866240`

**Both contain:** references to `\jean\locals~1\temp\m57biz.xls`

When Excel opens a spreadsheet, it creates a temporary working copy in the Temp directory. When Excel closes, those temp files get deleted. But deleted does not mean gone. When Windows deletes a file, it just marks the space as available. The data stays on disk until something else overwrites it.

Autopsy recovered these fragments from unallocated disk space, which means:
- Temp copies of m57biz.xls existed (confirming active use)
- Those copies were deleted at some point
- The data persisted in unallocated space and was recovered

```
DELETED FILE RECOVERY LOGIC:

"Deleted" on Windows XP:
  [FILE EXISTS] --> user/app deletes --> [MARKED AS AVAILABLE]
                                                |
                                                v
                                    Data still physically on disk
                                    until overwritten
                                                |
                                                v
                                    Autopsy scans unallocated space
                                    and recovers the data fragments
```

---

## Step 7: Slack Space Fragment

**File:** `m57biz.xls-slack`

Slack space is the leftover area between the end of a file's actual data and the end of the last disk cluster allocated to it. When a file does not fill its last cluster completely, that leftover space may contain fragments of previously deleted data.

The presence of `m57biz.xls-slack` as a recoverable artifact means the spreadsheet left traces even at the sub-cluster level on Jean's disk. This adds to the overall picture of a file that was actively used, not just passively sitting there from a remote compromise.

---

## Step 8: The Sent Email (The Key Piece of Evidence)

This is where everything comes together.

Under `Data Artifacts > E-Mail Messages > Default (259)`, we found the following sent email:

```
FROM:      Jean User <jean@m57.biz>
TO:        bob@m57.biz
CC:        tuckgorge@gmail.com       <--- EXTERNAL, UNKNOWN RECIPIENT
DATE:      2008-07-20 17:46:00 PDT
SUBJECT:   RE: Hi Jean
ATTACHMENT: m57biz.xls
```

The full email body from Jean reads:

> "Jean, it is very difficult for me to tell the difference between what I'm
> sending to you and what you are sending back to me.
>
> Since this email might be used as evidence in a court of law, could you
> please just answer the question:
>
> 1. Is your SSN 432-34-6432?"

This email is the clearest single artifact in the case. More on the language analysis in the Wrongdoing section. For now, the forensic facts:

- Jean sent `m57biz.xls` as an email attachment
- She sent it to an internal address (bob@m57.biz) and an external Gmail address
- The Gmail address has no M57.Biz affiliation
- The timestamp is confirmed by both the PST archive and the Timeline module

> See screenshot: `screenshots/autopsy_timeline_email_sent.png`

---

## The Complete Evidence Chain

Here is the full picture in one view:

```
ARTIFACT              DATE          WHAT IT PROVES
------------------------------------------------------------
m57biz.xls (file)     2008-07-19    File existed on Jean's Desktop
m57biz.LNK            2008-07-19    Jean opened the file personally
EXCEL.EXE prefetch    2008-07-19    Excel ran on m57biz.xls
NTUSER.DAT registry   2008-07-19    AIM linked to m57biz.xls
Unalloc fragments     (recovered)   Temp copies created then deleted
m57biz.xls-slack      (recovered)   File left sub-cluster traces
Sent email (PST)      2008-07-20    Jean emailed file to external party
tuckgorge@gmail.com   2008-07-20    Unknown external recipient confirmed
------------------------------------------------------------

SEQUENCE:
  July 19 --> Jean opens m57biz.xls in Excel
  July 19 --> AIM usage occurs near the file
  July 20 --> Jean emails file to internal AND external recipient
  Unknown --> File appears on competitor website

Jean's claim: "I was hacked."
The evidence: She opened it, she emailed it, we have it all.
```
