# Meeting Status — 21 December 2026

**Location:** Zoom (10:30am, ~30 min; remote-access working session)  
**Attendees:** Brent Thorne, Nehemiah Nishi Setiawan  

## Done
* **Tailscale network up:** Nehemiah owns the Tailscale account (free plan); Brent is an Admin. The gateway Pi is joined as machine `robocam`, and Brent's workstation (`battlestar`) is joined too.
* **Tag for the instrument:** Created tag `tag:robocam` (Access controls → Definitions → Tags) and applied it to the gateway (Machines → ⋯ → Edit ACL tags).
* **SSH rule for admins:** Added a Tailscale SSH rule: source `autogroup:admin` → destination `tag:robocam`, as user `autogroup:nonroot` or `root`, with check mode **on**. This rule gives Brent remote access to the gateway without Raspberry Pi Connect.
* **Process written up:** Nehemiah's console walkthrough (screenshots) is the basis of the new [Remote Access](Remote-Access) guide.
* **Nozzle heater locked out:** The print head is detached on the bench but still wired to the toolhead board. In [`printer.cfg`](https://github.com/E-Lab-SFSU/FluorCam/blob/main/instrument/gantry/config/printer.cfg) `[extruder]`, `max_temp` and `min_extrude_temp` are now 50 (were 305 and 150), so Klipper caps the nozzle at 50 °C and refuses extrusion. The original is kept on SPI-XI as `printer-2026-12-21-pre-lockout.cfg`. After the restart, both heaters read target 0, power 0 at room temperature. The lockout was not tested by commanding heat. (Added after the meeting; see [Bringup](Bringup).)
* **Gantry config mirrored:** `printer.cfg` (with the heater lockout) and the six files it includes (`Macro.cfg`, `mainsail.cfg`, `timelapse.cfg`, `plr.cfg`, `get_ip.cfg`, `moonraker_obico_macros.cfg`) are now in [instrument/gantry/config/](https://github.com/E-Lab-SFSU/FluorCam/tree/main/instrument/gantry/config). They were read from SPI-XI through Moonraker and checked for credentials (none). The live files on SPI-XI stay authoritative, so re-mirror after editing there. The `/home/sovol` helper scripts and Moonraker's own config are deliberately not mirrored ([details](https://github.com/E-Lab-SFSU/FluorCam/tree/main/instrument/gantry#mirrored-config)). (Added after the meeting.)

## Observations & Issues
* **Policy rules now in place** (Access controls → Policies → Tailscale SSH):

  | Source | Destination | As user | Check mode |
  |--------|-------------|---------|------------|
  | `autogroup:member` | `autogroup:self` | `autogroup:nonroot`, `root` | Off (Tailscale default: your own devices) |
  | Brent (by user) | `autogroup:tagged` | `autogroup:nonroot` | Off |
  | `autogroup:admin` | `tag:robocam` | `autogroup:nonroot`, `root` | On |

  The second rule reaches *every* tagged device, not only `tag:robocam`. We ought to narrow it to `tag:robocam`.
* **Decision: Tailscale SSH.** We used Tailscale's own SSH rather than OpenSSH with keys over Tailscale, because it was simplest: access follows the Tailscale account, with no keys to copy to the gateway. [docs/pi-network.md § Remote access for the team](https://github.com/E-Lab-SFSU/FluorCam/blob/main/docs/pi-network.md#remote-access-for-the-team-tailscale) now matches (`tag:robocam`, Tailscale SSH).
* **Browser SSH leaves ephemeral machines:** Using "SSH to machine" from the admin console adds short-lived `tailscale-ssh-console-…` machines to the list. Expected; they expire on their own.
* **Kevin is the control user:** Kevin's account will test that each policy grants what it should and denies the rest.
* **Goal:** Four access levels per instrument: administration, development, operation, and observation. Only administration exists so far.

## Hardware & Design Backlog
* Shared remote access (backchannel): in progress. Admin path works; development, operation, and observation levels still to define.
* Z stop (Z-axis limit switch): needed soon. Z has had no reference since the print head and its probe came off, so Z cannot be homed and focus heights cannot be repeated. The afternoon focus session found best focus about 122 mm above that session's starting height ([Campaign-Imaging](Campaign-Imaging)), but that height cannot be reused yet. (Added after the meeting; see the [Z stop plan](Bringup#z-stop-plan).)

## Action Items / Next Steps
* **Team:** Narrow the Brent → `autogroup:tagged` rule to `tag:robocam`.
* **Nehemiah / Brent:** Invite Kevin to the network as a Member; run the control-user test matrix in [Remote Access § Testing](Remote-Access#testing-with-a-control-user).
* **Team:** Define the development, operation, and observation levels (who, which Unix user, which ports).
* **Team:** With shared access working, publish the latest health run (carried from 18 Dec).
* **Team / Open:** Confirm Tailscale is cleared with Ray / campus IT (see docs/pi-network.md).
* **Team:** Decide whether to unplug the nozzle heater cartridge (stronger than the config lockout) and whether to cap the bed heater (`max_temp` still 105). (Added after the meeting.)
* **Team:** Choose the Z stop switch and its mount, and whether to home up or down, per the [Z stop plan](Bringup#z-stop-plan). Until it is fitted, never home Z. (Added after the meeting.)
