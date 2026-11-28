# M2 — Data Extraction

## Objective

Analyse and crack the encryption on all three retrieved PDF reports, then demonstrate successful access to their contents.

## Recorded method and result

- The PDF encryption was inspected; the reports used an RC4-based PDF security handler.
- The NetworkWalks Hash Calculator was used to obtain PDF-compatible hashes.
- The NetworkWalks Password Cracker was used to attempt password recovery.
- The tester reports that passwords for all three PDFs were recovered.
- Kali terminal verification later confirmed successful text extraction for all three files. The recorded extracted-text sizes were 941, 918 and 891 bytes.

The supplied screenshot set contains a hash-extraction screen and two password-cracker success screens. A third success screenshot was not included, so the evidence index does not claim that three cracking screenshots are present.

## Public evidence

- [Outputs guide](outputs/README.md)
- [Screenshots guide](screenshots/README.md)

Keep passwords, cracking hashes, original PDFs and extracted patient contents private.
