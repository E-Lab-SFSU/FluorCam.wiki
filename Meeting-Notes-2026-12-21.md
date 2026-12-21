# Meeting Status — 21 December 2026

**Location:** Zoom (10:30am, ~30 min; remote-access working session)  
**Attendees:** Brent Thorne, Nehemiah Nishi Setiawan  

## Done
* **Tailscale network up:** Nehemiah owns the Tailscale account (free plan); Brent is an Admin. The gateway Pi is joined as machine `robocam`, and Brent's workstation (`battlestar`) is joined too.
* **Tag for the instrument:** Created tag `tag:robocam` (Access controls → Definitions → Tags) and applied it to the gateway (Machines → ⋯ → Edit ACL tags).
* **SSH rule for admins:** Added a Tailscale SSH rule: source `autogroup:admin` → destination `tag:robocam`, as user `autogroup:nonroot` or `root`, with check mode **on**. This rule gives Brent remote access to the gateway without Raspberry Pi Connect.
* **Process written up:** Nehemiah's console walkthrough (screenshots) is the basis of the new [Remote Access](Remote-Access) guide.

## Observations & Issues
* **Policy rules now in place** (Access controls → Policies → Tailscale SSH):

  | Source | Destination | As user | Check mode |
  |--------|-------------|---------|------------|
  | `autogroup:member` | `autogroup:self` | `autogroup:nonroot`, `root` | Off (Tailscale default: your own devices) |
  | Brent (by user) | `autogroup:tagged` | `autogroup:nonroot` | Off |
  | `autogroup:admin` | `tag:robocam` | `autogroup:nonroot`, `root` | On |

  The second rule reaches *every* tagged device, not only `tag:robocam`. Narrow it to `tag:robocam`, or drop it now that the admin rule covers Brent.
* **Differs from the plan in the code repo:** [docs/pi-network.md § Remote access for the team](https://github.com/E-Lab-SFSU/FluorCam/blob/main/docs/pi-network.md#remote-access-for-the-team-tailscale) specifies `tag:gateway`, plain OpenSSH with keys over Tailscale, and **no** Tailscale SSH (`--ssh`). Today's setup uses `tag:robocam` and Tailscale SSH. Pick one and update the other.
* **Browser SSH leaves ephemeral machines:** Using "SSH to machine" from the admin console adds short-lived `tailscale-ssh-console-…` machines to the list. Expected; they expire on their own.
* **Kevin is the control user:** Kevin's account will test that each policy grants what it should and denies the rest.
* **Goal:** Four access levels per instrument: administration, development, operation, and observation. Only administration exists so far.

## Hardware & Design Backlog
* Shared remote access (backchannel): in progress. Admin path works; development, operation, and observation levels still to define.

## Action Items / Next Steps
* **Team:** Decide Tailscale SSH vs. OpenSSH-over-Tailscale and one tag name; bring [docs/pi-network.md](https://github.com/E-Lab-SFSU/FluorCam/blob/main/docs/pi-network.md#remote-access-for-the-team-tailscale) and [Remote Access](Remote-Access) into agreement.
* **Nehemiah:** Narrow or remove the Brent → `autogroup:tagged` rule.
* **Nehemiah / Brent:** Invite Kevin to the network as a Member; run the control-user test matrix in [Remote Access § Testing](Remote-Access#testing-with-a-control-user).
* **Team:** Define the development, operation, and observation levels (who, which Unix user, which ports).
* **Team:** With shared access working, publish the latest health run (carried from 18 Dec).
* **Team / Open:** Confirm Tailscale is cleared with Ray / campus IT (see docs/pi-network.md).
