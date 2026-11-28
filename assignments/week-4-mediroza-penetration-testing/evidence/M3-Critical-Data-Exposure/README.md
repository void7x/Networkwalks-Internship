# M3 — Critical Data Exposure

## Objective

Examine the retrieved PDFs and their properties, follow the metadata clue to the additional server exposure, and identify employee salaries and shareholder details as required by the Week 4 brief.

## Discovery path

- ExifTool inspection of the third PDF revealed a custom metadata comment referring to a database backup in the legacy `/old` directory.
- The `/old/` directory was publicly browsable.
- The file `/old/mediroza_db_backup_2019.sql` was retrievable without authentication. The response was HTTP 200, with a reported size of 6,346 bytes.
- The backup contained `staff` and `shareholders` tables.

## Sanitised results

### Staff

- 30 staff records.
- Email, phone, national-ID and monthly salary fields were populated for all 30 records.
- Total monthly payroll: **ZAR 2,027,000**.
- Average monthly salary: **ZAR 67,566.67**.
- Recorded salary range: **ZAR 19,000 to ZAR 160,000**.

### Shareholders

- 10 shareholder records.
- Total shares represented: **1,000,000**.
- Combined ownership: **100%**.
- Ordinary: 8 holders, 880,000 shares, 88%.
- Preferential: 2 holders, 120,000 shares, 12%.

A PDF metadata author identifier correlated with one staff record. This is a correlation only and is not treated as proof of who created or moved the backup.

## Evidence

- [Outputs guide](outputs/README.md)
- [Screenshots guide](screenshots/README.md)

Detailed records, staff and shareholder names, contact details, national IDs, raw SQL data and original PDFs remain private.
