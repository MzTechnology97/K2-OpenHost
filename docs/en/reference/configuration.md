# Configuration

The helper installs the **K2 Pro profile** from kalico-k2pro (`config/k2/`) into `~/printer_data/config/`. This page explains where each setting lives and which ones you are expected to change.

!!! tip "Where to put your changes"
    Put your own values in **`macros/overrides.cfg`** whenever possible: it is included last, so its sections win, and updates of the profile never touch it. The helper's [config diff](../helper/menu.md) (menu 18) shows what differs from the shipped profile before an update.

## File layout

```text
~/printer_data/config/
├── printer.cfg                 MCUs, serial links, kinematics, heaters, includes
├── moonraker.conf              Moonraker, update manager
├── cfs_filaments.json          your filament library (custom profiles)
├── k2_rfid_custom_materials.json  optional K2-RFID database to import
├── k2oh_t113.token             token for k2oh-ctl (never share it)
├── timelapse.cfg
└── macros/
    ├── system.cfg              print files, power-loss recovery, timeouts
    ├── sensors.cfg             MCU/host temperatures, filament sensor, accelerometer
    ├── leds.cfg                chamber light
    ├── print.cfg               START_PRINT, PAUSE, RESUME, CANCEL, END_PRINT
    ├── kamp.cfg                KAMP adaptive purge
    ├── fans.cfg                fans, tachometers, M106/M107/M141/M191
    ├── maintenance.cfg         PID, rail lubrication, motion tests
    ├── box.cfg                 CFS: [box], mapping, runtime parameters, notifications
    ├── box_rfid_*.cfg          third-party RFID (API7 CFS firmware only)
    ├── motor_control.cfg       closed-loop X/Y/E motors
    ├── k2_t113.cfg             T113: buzzer, MCU power, telemetry
    ├── prtouch.cfg             PRTouch probe (or cartographer.cfg)
    ├── native_mcu.cfg          instead of prtouch.cfg with the Kalico MCU firmware (experimental)
    ├── host_fan.cfg            CM5 CPU fan (helper menu 36)
    ├── openhost_controls.cfg   START_PRINT switches in Mainsail (helper menu 37)
    └── overrides.cfg           YOUR settings, included last
```

Runtime data outside the config folder: `~/printer_data/filament_box.json` (CFS state: slots, spool estimates, settings) and `~/printer_data/power_loss_recovery/`.

## Serial links (`printer.cfg`)

```ini
[mcu]
serial: /dev/k2-main          # T113 ttyGS0 -> Main MCU
[mcu nozzle_mcu]
serial: /dev/k2-nozzle        # T113 ttyGS1 -> Nozzle MCU
[serial_485 serial485]
serial: /dev/k2-rs485         # T113 ttyGS2 -> RS-485 (CFS, X/Y motors)
baud: 230400
link_lost_timeout: 10
link_lost_action: pause       # pause | warn | cancel | shutdown (during a print)
```

The `/dev/k2-*` names come from a udev rule installed by the helper (menu 3) and do not depend on USB enumeration order or on the T113 slot. An older `printer.cfg` moves to them with menu 19. Never use `/dev/ttyUSBn`: the numbers change after a USB reconnect.

## CFS (`macros/box.cfg`)

### `[box]`: the main options

| Option | Default | Meaning |
| --- | --- | --- |
| `box_count` | 1 | Number of connected CFS units (1–4). Set it in `overrides.cfg` |
| `hotend_feed_length` | 63 | mm pushed to the hotend after a CFS load |
| `retract_length` | 30 | mm retracted before the cut on unload |
| `fallback_purge_length` | 100 | Purge without a slicer flush matrix |
| `purge_speed`, `hotend_feed_speed` | 20 | Volumetric speeds, mm³/s |
| `clog_detection` | True | Default of the clog detection switch |
| `clog_extruder_length` | 80 | mm fed by the extruder without CFS refill before pausing (min 30) |
| `cfs_live_remaining` | True | Follow the CFS live remaining on CFG5T/CFG6 firmware |
| `humidity_warnings` | True | Warn at print start for spools in a too-humid CFS |
| `notify_macro` | `_BOX_NOTIFY` | Macro that receives CFS events; empty = off |
| `auto_register_rfid_filaments` | True | Create library profiles for known RFID materials |
| `auto_bambu_rfid_fallback`, `auto_mifare_rfid_fallback` | True | Third-party RFID decoders (API7 only) |
| `rfid_fallback_budget` / `_manual_budget` | 1 / 3 | CFS rereads for third-party tags |
| `publish_lane_data` | True | Publish slots for OrcaSlicer Sync |
| `wastebin_pos_x/y`, `clean_pad_*`, `cut_pos_*` | K2 Pro values | Service positions; `cut_pos_x` comes from `CALIBRATE_CUT_POS` |
| `clean_pad_passes` | 2 | Pad scrub passes per clean |
| `clean_scraper_*`, `clean_wiper_center_x`, `clean_pad_park` | H2D wiper mod values | Wiper strokes and park on the pad; see [Nozzle cleaning](../usage/nozzle-cleaning.md#configuration) |

### `[box_print_mapping]`

| Option | Default | Meaning |
| --- | --- | --- |
| `auto_map_prints` | true | Map slicer tools to slots automatically when a print starts without an explicit map |
| `auto_map_block_unresolved` | true | Refuse a start when a tool cannot be matched safely |

A `; K2OH_TOOL_MAP = tool:slot,...` line in the file (OrcaSlicer plugin) is used even with `auto_map_prints: false`.

### `[box_cfs_runtime]`

Only for the [experimental CFS firmware](../cfs-firmware/parameters.md). Commented out by default; `auto_apply: True` plus the values you want, applied at Klipper start with the printer idle.

### Notifications

`[gcode_macro _BOX_NOTIFY]`: `variable_events`, `variable_mobileraker`, `variable_telegram`. See [Notifications](../usage/notifications.md).

## T113 (`macros/k2_t113.cfg`)

| Option | Default | Meaning |
| --- | --- | --- |
| `host` | empty | Printer (T113) IP address; empty disables the module |
| `port` | 7130 | `k2oh-ctl` port |
| `token_file` | `~/printer_data/config/k2oh_t113.token` | Shared token, written by the helper |
| `poll_interval` | 10 | Telemetry period (s), 0 = off |
| `estop_on_shutdown` | `m112` | Cut the MCU power rail on an emergency stop (`m112`), on any shutdown (`any`) or never (`off`) |
| `estop_power` | `cycle` | After the cut: restore power (MCU reset, `cycle`) or keep it off (`off`) |
| `auto_power_cycle` | False | Power-cycle the MCUs by itself after a lost link (idle only, at most every 10 min) |
| `sound_*` | stock patterns | Buzzer patterns `on,off,on,...` in ms; empty = silent |

## Start print (`macros/overrides.cfg`)

```ini
[gcode_macro _START_PRINT_VARS]
variable_heat_soak: 0                    # fixed heat soak, minutes
variable_heat_soak_auto: 0               # default of the Heat Soak Auto switch
variable_heat_soak_auto_max: 30          # longest automatic heat soak, minutes
variable_hybrid_mesh: 0                  # default of the Hybrid Mesh switch
variable_offset_DEFAULT: 0.00            # Z offset, mm
variable_offset_ASA: 0                   # per-material Z offset (offset_<MATERIAL>)
variable_adaptive_axis_twist_comp: 0     # default of START_PRINT_ATC
variable_prtouch_scrub: 0                # scrub the nozzle on the bed tab before PRTouch
```

## Kalico MCU firmware (`macros/native_mcu.cfg`)

Only with the experimental [Kalico MCU firmware](../KALICO_MCU.md), included **instead of** `macros/prtouch.cfg`. It holds `[load_cell_probe]` (the nozzle load cell; its `z_offset` goes in the `SAVE_CONFIG` block, 0.040 on the reference printer), the same `[prtouch]` command settings on top of it, `[lis2dw] firmware: kalico`, `[bed_mesh]`, `[z_align]` in real mm and the commented-out `[pa_tester]`.

## Closed-loop motors (`macros/motor_control.cfg`)

`[motor_control]` writes its `<axis>_<parameter key>: <value>` overrides to the motors at every start. Tuned values go here: see [Motor tuning](../MOTOR_TUNING.md). Optional `x_homing_spd_kp` / `y_homing_spd_kp` give a softer speed-loop gain during X/Y homing; each needs the start-up override of the same parameter.

## Axis twist compensation (`printer.cfg`)

`[axis_twist_compensation]` keeps one twist map per probe (Kalico's mesh-based compensation, kalico-k2pro #120). `START_PRINT` measures a line for the Cartographer at every print when the switch is on and the [hybrid mesh](../usage/printing.md#hybrid-mesh) is off; `SAVE_CONFIG` stores the map. Line values saved by an older Kalico are moved to the Cartographer at the first start. For upstream's full map (`AXIS_TWIST_COMPENSATION_CALIBRATE`), add `mesh_min`, `mesh_max` and `probe_count` to the section.

## PRTouch thermal expansion (`macros/prtouch.cfg`)

PRTouch touches the bed at 140 °C so the nozzle does not ooze, but at print temperature the nozzle is longer. `PRTOUCH_HOME PRINT_TEMP=<C>`, called by `START_PRINT`, lowers the Z zero by `thermal_expansion × (print temperature − touch temperature)`.

```ini
[prtouch]
thermal_expansion: 0.00083  # mm/°C
```

With the Kalico MCU firmware the same `[prtouch] thermal_expansion` is in `macros/native_mcu.cfg`. The profile value is a default. The reference K2 Pro measured 0.00077 mm/°C on 2026-12-18: at 245 °C that is 0.006 mm less. To measure your own nozzle:

1. Unload the filament (`BOX_UNLOAD`). With plastic inside, the nozzle oozes above about 210 °C and the touches scatter.
2. Add a temporary section and restart Klipper:
   ```ini
   [z_thermal_adjust nozzle]
   temp_coeff: 0
   sensor_type: temperature_combined
   sensor_list: extruder
   combination_method: max
   maximum_deviation: 500
   min_temp: 0
   max_temp: 400
   ```
3. Home, keep the bed at a fixed temperature, clean the nozzle (`NOZZLE_CLEAN` at 140 °C), move to a clean spot 10 mm above the bed and run:
   ```
   Z_THERMAL_ADJUST_CALIBRATE COMPONENT=nozzle CALIBRATION=NOZZLE HEATER=extruder MIN_TEMP=140 MAX_TEMP=200 MEASUREMENTS=6 SAMPLES=3 SAMPLES_RESULT=median
   ```
   PRTouch touches at each temperature going up and then down, for about 20 minutes, and a plot is saved in the logs folder. Going up the nozzle measures longer than going down, because the metal lags the thermistor; the fit over both directions cancels that.
4. Copy the reported `Temperature Coefficient`, without the minus sign, into `thermal_expansion`.
5. Remove the temporary section and restart **without** `SAVE_CONFIG`. Never keep `[z_thermal_adjust nozzle]` together with `PRINT_TEMP`: the expansion would be compensated twice.

## Host fan (`macros/host_fan.cfg`)

```ini
[host_fan cm5_fan]
control: target         # target | manual | kernel
target_temp: 55
ramp_delta: 15
min_speed: 0.3
max_speed: 1.0
full_speed_temp: 75
```

See [Host hardware](../HOST.md#cpu-fan).

## Power-loss recovery (`macros/system.cfg`)

`[power_loss_recovery]` writes checkpoints to `~/printer_data/power_loss_recovery` and re-references Z with `[z_align]` (bottom switch), like stock. Recovery only starts with `PLR_RECOVER CONFIRM=1`. Validate it with a supervised power cut before relying on it. If your host and printer are on a UPS you may prefer to disable both, as the reference printer does.

## Kalico telemetry

The profile sets `[telemetry] enabled: False`: Kalico sends no usage data.

## Reference machine

`config/k2/reference/k2pro-cm5/` in kalico-k2pro is the live configuration of the reference printer (CM5 host, CFG6 CFS, third-party RFID, host fan, UPS). Use it as an example, not as a drop-in: some choices are specific to that machine.
