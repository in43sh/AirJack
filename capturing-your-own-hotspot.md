# Capturing a Handshake From Your Own Phone Hotspot

Notes for the case where the network you're testing with AirJack is your
own phone's personal hotspot, and the Mac running AirJack is the device
doing the capturing.

## Why "0 clients discovered" can happen

Your Mac is the one doing the capturing — its Wi-Fi interface (`en0`) sits
in monitor mode, listening. A device in monitor mode isn't normally
associated to the access point at that moment, so **the Mac itself
reconnecting to the hotspot won't register as a client** and won't
produce a handshake.

A passive capture can only observe a handshake that happens; it can't
make one happen on its own.

## What actually triggers a handshake

You need a **different device** — one that's set up to join that
hotspot, such as another phone, an iPad, or a laptop — to join or
rejoin the network while the capture is actively listening.

## Steps

1. Start the capture on the Mac:

   ```bash
   ./airjack -n 1 --wait 5m -v
   ```

   Check the freshly printed network table first — the hotspot is
   usually index 1 since it's typically the strongest signal, but
   confirm the index before it locks in.

2. Wait for the `Waiting for WPA Handshake` banner to appear.

3. A few seconds *after* that banner appears (not before), on your
   other device:
   - Toggle its Wi-Fi off and back on, or
   - Walk it out of range of the hotspot and back in.

   Either way, that device re-associating with the hotspot is what
   produces the WPA 4-way handshake for the capture to catch.

4. Check the diagnostics printed at the end of the run:
   - `Clients discovered` should be at least 1.
   - `Handshake captured` should be `True`.

## Other notes

- Deauth (`-d`) is disabled by default, and isn't supported on Apple
  Silicon's built-in Wi-Fi anyway, so there's no "force a reconnect"
  shortcut on this hardware — the other-device toggle above is the
  practical way to trigger a real handshake.
- This whole flow needs to be run directly in a terminal, not through
  an automated/non-interactive session: the capture backend is
  launched via `sudo`, which needs a real password prompt.
