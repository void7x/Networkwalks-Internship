# M1 — Initial Access

## Objective

Review the assigned website, identify exposed entry points, examine authentication behaviour and retrieve the three protected PDF lab reports specified in the Week 4 brief.

## Recorded observations

- Public reconnaissance included DNS, HTTP headers, `robots.txt`, sitemap and technology fingerprinting.
- Patient and staff login interfaces were identified.
- The tester reports successful authentication to the patient area using lab credentials and retrieval of three PDF reports. Credential values and session material are not published.
- Directory indexing was observed on `/patient/`, `/staff/` and `/old/`.
- The patient reports directory returned HTTP 403. Patient portal and download routes redirected unauthenticated requests to the login page.
- A single-quote input produced a visible MySQL syntax warning. This establishes verbose database error disclosure, not confirmed SQL injection.
- The legacy directory listing disclosed the SQL backup filename later investigated in M3.

## Public evidence

- [Outputs guide](outputs/README.md)
- [Screenshots guide](screenshots/README.md)

The screenshot set currently available for this assignment shows the login interface, not the successful authenticated portal session. The successful retrieval is also supported by the three retrieved PDF files and the subsequent M2 extraction verification in the private evidence archive.

## Privacy

Do not publish credentials, cookies, patient PDFs, patient names, clinical results or unredacted response bodies.
