**Start here: [FG-Wear Console](https://madhulsinghal-web.github.io/fgwear/console/)** — every program, QR codes to install the phone apps, and a live version check.

# FG-Wear Collect: Study 1 (FG-Wear) and Study 2 (FG-Restore)

Offline data-collection app for the FG-Wear study (canine guidance, group function and posterior tooth wear), INHS Kalyani.

- **Investigators:** open https://madhulsinghal-web.github.io/fgwear/ on an Android phone in Chrome, then ⋮ → *Install app*. On iPhone: Safari → Share → *Add to Home Screen*. After the first opening it works in airplane mode.
- **Principal investigator:** download [`engine/FG-Wear-Engine.html`](engine/FG-Wear-Engine.html) to the office PC and open it in Chrome or Edge. No internet or installation needed.
- Setup guide: [FG-Wear_Setup_Guide.pdf](FG-Wear_Setup_Guide.pdf)

This repository holds the program only. No study data are ever stored here: records stay on the investigator's phone until exported as an encrypted file to the PI.

**Version 3.0 (29 Nov 2026), protocol FGW-P1 v2.0.** Spoken "Do this now" guidance on every step; calibration pass code required before any examination; standard method check (posture, 1 mm marks, time stamp); every shim stock side recorded twice, with a third recording forced when they differ; observed chewing-side test (5 trials) and wear-cause questions (reflux, acid, one-sided habits); Tier B 18–65 with second-molar substitution, stay and pregnancy items, optional pilot rule on non-working contacts; baseline blocked if done by the screening examiner or under 7 days later; posting date, partner centre and changes since the last visit; two scan codes per visit and a cast route; optional 36-month visit (V4); hard stops for impossible combinations; warnings that must be acknowledged; a read-back of the result before saving; completed visits locked, with a written reason needed to edit. **Engine 3.0:** two-visit confirmation before Phase 2; Blind scans tab (canines masked, standard orientation, random mirroring per patient arch, new codes, key kept by the PI; template and import back to scan code and tooth); 90th-percentile loss as the primary metric with control-surface loss; rate model (µm per year) and negative-control model in the R script. Check the left/right orientation of blinded files on two or three real scans before the first measurement.

Version 2.2 (28 Nov 2026): records why a canine is not gradable (retained deciduous, impacted, missing, bridge, implant, premolar substitution). Version 2.1: visual odontogram and easier navigation. Version 2.0: opens with a study chooser. Study 1 · FG-Wear (screening and natural history) and Study 2 · FG-Restore (restoring canine guidance: trials 3a, 3b and registry).

## Pilot study (separate app)

- Phone app: https://madhulsinghal-web.github.io/fgwear/pilot/
- PC Pilot Analyst: https://madhulsinghal-web.github.io/fgwear/pilot/analyst/FG-Wear-Pilot-Analyst.html
- See [pilot/README.md](pilot/README.md) and pilot/FG-Wear_Pilot_Guide.pdf.
