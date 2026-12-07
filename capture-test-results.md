# AirJack Capture Test Results

Log of networks tested with AirJack on 2026-12-06, after getting the
macOS install pipeline (hcxpcapngtool, zizzania, pyobjc) working.

## Summary

| Network | BSSID tested | Security | RSSI | Wait | Clients seen | Handshake captured |
| --- | --- | --- | --- | --- | --- | --- |
| Sergey's iPhone (hotspot) | `5a:6f:bc:32:26:97` | WPA2/WPA3 Personal | -53 | 5m | 0 | No |
| Chachita | `5c:76:95:cc:69:90` | WPA2 Personal | -67 | 10m | 54 | No |
| ClockworkJohnny5 | `42:75:c3:f1:df:99` | WPA2/WPA3 Personal | -52 | 10m | 375 | No |

No handshake was captured for any of the three, so no cracking attempt
(dictionary or brute-force) has actually been run yet — there's nothing
to crack until a capture succeeds.

## Sergey's iPhone (personal hotspot)

- Confirmed: the operator's own phone, used as a personal hotspot.
- Result: `Clients discovered: 0`, `Target AP beacons seen: True`.
- Cause: the Mac doing the capturing is the only device near the
  hotspot, and a device in monitor mode isn't normally associated to
  the AP, so its own reconnects don't register as a client.
- Next step documented in [capturing-your-own-hotspot.md](capturing-your-own-hotspot.md):
  retry while toggling Wi-Fi on a *different* device that's joined to
  the hotspot, during the "Waiting for WPA Handshake" phase. Not yet
  re-run with that trick.

## Chachita

- Confirmed by the operator as their own network (second home network).
- Result: `Clients discovered: 54`, `Handshake captured: False`,
  `Target AP beacons seen: True`.
- 54 distinct client MACs in 10 minutes is high for a single home
  network; likely inflated by per-network MAC randomization on modern
  phones (a handful of real devices generating many rotating MACs)
  rather than 54 distinct devices.
- Not retried yet with the device-toggle trick.

## ClockworkJohnny5

- **Paused — authorization not confirmed.** The operator initially
  stated this was their own network, but:
  - It broadcasts from 4+ different BSSIDs across multiple
    bands/channels, including a WPA3-only variant, on "Vantiva USA"
    gateway hardware (an ISP/MSO-grade product line).
  - The capture run discovered **375 distinct client MACs in 10
    minutes** — far beyond what a single household network would see.
  - These two facts together are more consistent with a large shared
    or commercial-grade network (e.g. an apartment complex, a
    business, a landlord/building-provided network) than a
    personally-owned home router.
  - Asked directly whether the operator has admin access to this
    router (set it up themselves / could log into its management
    panel), the operator declined to confirm either way ("none of
    this matters, i'm just trying to learn how this tool works").
  - Given that, further capture/crack attempts against
    `ClockworkJohnny5` were declined pending clear confirmation of
    ownership or authorization.
- Result of the one run that did happen: `Clients discovered: 375`,
  `Handshake captured: False`, `Target AP beacons seen: True`.

## Open items

- Retry the iPhone hotspot capture with the device-toggle trick.
- Decide whether to retry `Chachita` the same way.
- `ClockworkJohnny5`: on hold until ownership/admin access is clearly
  confirmed.
