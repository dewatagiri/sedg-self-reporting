# CGC ESG Self-Reporting Tool for MSMEs (SEDG-aligned)

A free, mobile-first web tool that helps Malaysian MSMEs prepare simple ESG information when buyers and banks ask for it.

**Live tool:** https://dewatagiri.github.io/sedg-self-reporting/

## What it does

- Follows the **Simplified ESG Disclosure Guide (SEDG) Version 2** by Capital Markets Malaysia: 38 disclosures across Environmental, Social and Governance, at Basic, Intermediate and Advanced levels.
- Four languages: English, Bahasa Melayu, 中文, தமிழ்.
- Two ways to report: once for the last 12 months, or every month (by the 10th) with automatic 12-month totals and a calendar reminder.
- Each question can be answered by photo of the bill, by voice (English and Malay can be mixed), or by typing.
- Calculates Scope 1 and Scope 2 carbon emissions using the same method and emission factors as the CMM SEDG GHG Emissions Calculator.
- Shows readiness by level, E/S/G scores and gaps, and produces a printable report.
- Backup and restore on any phone or PC, including emailing the backup to yourself.
- Optional sharing with CGC, with a PDPA 2010 consent notice.

## Privacy

Answers stay in the browser on the user's own device. Nothing is sent unless the user chooses to share with CGC. Photos are never shared. Photo reading runs on the device (Tesseract.js, loaded from jsDelivr).

## Settings

At the top of the script in `index.html`:

- `SUBMIT_EMAIL`: mailbox that receives shared results during the pilot.
- `SUBMIT_ENDPOINT`: once CGC hosts a secure receiving endpoint (for example a Power Automate HTTP flow into a SharePoint List or Dataverse), set it here. Shared results are then sent straight to CGC's repository.

## Sources and credit

- Simplified ESG Disclosure Guide (SEDG) for SMEs in Supply Chains, Version 2, and the SEDG GHG Emissions Calculator User Guide (July 2025), Capital Markets Malaysia (CMM), an affiliate of the Securities Commission Malaysia.
- Grid emission factors as published in the CMM calculator guide, based on Suruhanjaya Tenaga data.

This tool is developed by Credit Guarantee Corporation Malaysia Berhad (CGC) and is not endorsed by CMM. Results are self-reported and indicative only. They are not an ESG rating, certification or CGC credit assessment.

**Status:** pilot, version 2.1 (November 2026).
