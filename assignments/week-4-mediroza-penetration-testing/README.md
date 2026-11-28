# Week 4 — Mediroza General Hospital Penetration Testing

**Assessment target:** https://medirozahospital.com  
**Assessment type:** Authorised black-box penetration test  
**Assignment:** NetworkWalks, Batch B083, Week 4  
**Tester:** Sahil Bhausaheb Ahire  
**Status:** Practical milestones completed; final report and separate screenshot upload pending.

## Assignment overview

This folder documents the four milestones in the supplied Week 4 project brief:

1. **M1 — Initial Access:** Review the target, identify exposed entry points, assess authentication behaviour and retrieve three protected PDF lab reports.
2. **M2 — Data Extraction:** Analyse and recover the passwords for all three PDF reports, then verify access to their contents.
3. **M3 — Critical Data Exposure:** Examine the retrieved files and their properties, follow the metadata clue to the further server exposure, and identify employee salary and shareholder information.
4. **M4 — Penetration Testing Report:** Document the engagement, evidence, risk ratings and remediation recommendations.

The assessment was conducted under the written authorisation stated in the assignment brief. Testing was limited to the assigned target domain. No social engineering or denial-of-service testing was performed.

## Findings summary

### M1 — Initial access and exposed paths

- The patient login interface and related application routes were identified.
- The tester reports successful authentication to the patient area and retrieval of three protected PDF reports.
- Directory indexing was observed at `/patient/`, `/staff/` and `/old/`.
- The patient reports directory returned HTTP 403, while the portal and download endpoints redirected unauthenticated requests to the login page.
- The `robots.txt` file listed the patient, staff and legacy paths as disallowed for crawlers. This is not an access-control mechanism.
- A malformed username containing a single quote caused a visible MySQL syntax warning. SQL injection was not confirmed by the recorded tests.

### M2 — PDF password recovery

- The three retrieved PDFs were encrypted with an RC4-based PDF security handler.
- The NetworkWalks Hash Calculator and Password Cracker workflow was used to extract PDF-compatible hashes and attempt password recovery.
- The tester reports recovery of all three PDF passwords.
- Successful text extraction was verified for all three files. The local verification recorded extracted-text sizes of 941, 918 and 891 bytes.
- The public evidence archive reviewed for the report contained two password-cracker success screenshots; terminal verification supported successful extraction of all three reports.

Passwords, cracking hashes, original PDFs and patient-level contents are intentionally excluded from this public repository.

### M3 — Metadata clue and database exposure

- Inspection of the third PDF's metadata revealed a comment pointing to the legacy `/old` location for a database backup.
- The legacy directory was browsable, and `/old/mediroza_db_backup_2019.sql` was retrievable without authentication.
- The downloaded SQL file was 6,346 bytes and contained `staff` and `shareholders` tables.
- The staff table contained 30 records. The exposed fields included email addresses, phone numbers, national-ID values and monthly salary values for all 30 records.
- The monthly payroll total was ZAR 2,027,000. The average monthly salary was ZAR 67,566.67; the recorded range was ZAR 19,000 to ZAR 160,000.
- The shareholders table contained 10 records and accounted for 1,000,000 shares and 100% of ownership. Ordinary shares represented 88% (8 holders); preferential shares represented 12% (2 holders).
- A PDF metadata author identifier correlated with one staff record. This is recorded only as a metadata correlation, not proof of authorship or responsibility for the backup.

Individual staff and shareholder names, contact details, national IDs, patient information and raw database rows are not published.

## Consolidated findings and indicative severity

| ID | Finding | Rating |
|---|---|---|
| F-01 | Unauthenticated access to a legacy SQL backup containing employee and shareholder information | Critical |
| F-02 | Directory indexing exposed application and legacy paths, including `/old` | High |
| F-03 | Weak passwords allowed all three protected PDFs to be recovered using the lab password-cracking workflow | High |
| F-04 | PDF metadata disclosed the legacy backup location and internal maintenance context | Medium |
| F-05 | Patient login returned verbose MySQL syntax details for malformed input | Low |

Ratings are qualitative and based on the demonstrated exposure and impact. The available tests did not confirm SQL injection, IDOR, remote code execution or access beyond the assigned domain.

## Remediation themes

- Remove database backups and other sensitive files from public document roots; store backups in access-controlled, non-public storage.
- Disable directory indexing and remove obsolete directories from the web root.
- Require authentication and patient-specific authorisation for every report view and download.
- Use strong, unique PDF passwords where PDF encryption is required, and do not rely on document passwords as a substitute for application access control.
- Remove internal comments, author identifiers and operational paths from PDFs before release.
- Use parameterised SQL queries and return generic errors to users while retaining detailed diagnostics in protected server logs.

## Repository layout

- [Evidence index](evidence/README.md)
- [M1 — Initial Access](evidence/M1-Initial-Access/README.md)
- [M2 — Data Extraction](evidence/M2-Data-Extraction/README.md)
- [M3 — Critical Data Exposure](evidence/M3-Critical-Data-Exposure/README.md)
- [Report upload location](report/README.md)
- [Upload checklist](UPLOAD-CHECKLIST.md)

## Evidence and privacy

This repository is intended for sanitised public documentation only. Do not upload original patient PDFs, recovered passwords, PDF cracking hashes, the raw SQL backup, detailed employee/shareholder CSVs, session cookies or unredacted screenshots. Keep those materials in the private local evidence archive and provide them only through the internship's approved submission channel.
