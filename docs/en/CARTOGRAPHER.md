# Cartographer3D on K2-OpenHost

Updated: **2026-12-23**. [Italiano](../it/CARTOGRAPHER.md)

K2-OpenHost uses the **official** [Cartographer3D plugin](https://github.com/Cartographer3D/cartographer3d-plugin), the same one Jacob10383's K2 firmware uses. The official plugin supports Kalico and the K2 directly: Kalico environment detection and adapters, non-critical MCU reconnection, the latest Kalico homing API and `register_as_probe`.

The former `cartographer3d-plugin-k2openhost` fork (official base of March 2026 plus Jacob's earlier K2 port, made for k2-improvements) was retired and archived (read-only) on 2026-10-04.

> Cartographer on direct USB is **validated in mixed mode** (PRTouch for Z, Cartographer for the bed mesh) on the reference K2 Pro since 2026-10-26, see [Mixed mode calibration](#mixed-mode-calibration-validated-2026-10-26). Cartographer as the only probe (`register_as_probe: true`) is not validated yet. Read the [disclaimer](DISCLAIMER.md) first.

## Topology

The three T113 USB gadget channels stay dedicated to the K2 buses. Cartographer connects **directly to a USB port of the external host**:

```text
T113 ttyS2 -> ttyGS0 -> host /dev/k2-main    (Main MCU)
T113 ttyS3 -> ttyGS1 -> host /dev/k2-nozzle  (Nozzle MCU)
T113 ttyS5 -> ttyGS2 -> host /dev/k2-rs485   (RS-485 / CFS / closed loop)
Cartographer USB ----------------------> host USB  (/dev/k2-cartographer)
```

Cartographer is a Klipper MCU that streams continuously and re-enumerates when it resets. An earlier experiment carried it through the T113 with a PTY multiplexer on the third gadget channel: data arrived, but resets and a duplicate GS2 bridge made it fragile. Direct USB avoids that layer and keeps GS2 for RS-485 only.

## Install

- **K2-OpenHost Installer Helper:** menu **8) Cartographer3D**, or `./helper.sh install cartographer`. It runs the official install script (pip package in `~/klippy-env` and a one-line loader in `~/klipper/klippy/plugins/cartographer.py`, which Git ignores), adds the Moonraker updater and migrates a host that still has the former fork.
- **By hand:** clone the official repository and run `scripts/install.sh -k ~/klipper -e ~/klippy-env`.

Moonraker updates it as a Python package:

```ini
[update_manager cartographer]
type: python
channel: stable
virtualenv: ~/klippy-env
project_name: cartographer3d-plugin
is_system_service: False
managed_services: klipper
info_tags:
    desc=Cartographer3D Plugin
```

`./helper.sh doctor` checks that the official plugin is installed and that exactly one loader exists (Kalico refuses to start when a loader is both in `klippy/extras` and `klippy/plugins`).

## Configure

The K2 Pro profile ships `macros/cartographer.cfg`, not included by default. The installer's udev rule names the device `/dev/k2-cartographer`; `/dev/serial/by-id/...` works too. Never copy a serial identifier from another printer.

```ini
[mcu cartographer]
serial: /dev/k2-cartographer
restart_method: command
is_non_critical: True
reconnect_interval: 2.0

[cartographer]
mcu: cartographer
x_offset: 0
y_offset: -15            # measure on your printer
register_as_probe: false # mixed mode (validated); true = Cartographer only, see below
```

Enable it with `[include macros/cartographer.cfg]` in `printer.cfg` only for the validation session.

## Probe roles

| `register_as_probe` | Cartographer | PRTouch |
| --- | --- | --- |
| `true` | owns `probe`, `probe:z_virtual_endstop`, `PROBE`, `PROBE_ACCURACY`, `QUERY_PROBE`, `Z_OFFSET_APPLY_PROBE` | must not register a `probe` object |
| `false` (mixed mode) | keeps its own commands and bed mesh; its endstop is `cartographer_probe:z_virtual_endstop` | keeps `probe` and `probe:z_virtual_endstop` for Z homing and the nozzle reference |

In mixed mode `[stepper_z]` keeps the PRTouch endstop; do not point it at `cartographer_probe:z_virtual_endstop` unless Z should home with Cartographer. A typical mixed workflow: home X/Y, take Z with PRTouch, move to scan height, run the Cartographer mesh. Change print-start macros only after both probes are validated separately.

With PRTouch as the default probe, Kalico sends `BED_MESH_CALIBRATE` without `PROBE=` to PRTouch, which would touch every mesh point with the nozzle (1600 touches for a 40x40 grid). The `BED_MESH_CALIBRATE` wrapper in the K2 Pro profile (`macros/print.cfg`) therefore adds `PROBE=cartographer` in mixed mode when the call names no probe; `START_PRINT`'s adaptive mesh goes through it. Homing with PRTouch does not need a Cartographer scan model or a connected Cartographer (kalico-k2pro #97).

## Mixed mode calibration (validated 2026-10-26)

Mixed mode was validated on the reference K2 Pro with Cartographer V4 (firmware 6.0.0 Lite) on direct USB and the official plugin 1.10.1. Run it with the bed at your usual print temperature and the probe parked a few millimetres above the bed until its temperature settles (the scan model depends on it):

On 2026-12-18 the reference printer moved to plugin 1.11.0, which supports the command-aware homing of the December 2026 Kalico sync. `G28`, PRTouch, the Cartographer scan, `PRTOUCH_AXIS_TWIST_COMPENSATION` and `START_PRINT` were checked again. kalico-k2pro still works with 1.10.1.

1. `G28`: X/Y on motor stall, Z with PRTouch.
2. `CARTOGRAPHER_QUERY` at two heights: the frequency must rise as the probe gets closer (2.924 MHz at 5 mm, 3.004 MHz at 2 mm on the reference printer).
3. `PRTOUCH_SCAN_CALIBRATE`: PRTouch sets the nozzle zero at the bed centre, then Cartographer records the scan model (`default`) while moving down to 0.1 mm.
4. `CARTOGRAPHER_SCAN_ACCURACY` (optional).
5. `BED_MESH_CALIBRATE PROFILE=carto`: a full scan mesh.
6. `PRTOUCH_AXIS_TWIST_COMPENSATION`, then `SAVE_CONFIG`. Since kalico-k2pro #120 it measures one line with Kalico's two-pass method and stores it as the Cartographer's twist map; `START_PRINT` repeats it over the print area when the axis twist switch is on. The [hybrid mesh](usage/printing.md#hybrid-mesh) replaces it and also corrects the error along Y.

With the experimental [Kalico MCU firmware](KALICO_MCU.md) the nozzle probe is Kalico's `[load_cell_probe]` instead of the stock PRTouch; mixed mode, the scan model and the twist line work the same (checked on 2026-12-19: the Cartographer scan needed no recalibration, the X twist matched the stock one within 4 µm).

Do not run `CARTOGRAPHER_TOUCH_CALIBRATE` or `CARTOGRAPHER_TOUCH_HOME` in mixed mode: PRTouch does the touching. Remove scan or touch models from another plugin version with `CARTOGRAPHER_SCAN_MODEL REMOVE=<name>` / `CARTOGRAPHER_TOUCH_MODEL REMOVE=<name>` and `SAVE_CONFIG`, not by editing the saved block.

Results on the reference printer (bed 60 °C, probe about 52 °C):

| Step | Result |
| --- | --- |
| PRTouch nozzle zero | 3 touches within 0.008 mm |
| Scan calibration | 3309 samples |
| Scan accuracy at 3 mm | range 0.002 mm, standard deviation 0.0005 mm |
| 40x40 scan mesh | 63 s; against the previous PRTouch 9x9 mesh: mean offset -0.007 mm, shape rms 0.03 mm |
| Axis twist (X) | corrections within ±0.007 mm |
| `START_PRINT` (PLA) | adaptive scan mesh in 11.5 s, then PRTouch Z home within 0.003 mm; good first layer |

### USB reconnects

The Cartographer is a non-critical MCU: Kalico reconnects it when its USB link drops. On 2026-12-01 a reconnect that hit an EOF left Kalico waiting forever for an answer on the dead link, and the next `START_PRINT` hung at "Starting stream". Since kalico-k2pro #113 (deployed 2026-12-04) waits on a dead serial link fail at once, so the reconnect is retried. Accelerometer captures are also refused while a non-critical MCU reconnects (#111), instead of shutting Klipper down.

## Cartographer as the only probe (not validated yet)

Mixed mode above is the validated setup. To let the Cartographer also home Z and take the nozzle zero:

1. Keep a copy of the working `macros/cartographer.cfg` and `prtouch.cfg` to roll back to.
2. Set `register_as_probe: True` in `macros/cartographer.cfg` and `register_as_probe: False` in `prtouch.cfg`. `[stepper_z]` keeps `probe:z_virtual_endstop`, which now belongs to the Cartographer.
3. Restart Klipper and check `CARTOGRAPHER_QUERY` and `QUERY_PROBE`: the reading must change with the distance.
4. Calibrate scan and touch with the official plugin's commands (`CARTOGRAPHER_SCAN_CALIBRATE`, `CARTOGRAPHER_TOUCH_CALIBRATE`), following its documentation.
5. `G28`, a mesh and a first layer, with a hand on the emergency stop.

If anything is off, put the two files back and restart Klipper: mixed mode returns as it was.
