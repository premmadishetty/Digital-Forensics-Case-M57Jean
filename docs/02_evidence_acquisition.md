# 02 - Evidence Acquisition

## The Disk Image

The evidence is a multi-volume Expert Witness Format (EnCase E01) disk image of Jean Jones's laptop hard drive, captured in 2008. You need both files. They work together as a single logical drive and Autopsy handles the pairing automatically once you point it at the E01 file.

| Property | Value |
|---|---|
| Image Name | nps-2008-jean.E01 and nps-2008-jean.E02 |
| Format | EnCase Expert Witness Format (multi-volume E01) |
| Operating System | Windows XP (NTFS) |
| Source | Digital Corpora / AWS Open Data Program |
| Hash Verification | Available at digitalcorpora.org |

---

## Download Links (Official Source - Digital Corpora)

| File | Direct Download |
|---|---|
| nps-2008-jean.E01 | https://downloads.digitalcorpora.org/corpora/drives/nps-2008-m57-jean/nps-2008-jean.E01 |
| nps-2008-jean.E02 | https://downloads.digitalcorpora.org/corpora/drives/nps-2008-m57-jean/nps-2008-jean.E02 |

Put both files in the same folder before loading into Autopsy. Do not rename them.

---

## Disk Partition Structure

Here is how the disk looks once loaded into Autopsy:

```
nps-2008-jean.E01_1 Host
|
+-- nps-2008-jean.E01
    |
    +-- vol1  (Unallocated: sectors 0 to 62)
    |
    +-- vol2  (NTFS / exFAT 0x07: sectors 63 to 20948759)   <-- PRIMARY VOLUME
    |   |
    |   +-- $OrphanFiles        (0 items)
    |   +-- $CarvedFiles        (1 item)
    |   +-- $Extend             (5 items)
    |   +-- $Unalloc            (8 items)   <-- deleted file fragments live here
    |   +-- Documents and Settings  (9 items)   <-- Jean's user profile
    |   +-- Program Files       (26 items)
    |   +-- RECYCLER            (3 items)
    |   |   +-- S-1-5-21-484763869-...  (5 items)
    |   +-- System Volume Information  (5 items)
    |   +-- WINDOWS             (140 items)
    |
    +-- vol3  (Unallocated: sectors 20948760 to 20971519)
```

The vast majority of our evidence comes from **vol2**, specifically from Jean's user profile under `Documents and Settings`.

---

## Chain of Custody

In a real investigation, every step of evidence handling needs to be documented. Here is what proper chain of custody looks like for a case like this:

```
CHAIN OF CUSTODY CHECKLIST
--------------------------------------------------
Step 1: Seizure
  [ ] Device tagged with evidence number
  [ ] Make, model, serial number recorded
  [ ] Photos taken of device in situ
  [ ] Date and time of seizure recorded
  [ ] Seized by (name + badge/ID)
  [ ] Witnessed by (name)

Step 2: Acquisition
  [ ] Write blocker used (hardware or software)
  [ ] Acquisition tool and version noted
  [ ] Hash generated BEFORE imaging (MD5/SHA-256)
  [ ] Hash generated AFTER imaging
  [ ] Both hashes match (image verified)

Step 3: Storage
  [ ] Image stored on forensic workstation
  [ ] Backup copy created and stored separately
  [ ] Access log created

Step 4: Analysis
  [ ] Image opened READ-ONLY
  [ ] Every analyst who accesses image is logged
  [ ] All tools and versions documented
--------------------------------------------------
```

For this training exercise, the Digital Corpora image is pre-packaged and the hash values are published on their website. We verified the image mounted cleanly in Autopsy 4.22.1 with no errors.

---

## How to Load the Image in Autopsy

```
Step 1: Open Autopsy 4.22.1

Step 2: Click "New Case"
        - Case name: M57-Jean-Investigation
        - Base directory: choose your working folder
        - Case number: M57-JEAN-2008

Step 3: Add Investigator info (optional but good practice)

Step 4: Click "Add Data Source"
        - Select: "Disk Image or VM File"
        - Browse to nps-2008-jean.E01
        - Autopsy will auto-detect nps-2008-jean.E02

Step 5: Select Ingest Modules (enable ALL of these):
        [x] Recent Activity
        [x] Hash Lookup
        [x] File Type Identification
        [x] Keyword Search
        [x] Email Parser
        [x] Extension Mismatch Detector
        [x] Embedded File Extractor
        [x] EXIF Parser
        [x] Encryption Suspected

Step 6: Click Finish
        Wait 10 to 20 minutes for ingest to complete.
        You will see a progress bar in the bottom right.
```

---

## Ingest Module Results Summary

Once ingest completes, here is roughly what you will see under Data Artifacts:

| Artifact Category | Count |
|---|---|
| Communication Accounts | 11 |
| E-Mail Messages | 259 |
| Installed Programs | 40 |
| Metadata | 74 |
| Operating System Information | 1 |
| Recent Documents | 9 |
| Run Programs | 126 |
| Shell Bags | 42 |
| USB Devices Attached | 14 |
| Web Bookmarks | 97 |
| Web Cookies | 406 |
| Web Downloads | 3 |
| Web Form Autofill | 80 |
| Web History | 5,339 |
| Web Search | 238 |
