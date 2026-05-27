# CHANGELOG

All notable changes to CarillonPro are noted here. I try to keep this up to date but no promises.

---

## [2.4.1] - 2026-05-14

- Fixed a nasty edge case in the frequency analyzer where bell #8 in a 10-bell tower would occasionally report false fatigue readings if the nominal/hum ratio fell outside expected bounds for pre-1850 cast metal — closes #1421
- Diocesan FMS sync no longer drops the ball (sorry) on towers with non-standard parish codes; finally tracked this down after three separate users hit it
- Minor fixes

---

## [2.4.0] - 2026-03-03

- Added 340 new methods to the change-ringing library, including several Surprise Majors that were missing from the 14k set — I thought we had full coverage but apparently not, thanks to everyone who filed #1337 and the duplicates
- Concert programming module now runs acoustics analysis against neighboring bell profiles when scheduling multi-tower events; the old behavior was basically useless for anything more than a single ring
- Overhauled the insurance documentation export to actually meet current Lloyd's heritage structure requirements; previous PDF templates were out of date by about two years (#892)
- Performance improvements

---

## [2.3.2] - 2026-01-18

- Patched a regression from 2.3.1 where the campanologist roster would ignore availability windows set in anything other than UTC — genuinely embarrassing, sorry about that (#1388)
- Improved clapper wear estimation in the maintenance scheduler; it was being too conservative for cast iron vs. wrought iron and generating unnecessary service flags

---

## [2.3.0] - 2025-09-29

- Big rework of the metal fatigue detection pipeline — the old FFT windowing approach was missing subsurface fracture indicators in thicker bell walls (roughly 45mm+), now using a hybrid approach that's much more reliable in practice; see #441 for the original report that kicked this off
- Rostering now supports multi-denomination tower assignments so a ringer who works across Anglican and Methodist rings doesn't have to be entered twice
- Added basic dark mode because I kept getting emails about it; it's not perfect but it works
- Performance improvements