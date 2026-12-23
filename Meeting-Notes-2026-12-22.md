# Meeting Status — 22 December 2026

**Location:** Science Building, Room 108 (1:15pm–4:45pm)  
**Attendees:** Brent Thorne, Nehemiah Nishi Setiawan  

## Done
* **Gateway and wiring:** Dressed the wiring and attached the gateway (Raspberry Pi 5) to the gantry.
* **Print head removed:** With the nozzle heater and thermistor gone, the open sensor shut Klipper down. `[extruder]` `min_temp` is now -273.15, so Klipper starts without it.
* **Parts inventory:** Photographed the lenses, filters, LEDs, heat sinks, LED drivers and the current camera mount.
* **Calibration cards:** Placed two, one on the bed and one on the well plate.
* **Lens trial:** Tried other lenses. None came into focus; the original lens went back on and was refocused ([FA 12 mm run](https://github.com/E-Lab-SFSU/FluorCam/tree/main/data/campaigns/imaging/runs/2026-12-22-2230)).

## Observations & Issues
* **The lens we are using (75 mm) is not viable.**
  * It sits about 30 cm above the bed when in focus, which puts the gantry nearly at its maximum Z height.
  * A card on the well plate is higher than the bed, so the gantry has to go higher still. We ran out of headroom and stalled the Z motors, with the card right at the edge of focus.
  * The filter wheel still has to fit between the camera and the lens, and its thickness changes the focus distance again. See the note on the filter wheel below.
* **We couldn't focus the other lenses, but that doesn't rule them out.**
  * They need to be much closer to the target, and the bottom of the camera mount hits the bed before the lens gets there.
  * We held the card up by hand instead. We think the depth of focus was too shallow for an unsteady hand.
  * For the FA 12 mm lens, the run also found the iris closed for the first sweeps and the spacing to the sensor wrong, both with and without the extender.
  * A card on a box would have been a better test. Lens testing wasn't on the agenda, so we moved on.
* **Camera mount needs a redesign.** It hangs below the camera and reaches the bed first. The camera should sit about 10 cm lower.
* **Clearance:** The camera may hit the gantry frame at the front, only when Z is near its maximum. Not a problem at normal testing heights.
* **Bed heater:** We don't use it, but the config still allows it (`max_temp` 105).

### Analysis (added after the meeting)
Thin-lens estimates, to check on the bench. Distances are from roughly the middle of the lens to the target.

* **The lower mount rules out the 75 mm lens completely.** Lowering the camera by 10 cm means the gantry must sit 10 cm *higher* to keep the same distance, and there is no height left. The new mount and a shorter lens have to go together.
* **Filter wheel:** We expected its 21 mm to push focus further away. The estimate says the opposite: a spacer between lens and camera makes a lens focus *closer*, with a narrower view. With the 75 mm lens at its longest focus distance, that saves about 3 cm of height, far less than the 10 cm the lower mount needs.
* **Shorter lenses to test:**

  | Lens | Distance, same view as now, no wheel | Longest distance with the wheel | View with the wheel |
  |------|------|------|------|
  | 25 mm (on hand) | 125 mm | 55 mm | 13 × 8 mm |
  | 35 mm (on hand) | 175 mm | 93 mm | 19 × 11 mm |
  | 50 mm (not on hand) | 250 mm | 170 mm | 27 × 15 mm |

## Hardware & Design Backlog
* Light controller: start with LEDs switched hard on and off. Set image brightness with camera exposure and gain.
* LEDs in several colours, including some that don't excite GFP, to set camera thresholds.
* Emission filter in the filter wheel, between the camera and the lens.
* Maybe a circular polarising filter on the lens, against reflections from the well plate.
* Camera mount: an "L" bracket that touches only the camera's flat face. A mock-up is drawn, not printed. (Added after the meeting.)
* Lighting controller: a Raspberry Pi Pico in place of the toolhead board. Planning only. (Added after the meeting.)

## Action Items / Next Steps
* **Team:** Repeat the lens test properly: card on a box of known height, iris open to find focus and then partly closed, one change at a time. Start with the 35 mm lens. Record the lens, spacer thickness, distance and f-number each time.
* **Team:** Decide how wide a view we need. That picks the lens once the filter wheel is fitted.
* **Team:** Check the camera mount mock-up dimensions, then print it.
* **Team:** Keep Z below the height where the motors stalled. There is still no Z reference ([Z stop plan](Bringup#z-stop-plan)).
* **Team:** Light one blue LED on the bench: driver, heat sink, 24 V supply.
