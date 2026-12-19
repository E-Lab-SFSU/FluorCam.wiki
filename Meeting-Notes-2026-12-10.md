# Meeting Status — 10 December 2026

**Location:** Science Building, Room 108  
**Attendees:** Brent Thorne, Nehemiah Nishi Setiawan  
**Absent:** Kevin Son Le (excused for finals)  

## Done
* **USB Wi-Fi fix:** A network-management configuration issue had left the Raspberry Pi 5's built-in network interfaces (Ethernet and Wi-Fi) unusable. With a USB Wi-Fi adapter as the uplink, we reached the Pi remotely and reconfigured them. Runbook: [docs/pi-network.md § eth0 unmanaged (Bookworm)](https://github.com/E-Lab-SFSU/FluorCam/blob/main/docs/pi-network.md#eth0-unmanaged-bookworm).
* **Network Configuration:** Configured both built-in Ethernet (direct link to Sovol SV08) and Wi-Fi on the Raspberry Pi 5. Hardened link management and disabled sleep/power-saving modes.
* **System Integration:** Connected and nominally verified the full bench setup before leaving the lab: Raspberry Pi 5, Wi-Fi uplink, Ethernet link to printer, Sovol SV08 printer, and camera.
* **Sensor Baseline Setup:** Positioned the camera's shipping box beneath the sensor to serve as a high-contrast target for measuring color/intensity changes during XY gantry movement (in the absence of an objective lens).

## Observations & Issues
* **Raspberry Pi Stability:** The Pi became unresponsive and required a soft reset at least three times during network configuration. The board may have an underlying hardware fault.
* **Remote Access ("Jump-Link"):** Configured an SSH port-forwarding tunnel back to Brent's home server as a temporary testing workaround. The tunnel dropped before Brent arrived home, so remote health could not be verified via this method.
* **Optical Resolution:** Without an objective lens installed, the camera cannot resolve an image, limiting current testing to basic light/color shifts.

## Hardware & Design Backlog
* **Power Supply Upgrade:** Replace the current 2A camera power supply with the required 12V 3A power supply.
* **USB Power:** Add a powered USB hub to ensure stable bus power for peripherals.
* **Optics:** Source and install an objective lens to resolve images.
* **Camera Mount Evolution:** Redesign the camera mount for higher modularity to easily swap optical configurations (filters, lenses) and lighting elements (gratings, polarizers).

## Action Items / Next Steps
* **Nehemiah:** Verify remote shell access to the Raspberry Pi via Raspberry Pi Connect. Run `lsusb` and share the output to confirm the USB bus topology (camera, mouse, keyboard).
* **Brent / Team:** Contact Ray to confirm the requisition process for ordering parts and materials (12V 3A PSU, powered USB hub, objective lens).
* **Carried Over (Open):** 
  * Sovol SV08 idle-crash triage.
  * 24-hour burn-in test with the printer powered on and the camera streaming.
