---
name: document-creation
description: Create or revise reports, Word documents, PDFs, slides and spreadsheets.
---

# Document Creation

Establish audience, output format and source material. Preserve supplied facts and separate assumptions. Use a hierarchy of headings, consistent units, labeled tables and concise captions. For spreadsheets separate inputs from formulas and check totals, dates and missing values.

Use inspect_runtime when available to check for document packages. If a package is absent, consider a standard-library writer using zipfile and XML for a simple Office file, or the bundled Qt PDF writer for PDF. Do not substitute a different format without agreement.

Generate in work/ using a reviewed script. Reopen the result and check representative content against the request. verify_file checks Office package structure and PDF boundaries. Neither proves visual layout or content correctness. Only report layout or page counts when independently checked. Give the actual output path and any compatibility limitations.
