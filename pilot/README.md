# FG-Wear Pilot (v1.2)

Separate data system for the FG-Wear pilot study (protocol FGW-PILOT v1.0). Pilot data never mix with main-study data.

| Part | Link | Use |
|---|---|---|
| Phone app | https://madhulsinghal-web.github.io/fgwear/pilot/ | Install on each study phone (Chrome → Add to Home screen). Works offline. |
| PC program | https://madhulsinghal-web.github.io/fgwear/pilot/analyst/FG-Wear-Pilot-Analyst.html | Open in Chrome or Edge; Ctrl+S to keep a local copy. Runs offline. |
| Guide | FG-Wear_Pilot_Guide.pdf | Setup, daily use, export, analysis |

**Phone app:** screening log (including those who decline), quick screen with a canine odontogram and pictured grades, shim stock pictures, automatic classification and mixed pattern, Tier B check, follow-up questions, Part B (posterior odontogram, BEWE, four photographs, two timed scans with codes, comfort questions, examiner rating), second examination with the first examiner's grades hidden, encrypted export (AES-256-GCM, PBKDF2 250,000).

**PC program:** merges files from all phones, imports the metrologist's scan CSV, runs blinded photo re-grading sessions, and computes Wilson CIs, weighted kappa with patient bootstrap CIs, PABAK, scan repeatability (Sw, RC, bias, limits of agreement, noise floor), traffic-light progression criteria, the overall decision, recommendations, and the main-study sample size. Prints a pilot report; exports CSV files and an R script.

**v1.1:** eligibility checklists (Tier A, Part B, Tier B) shown live; examiner profile; calibration gate (the PC program issues an HMAC-signed pass code at weighted kappa ≥ 0.70, valid 6 months; the phone verifies it with the study passphrase and refuses study examinations without it); guided mode with a "Do this now" card, the next question highlighted, and spoken instructions (phone's offline text-to-speech).

**v1.2:** phones set as lead or satellite centre (satellite: duplicate-scan patients instead of Part B); STL naming per scan code and a first-time quality-check field. PC: Scan Desk (reads binary/ASCII STL, finds holes from open boundary loops, measures arch size by principal axes, renders an occlusal view, matches the file to the patient, records pass or re-scan); Measurement tab (metrologist ICC(A,1) and limits of agreement; scan BEWE vs chairside weighted kappa); results by centre with Newcombe CIs; new criteria for the second centre, usable scans and metrologist repeatability.
