# K2-OpenHost roadmap

Updated: 2026-12-24.

## Done

- Kalico, Moonraker and Mainsail on the external host, with the K2 Pro's three buses carried over the T113's USB gadget.
- Motion, closed-loop motors, PRTouch, heaters, resonance tests and the stock buzzer from the host.
- The CFS in full operation: RFID (Creality, Bambu and other MIFARE tags), filament library, remaining filament, automatic mapping, runout swap, external spool loading, notifications.
- Cartographer on direct USB in mixed mode with PRTouch.
- The T113 slot B system: boot without Creality's services, bridges, MCU firmware updates, a way back to slot A.
- HelixScreen on the printer screen through the K2-OpenHost fork, with its own interface for the CFS and the print.
- The helper script, the release manifest and the docs site.
- Daily production use on the reference printer since 2026-10-21.
- December 2026 sync with KalicoCrew's Kalico: load cell probing, `z_thermal_adjust` calibration, the G-code and probing rework, Kalico's mesh-based axis twist compensation (kept as a short line at every print start).
- Kalico's own firmware for the main and nozzle MCUs, as an experimental option with a published image and a way back to Creality's.
- The motor parameter API for the closed-loop X/Y motors and the [k2-motor-tuning](https://github.com/MzTechnology97/k2-motor-tuning) plugin.
- Load-cell pressure advance measurement and adaptive pressure advance (experimental).
- Nozzle cleaning for the H2D wiper wastebin mod.
- An automatic heat soak and a hybrid mesh (Cartographer scan corrected with nozzle contacts) at print start.
- The helper's full install on clean Debian 12 and 13 systems, repeated by CI on every change and every week.

## Next

- **HelixScreen 1.0.6-k2oh.12**, on the reference printer since 2026-11-02: the screen checks in the [test plan](HARDWARE_TEST_PLAN.md) (T6). The fork has its own [roadmap](https://github.com/MzTechnology97/helixscreen/blob/k2-openhost/docs/k2-openhost/ROADMAP.md) (Italian).
- **The remaining print tests**: a two-colour print, a pause with a slot change, power-loss recovery on a printer without a UPS, the Cartographer as the only probe.
- **CFS firmware**: R4 through a complete spool runout, then decide whether it replaces R3 as the reference.
- **A second printer**: the whole path, new host and slot B included, following only the docs.
- **Kalico MCU firmware**: native `z_align` and a restore to Creality's files on hardware, before it stops being experimental.
- **k2-motor-tuning**: the one-click run and the limit search on hardware.

## Not planned

- Making the Kalico MCU firmware the default: Creality's firmware stays the supported baseline.
- Replacing working K2 electronics.
- Publishing private CFS identifiers or RFID data.
- Assuming the K2 Plus behaves like the K2 Pro.
