# Remote Access

How we reach the instrument from outside the lab, and how to give each person the access they need. Written for FluorCam members and for other RoboCam teams setting up their own instruments.

**Status (21 Dec 2026):** Admin access over Tailscale SSH works. Development, operation, and observation levels are still to be defined (`{TBD}` below). A broad per-user rule to `autogroup:tagged` is still in place; we ought to narrow it to `tag:robocam` (see Do not).

## How we got here

| Date | Method | Outcome |
|------|--------|---------|
| 8 Dec 2026 | [Raspberry Pi Connect](https://connect.raspberrypi.com) remote shell | Works, but the free tier allows **one user** per device |
| 10 Dec 2026 | SSH reverse tunnel ("jump-link") to a member's home server | Temporary test; the tunnel dropped, not kept |
| 18 Dec 2026 | — | One-seat limit blocked publishing health runs; Tailscale proposed |
| 21 Dec 2026 | [Tailscale](https://tailscale.com) mesh VPN with tag-based SSH rules | Admin access working; see [Meeting-Notes-2026-12-21](Meeting-Notes-2026-12-21) |

Raspberry Pi Connect stays signed in on the gateway as a fallback if Tailscale breaks.

## Concepts

- **Tailnet:** your private Tailscale network. One person owns the account; others are invited as Admins or Members.
- **Tag:** a label put on a machine (e.g. `tag:robocam`). Rules target tags, not people's devices, so access survives when hardware is swapped. A tagged machine belongs to the tailnet, not to a person, and its login key does not expire.
- **Rule:** source (who) → destination (which machines) → as user (which Unix login). Anything without a rule is denied.
- **Check mode:** the person must have signed in to Tailscale recently (re-authenticate in the browser) before the SSH session opens. Use it for powerful access such as `root`.

## Access levels

Our goal is four levels per instrument. Only administration is configured today.

| Level | For | Can do | Tailscale group (proposed) | As user (proposed) | Status |
|-------|-----|--------|----------------------------|--------------------|--------|
| Administration | Account owner and admins | Everything: install, reconfigure, manage the tailnet | `autogroup:admin` | `autogroup:nonroot`, `root` (check mode on) | **Working** |
| Development | Members writing and deploying software | Shell, deploy, restart services | `{GROUP}` (e.g. `group:dev`) | `robocam` only, no `root` | `{TBD}` |
| Operation | People running campaigns | Start/stop runs, publish data | `{GROUP}` | `{OPERATOR_USER}` | `{TBD}` |
| Observation | Anyone reviewing results | Read published data; no shell | — | — | Published runs already readable with `git pull`; live view `{TBD}` |

## Admin setup (once per tailnet)

Steps from Nehemiah's walkthrough, 21 Dec 2026.

1. **Add machines.** Network → Machines → **Add device**. Install Tailscale on the device and sign in. On a Raspberry Pi: `curl -fsSL https://tailscale.com/install.sh | sh` then `sudo tailscale up`.
2. **Create a tag.** Access controls → Definitions → Tags → **Create tag**. Give it a name (ours: `robocam`). Set a tag owner only if specific people should be allowed to apply it. Save.
3. **Add an SSH rule.** Access controls → Policies → **Tailscale SSH** → **Add rule**.
   - Source: who gets access (`autogroup:admin` = all admins).
   - Destination: your tag (`tag:robocam`).
   - As destination user: the Unix logins allowed (`autogroup:nonroot` = any non-root user; add `root` only for admins).
   - Check mode: **On** for admin rules.
   - Save SSH rule.
4. **Tag the instrument.** Network → Machines → ⋯ next to the device → **Edit ACL tags** → add the tag → Save.
5. **Connect.** From a member's machine on the tailnet: `ssh robocam@robocam` (user@machine-name), or use **SSH…** next to the machine in the admin console for a browser shell.

**Why Tailscale SSH:** we use Tailscale's own SSH rather than OpenSSH with keys over Tailscale because it was simplest: access follows the Tailscale account, so no keys are copied to the instrument and removing a user ends their access at once. It must be enabled on the device for these rules to apply (`sudo tailscale up --ssh`, or `sudo tailscale set --ssh` on a device already joined). Keep Tailscale updated, since Tailscale SSH has had security bugs. Gateway-side reference: [docs/pi-network.md](https://github.com/E-Lab-SFSU/FluorCam/blob/main/docs/pi-network.md#remote-access-for-the-team-tailscale).

## Onboarding a team member

1. Admin invites them: Users → **Invite users**; pick Member (or Admin).
2. They install Tailscale on their laptop and accept the invite.
3. Admin adds them to the group for their level (Access controls → Definitions → Groups) once those groups exist.
4. They confirm: `tailscale status` lists the instrument; `ssh <user>@<machine>` opens a shell (or is refused, if their level has no shell).

**Removing someone:** Users → ⋯ → Remove. Their devices lose access at once.

## Testing with a control user

Kevin's account is the control: a plain Member with no extra rules. Before and after every policy change, check that each level gets what it should and nothing more.

| Test | Who | Expected | Result |
|------|-----|----------|--------|
| SSH as `robocam` to `tag:robocam` | Admin | Allowed (after check-mode sign-in) | Working (21 Dec) |
| SSH as `root` to `tag:robocam` | Admin | Allowed (after check-mode sign-in) | `{TODO}` |
| SSH to `tag:robocam` | Kevin (Member, no rule) | **Denied** | `{TODO}` |
| SSH as `robocam` | Kevin in development group | Allowed | `{TODO}` once level exists |
| SSH as `root` | Kevin in development group | **Denied** | `{TODO}` once level exists |
| Read latest health run | Anyone | `git pull` shows `data/campaigns/health-logging/runs/` | `{TODO}` |

Policies → **Tests** in the admin console can store these as automatic checks that run on every policy save.

## Do not

| Do not | Why |
|--------|-----|
| Advertise the link subnet (`192.168.50.0/24`) as a route | Exposes the gantry, whose Moonraker API has no login |
| Make the instrument an exit node | Not needed; would route members' traffic through campus |
| Give `root` without check mode | A stolen laptop session becomes root on the instrument |
| Target `autogroup:tagged` in rules | Reaches every tagged machine on the tailnet, including other teams' instruments |

## For other RoboCam teams

- Prefer **one tailnet per instrument team**, owned by that team, so policies stay separate. If several teams share one tailnet, give each instrument its own tag and never write rules against `autogroup:tagged`.
- Name tags after the instrument (`tag:fluorcam`, `tag:stentorcam`, …) so rules read clearly.
- Clear Tailscale with Ray / campus IT before installing on lab hardware.
- Questions: FluorCam team, see [Contacts and Roles](Contacts-and-Roles).
