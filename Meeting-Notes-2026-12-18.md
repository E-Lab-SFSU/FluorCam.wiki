# Meeting Status — 18 December 2026

**Location:** In person — E-Lab meeting (potluck); then lab session, Science Building, Room 108  
**Attendees (lab session):** Brent Thorne, Nehemiah Nishi Setiawan, Ray (Dr. Raymond Esquerra), Alexandria, Peter and Keith (alumni)  

Potluck contribution: charcuterie board.

## Done
* **24-hour burn-in — closed:** Over a week of Sovol temperature logging; published run `2026-12-16-0031` covers ~98 h (11–16 Dec UTC) continuously; longest gap between sample cycles 65 s (first noted as 63 s, which is the longest gap between any two records, whatever their source). Camera monitored for USB presence only, not frame streaming.
* **SV08 idle-crash triage — closed:** No crash over the same window (Klipper `ready` throughout, single gateway boot).
* **First objective-lens test:** Picked an objective lens from the lab, somewhat at random, and installed it in the camera holder. With the aperture at f/22 and the lens about 25 cm from the calibration target, the calibration image *almost* came into focus.
* **Calibration target:** Commonlands "36 FocusCard", a radial-spoke (Siemens star) focus card.
* **Photos:** `IMG_8335`–`IMG_8338` (18 Dec, 15:47–16:13): alternate lens, calibration target front and back, installed lens. Not yet published.

## Observations & Issues
* **No shared access to the gateway:** Raspberry Pi Connect free tier allows only one user, so the team cannot publish the latest health run (over a week of data on the device; last published run ends 16 Dec). Need a backchannel into the device.
* **Test lens has no model marking.** Two rings (photo `IMG_8338`):
  * **Aperture ring:** 22 · • · 11 · 8 · 5.6 · 4 · `{LAST}`. The index mark was at **22**, so the test ran at the smallest aperture: least light, deepest focus. The • sits at the f/16 position. The last number is cut off at the photo's edge (noted at the bench as "2.5?"; read it off the lens).
  * **Focus ring:** "FAR ▶"; the other extreme reads "◀ NEAR".
  * Focal length unknown. It can be estimated from a focused image: focal length ≈ sensor width (11.2 mm) × distance ÷ field width.
* **Alternate lens on hand** (photo `IMG_8335`): marked "FA 12mm 1.2″", with "∞ 1.5" beside a locking screw. The IMX585 sensor (11.2 × 6.3 mm, ≈ 12.9 mm diagonal) is the 1/1.2-inch class, so this lens's format matches the camera. Shown with a printed T2 (M42×0.75) to C (1″-32) adapter labeled "Leonard Chau 26", and a metal ring.
* **Working distance too long for low light:** At ~25 cm the lens is far from the target. We believe a lens much closer to the target would gather more light, giving more accurate and precise measurements of the target in low light.
* **Light lost to the aperture:** f/22 passes about (22/4)² ≈ 30× less light than f/4, and more again at the last stop. Opening the aperture is the first gain to test, before changing distance.

## Hardware & Design Backlog
* Objective lens: identify the test lens (focal length, minimum focus distance), try the 12 mm FA lens, or choose a lens for a short working distance.

## Action Items / Next Steps
* **Kevin:** Push the camera mount CAD files to git (`instrument/cad/camera-mount/`) — carried from 17 Dec.
* **Team / Open:** Choose and set up a multi-user remote access path (backchannel) to the gateway; then publish the latest health run.
* **Brent / Nehemiah:** Read the last aperture number off the lens (`{LAST}`); publish the photos.
* **Team:** Retest with the aperture wide open (expect a much brighter image and shallower focus); note the closest distance that still focuses. Repeat with the 12 mm FA lens.
* **Team / Ray:** Decide whether to adapt this lens for a shorter working distance or source one meant for close work.
