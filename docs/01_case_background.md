# 01 - Case Background

## The Company: M57.Biz

M57.Biz is a fictional hip web startup building a body art catalog. The company runs as a fully decentralized virtual corporation. Employees work from home or public internet locations and rely almost entirely on email to share documents and collaborate. No central office. No IT department. No formal security policy to speak of. The company was only a few weeks old when the incident happened.

That context matters. A small, fast-moving startup with no security infrastructure and executives emailing sensitive files around is exactly the kind of environment where something like this can happen, and exactly the kind of environment where it can go undetected for a while.

---

## The Incident

A confidential Excel spreadsheet containing the names, job titles, salaries, and Social Security Numbers of all M57.Biz employees turned up in the comments section of a competitor's website. This spreadsheet was not supposed to leave the company. It contained PII that could be used for identity theft and gave a competitor a full picture of M57's compensation structure.

The file had only existed on one person's laptop: Jean Jones, the CFO.

---

## The People Involved

| Name | Role | Email | Status in Case |
|---|---|---|---|
| Jean Jones | CFO (Chief Financial Officer) | jean@m57.biz | PRIMARY SUSPECT |
| Alison Smith | President / CEO | alison@m57.biz | Denies requesting the file |
| Bob Blackman | Programmer, Apps 1 | bob@m57.biz | Received Jean's email |
| tuckgorge@gmail.com | Unknown external party | Gmail (no M57 affiliation) | Received the leaked file |
| All other employees | Staff | various @m57.biz | DATA VICTIMS (SSN + salary exposed) |

---

## Jean's Defense

Jean made three claims when confronted:

```
CLAIM 1: "I have no idea how the data left my laptop."
CLAIM 2: "I must have been hacked."
CLAIM 3: "Alison Smith explicitly asked me to send this information."
```

Alison Smith denied all of it. She said she never asked for the file and never received it.

Both of them cannot be telling the truth. The forensic evidence resolves this conflict clearly.

---

## The File at the Center of Everything: m57biz.xls

This spreadsheet is what the entire case revolves around. Here is what it contained:

| Employee | Position | Department | Salary | SSN |
|---|---|---|---|---|
| Alison Smith | President | Executive | $140,000 | 103-44-3134 |
| Jean Jones | CFO | Executive | $120,000 | 432-34-6432 |
| Bob Blackman | Apps 1 | Programming | $90,000 | 493-46-3329 |
| Carol Canfred | Apps 2 | Programming | $110,000 | 894-33-4560 |
| Dave Daubert | Q&A | Quality | $67,000 | 331-95-1020 |
| Emmy Arlington | Entry Level | General | $57,000 | 404-98-4079 |
| Gina Tangers | Creative 1 | Marketing | $80,000 | 980-97-3311 |
| Harris Jenkins | G & C | BizDev | $105,000 | 887-33-5532 |
| Indy | Counterching | Outreach | $240,000 | 123-45-6789 |

> The column header on the spreadsheet literally reads: **"SSN (for background check)"**. The intent of the data collection was documented right there in the file. That makes the exposure even harder to justify.

### Why This Is So Serious

```
SOCIAL SECURITY NUMBERS are Category 1 PII under US federal law.
Exposure creates direct risk of:
  - Identity theft
  - Fraudulent tax filings
  - Unauthorized credit accounts
  - Medical identity theft

9 people had their SSNs exposed.
Every single one of them is a victim.
```

---

## Salary Distribution (Visual Overview)

```
Employee Salary Breakdown at M57.Biz:

Indy           |################################################| $240,000
Alison Smith   |##########################|                       $140,000
Jean Jones     |#######################|                          $120,000
Carol Canfred  |######################|                           $110,000
Harris Jenkins |#####################|                            $105,000
Bob Blackman   |##################|                                $90,000
Gina Tangers   |################|                                  $80,000
Dave Daubert   |#############|                                     $67,000
Emmy Arlington |###########|                                       $57,000

Scale: Each # = approximately $5,000
```

This salary data, combined with SSNs, gave whoever received the file a complete picture of M57's most sensitive internal information.

---

## The Investigation Mandate

Investigators received a forensic disk image of Jean's laptop and were asked to answer three questions:

1. How did m57biz.xls end up on the competitor's website?
2. Did Jean knowingly and intentionally send the file outside the company?
3. What is the full scope of wrongdoing on Jean's device?

---

## Source and Attribution

This scenario was created by Dr. Simson Garfinkel (Naval Postgraduate School) as a standardized forensic training dataset.

- Case homepage: https://digitalcorpora.org/corpora/scenarios/m57-jean/
- Research paper: Garfinkel, Farrell, Roussev and Dinolt, *Bringing Science to Digital Forensics with Standardized Forensic Corpora*, DFRWS 2009
