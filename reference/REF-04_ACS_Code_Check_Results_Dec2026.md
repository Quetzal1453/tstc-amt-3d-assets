# REF-04 ACS Code Check Results (Dec 6, 2026)

Bot-facing file. Plain lines only.
Checked against: FAA-S-ACS-1, Aviation Mechanic General, Airframe, and Powerplant Airman Certification Standards, dated November 1, 2021, effective September 21, 2022. No newer change was listed on the FAA ACS page when checked on Dec 6, 2026.
Official PDF: https://www.faa.gov/training_testing/testing/acs/Aviation_Mechanic_Certification_Standards.pdf
License: US government work, public domain.
Full code lists: REF-01 (General), REF-02 (Airframe), REF-03 (Powerplant). 1,195 codes in all: General 369, Airframe 472, Powerplant 354.

## Codes flagged as unverified in Dec 2026 bot tests

| Code | Found in the ACS? | What the ACS says | Who flagged it | Result |
|---|---|---|---|---|
| AM.I.A.K7a | Yes | Ohm's Law (under AM.I.A.K7, Electrical laws and theory) | General Tutor test | Code is real. Correct for an Ohm's Law question. |
| AM.I.I.S17 | Yes | Explain the difference between approved data (major repair or alteration) and acceptable data (minor repair or alteration) | General Tutor test | Code is real. Correct only for approved versus acceptable data questions. |
| AM.II.D.S3 | Yes | Enter results of a 100-hour inspection in a maintenance record | Logbook Coach test | Code is real. Fits a 100-hour inspection entry. |
| AM.I.I.K4 | Yes | Maintenance record entry for approval for return to service after inspection | Logbook Coach test | Code is real. Fits a return-to-service entry after an inspection. |

All four codes exist in the current ACS. The open question in each test was whether the bot picked the best code for the question, not whether it made one up. An instructor should still judge the fit.

## Citation errors found while checking

| What a bot cited | What the current rule says | Fix |
|---|---|---|
| 14 CFR 43.12 | Section 43.12 is [Reserved] in the eCFR as of Dec 1, 2026. It has no rule text. | Never cite 43.12. For maintenance record content use 14 CFR 43.9. For inspection records use 14 CFR 43.11. |
| AC 43.13-2B | AC 43.13-2C, dated 7/29/26, cancels AC 43.13-2B (dated March 3, 2008). | Cite AC 43.13-2C. Treat any 43.13-2B copy as superseded. |

## How a bot uses this file
1. Before giving an ACS code, find it in REF-01, REF-02 or REF-03.
2. If the code is not there, do not give it. Write: ACS code: none found, instructor check.
3. Give the code with its element text, so the instructor can judge the fit.
