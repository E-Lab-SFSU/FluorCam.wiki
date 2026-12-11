# Meeting Status — 8 December 2026

**Location:** Science Building, Room 108  
**Attendees:** Kevin Son Le, Nehemiah Nishi Setiawan, Brent Thorne  
**Absent:** None  

## Done
* **Remote Access:** Verified remote shell access through Raspberry Pi Connect to the Raspberry Pi 5 gateway (currently using a USB Wi-Fi adapter for campus uplink).
* **System & Account Mapping:** Confirmed the Pi 5 reaches both the camera and the Sovol SV08 gantry. Documented local accounts (`robocam` on the Pi; `sovol` on the printer).
* **Network & DHCP Verification:** Confirmed the printer's default static address (`192.168.50.1/24`). Verified the Pi's default Ethernet DHCP client behavior using a temporary DHCP server on the laptop over a crossover link to reach `192.168.50.1` (confirming the server does not assign the printer's IP). Confirmed Chemistry department VM access is not needed for this link.
* **Lighting Inventory:** Cataloged available lighting components: assorted LEDs, deep-red LEDs, and LED driver power supplies.

## Observations & Issues
* **Network Isolation:** The test laptop cannot ping the Raspberry Pi's USB Wi-Fi adapter directly.
* **Missing Z-Axis Hard Stop:** Removing the extruder nozzle also removed the Z-axis limit switch, leaving the gantry without a physical hard stop to set Z and keep the camera off the wells.
* **Camera Mount Overconstraint:** The current round camera interface overconstrains the mount, though the base mount structure itself is sound.

## Hardware & Design Backlog
* **Z-Axis Limit Switch:** Install a replacement switch to act as a physical hard stop for Z-homing and well clearance.
* **Camera Mount Revision:** Redesign the mount to reference the camera's existing flats (which lie in the camera plane) to simplify alignment. This requires a longer filter mount and an extended flange face. (A three-point constraint remains a fallback option for later.)

## Action Items / Next Steps
* **Team / Open:** 
  * Triage Sovol SV08 idle-crash behavior.
  * Run a 24-hour burn-in test with the printer powered on and the camera streaming.
