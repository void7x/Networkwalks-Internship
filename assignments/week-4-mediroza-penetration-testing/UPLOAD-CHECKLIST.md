# Week 4 public repository upload checklist

**Target branch:** `evidence/week-4-submission`

## Documentation added in this branch

- [x] Week 4 assignment overview and findings summary.
- [x] M1 evidence folder guide.
- [x] M2 evidence folder guide.
- [x] M3 evidence folder guide.
- [x] Report folder instructions.
- [x] Repository root README updated with the Week 4 link.

## Still to upload

- [ ] Final sanitised PDF penetration testing report in `report/`.
- [ ] Sanitised M1 screenshots in `evidence/M1-Initial-Access/screenshots/`.
- [ ] Sanitised M2 screenshots in `evidence/M2-Data-Extraction/screenshots/`.
- [ ] Sanitised M3 screenshots in `evidence/M3-Critical-Data-Exposure/screenshots/`, when available.
- [ ] Verify every uploaded image renders correctly on GitHub.
- [ ] Verify the report PDF opens and that no sensitive values are visible.

## Evidence limitations to keep explicit

- The supplied M1/M2 screenshot archive shows a login interface, a PDF hash-extraction screen, two password-cracker success screens and three opened report previews. It does not show a successful post-login patient portal session.
- Only two password-cracker success screenshots were included in the archive. The tester separately verified successful text extraction for all three PDFs in terminal output.
- M3 screenshots were not included in that archive and should be added separately if available.

## Keep private

Do not upload:
- Original patient report PDFs or their extracted contents.
- Recovered PDF passwords or PDF cracking hashes.
- The raw SQL database backup.
- Detailed employee or shareholder CSV files.
- Employee names, email addresses, phone numbers, national IDs or individual salary rows.
- Shareholder names or other personal identifiers.
- Session cookies or other authentication material.
- Unredacted screenshots containing any of the above.

Only sanitised evidence copies should be published. Preserve the original evidence unchanged in the private archive.
