# Printing

## Slicer start and end G-code

The K2 profile does the whole start sequence in `START_PRINT`. In the slicer's printer settings use:

=== "Start G-code (OrcaSlicer)"

    ```text
    START_PRINT EXTRUDER_TEMP=[nozzle_temperature_initial_layer] BED_TEMP=[bed_temperature_initial_layer_single] MATERIAL={filament_type[initial_tool]} CHAMBER_TEMP=[overall_chamber_temperature] MIN_CHAMBER_TEMP=[chamber_minimal_temperature]
    T[initial_no_support_extruder]
    ```

    The reference printer adds a purge line after the `T` command; `LINE_PURGE` (KAMP) is an alternative.

=== "End G-code"

    ```text
    END_PRINT
    ```

=== "Pause G-code"

    ```text
    PAUSE
    ```

Leave *Change filament G-code* empty: the slicer's `T<n>` commands go to the CFS through the print's tool map. Set the G-code flavour to **Klipper**.

## What `START_PRINT` does

1. Switches an adaptive pressure advance curve left over from the last print back to a single value.
2. Starts heating bed and chamber, and homes the axes that are not homed (`[z_align]` drops the bed to the bottom switch first).
3. While the bed heats, cleans the nozzle hot over the wastebin (print temperature − 10 °C), cleans again at 175 °C while it cools, then cools to the probing temperature (140 °C) with the part fan. See [Nozzle cleaning](nozzle-cleaning.md).
4. Waits for the bed (`BED_TEMP`) and the chamber (`CHAMBER_TEMP`; `MIN_CHAMBER_TEMP` waits for a minimum), then for the [heat soak](#heat-soak) if one is on, and cleans the nozzle a last time.
5. Adaptive bed mesh, corrected with the [hybrid mesh](#hybrid-mesh) or the [axis twist line](#axis-twist-line) if one is on.
6. Z home with the nozzle touch (PRTouch, or the load cell probe with the [Kalico MCU firmware](../KALICO_MCU.md)) at print temperature.
7. Heats the nozzle to `EXTRUDER_TEMP`.

Settings in `macros/overrides.cfg` (`_START_PRINT_VARS`):

| Variable | Default | Meaning |
| --- | --- | --- |
| `variable_heat_soak` | 0 | Fixed heat-soak time, minutes |
| `variable_heat_soak_auto` | 0 | Default of the **Heat Soak Auto** switch |
| `variable_heat_soak_auto_max` | 30 | Longest automatic heat soak, minutes |
| `variable_hybrid_mesh` | 0 | Default of the **Hybrid Mesh** switch |
| `variable_offset_<MATERIAL>` | 0 | Z offset per material, e.g. `variable_offset_ASA` |
| `variable_offset_DEFAULT` | 0.00 | Fallback Z offset |
| `variable_hot_clean` | 1 | Clean the nozzle hot before cooling to the probing temperature |
| `variable_hot_clean_offset` | 10 | Hot clean temperature = print temperature − this |
| `variable_final_clean_temp` | 175 | Extra clean on the way down to the probing temperature, while residue is still soft. 0 disables |
| `variable_prtouch_scrub` | 0 | Scrub the nozzle on the plate tab |
| `variable_adaptive_axis_twist_comp` | 0 | Default of the axis twist switch (`START_PRINT_ATC`) |

The three switches below are in Mainsail once helper menu 37 has installed them. They are off until you turn them on, and keep their state across restarts.

### Heat soak

The frame, the X beam and the bed keep moving while the chamber warms up or cools down. A mesh taken in that time no longer fits by the end of the first layer: part of it comes out too low and rippled.

- **Heat Soak Auto** (kalico-k2pro #131, #132) waits until the chamber temperature stays within 0.5 °C for 5 minutes, whatever the material, at most `variable_heat_soak_auto_max` minutes. The head waits over the bed centre so that the X beam warms up too. A warm printer needs about 5 minutes, and the nozzle clean already covers part of them; a cold one took 12 to 21 minutes in the recorded prints.
- `SOAK_TIME=<minutes>` in the `START_PRINT` line, or `variable_heat_soak`, is a fixed time. `SOAK_TIME=` replaces the automatic soak for that print; `SOAK_TIME=0` skips it.

Leave the door as it is until the first layer is done. Closing it on the reference printer moved the chamber by 2 °C and the bed shape by up to 0.03 mm.

Even after the soak the nozzle comes slowly closer to the bed during a long first layer. Measured with nozzle contacts on 2026-12-31: 0.04 to 0.075 mm in 37 minutes from a cold start, 0.025 mm in 23 minutes on a warm printer, more at the centre than at the sides. If the last parts of a first layer come out rippled, raise Z by 0.01 mm at a time there.

Part of it comes from the X beam: a steel rail on top of an aluminium tube bends it when the temperature changes. On the reference printer, loosening the rail screws, warming the chamber to about 45 °C and tightening them while warm brought the warm-printer value from 0.025 to 0.010 mm. That is one test on one printer, with the chamber cooling by 1 °C in the second run; a cold start has not been checked yet. Take a new mesh afterwards.

### Hybrid mesh

The Cartographer reads the bed from beside the nozzle, and its error is not the same everywhere: on the reference printer it slopes one way along Y at the left of the bed and the other way at the right, and it changes with the build plate. **Hybrid Mesh** (kalico-k2pro #132) scans the bed with the Cartographer, then touches up to 4x4 points of the print area with the nozzle and corrects the scan with the difference (`BED_MESH_TOUCH_CORRECT`). It needs mixed mode and replaces the axis twist line.

Measured on 2026-12-29 against 70 nozzle contacts over 250x245 mm, bed at 60 °C:

| Correction | Typical error (rms) | Worst point |
| --- | --- | --- |
| None | 0.014 mm | 0.045 mm |
| Axis twist line | 0.014 mm | 0.040 mm |
| Hybrid mesh | 0.008 mm | 0.020 mm |

The contacts take about 40 s over the whole bed. The scan can be shorter to make up for it: `probe_count: 40, 20` and `speed: 400` in `[bed_mesh]` take 22 s instead of 65 s for 40x40 at 200 mm/s, with a difference of 0.004 mm rms, close to that between two identical scans (0.003 mm).

### Axis twist line

The **Axis Twist Compensation** switch in Mainsail (installed by helper menu 37) or `START_PRINT_ATC ENABLE=0|1` turns the calibration at print start on or off. It is skipped when the nozzle probe alone also takes the mesh (no Cartographer): then there is no twist to compensate.

The calibration measures one line along X over the print area with Kalico's own two-pass method: all Cartographer points, then all nozzle contacts (`home_samples` per point). The result is the Cartographer's twist map (kalico-k2pro #120, Kalico's mesh-based axis twist compensation). Commands: `PRTOUCH_AXIS_TWIST_COMPENSATION`, `AXIS_TWIST_COMPENSATION_LINE`, `AXIS_TWIST_COMPENSATION_CLEAR` in the [G-code reference](../GCODE_COMMANDS.md#6-calibration). On the reference printer lines at Y=50, 150 and 250 agreed within ±0.016 mm (2026-12-21).

## Starting a print

| From | What happens |
| --- | --- |
| Mainsail → G-code files → **Print** | The [print dialog](mainsail.md#print-dialog-with-cfs-mapping) maps each tool to a CFS slot |
| OrcaSlicer → **Upload and print** | Kalico maps the tools automatically, or uses the slots chosen in the [plugin panel](orca-plugin.md) |
| OrcaSlicer → **Upload** only | The file waits in Mainsail; start it from the print dialog |
| HelixScreen | Starts the file; automatic mapping applies |

The external USB port of the printer does not work in OpenHost mode: send files over the network.

## During a print

- **Tool changes**: `T<n>` cuts, unloads, loads the mapped slot and purges at the wastebin (flush volumes from the slicer's matrix).
- **Runout**: with runout swap on, the box continues on an identical spool; otherwise the print pauses and the buzzer sounds.
- **Clog detection**: pauses if the extruder feeds while the CFS does not refill.
- **RS-485 link lost** (CFS and X/Y motors silent for 10 s): the print pauses (`link_lost_action: pause`).
- **CFS offline**: three missed status reads in a row mark a box disconnected. If it feeds the print, the print pauses; `RESUME` retries once the box answers again. A box that was power-cycled gets its address back by itself within about 15 s while nothing moves.
- **Hub lane conflict** (filament at more than one hub lane): the print pauses with "pull out the filament that should not be there, then RESUME"; loads and changes are refused until it clears.
- **Snapped piece**: the hub sees filament in the loaded slot's lane but the hub inlet and the printhead sensor see none: one warning to pull it out by hand.
- **Live filament check**: every minute, the filament each tool still needs against what its spool has left.

## Pause, resume, cancel

| Command | What it does |
| --- | --- |
| `PAUSE` | Saves the temperature, lowers the nozzle to 140 °C, retracts and wipes, raises Z, cleans and parks at the wastebin, part cooling off |
| `RESUME` | Finishes any interrupted CFS operation, heats and primes at the wastebin, restores the fans, returns to the print |
| `CANCEL_PRINT` | Cancels and runs `END_PRINT` |
| `END_PRINT` | Retracts if hot, heaters and fans off, raises Z, parks at the wastebin |

If a CFS operation blocked the print, the CFS panel shows a recovery alert with the reason; fix the cause, then `RESUME`.

## Power-loss recovery

The profile enables `[power_loss_recovery]`, which saves checkpoints during the print and re-references Z on the bottom switch (`[z_align]`). A checkpoint saved during a travel Z-hop is accepted on resume (it stores the higher Z).

| Command | What it does |
| --- | --- |
| `PLR_STATUS` | Whether a print can be resumed and from where |
| `PLR_RECOVER CONFIRM=1` | Resumes from the checkpoint: drops the bed to the switch, homes X/Y, restores heaters, CFS, mesh and position |
| `PLR_DISCARD` | Deletes the checkpoint |

!!! note
    `PLR_RECOVER` has not yet been validated with a real supervised power cut. With a UPS you can disable `[power_loss_recovery]` and `[z_align]`; without them, Z can run at 64 microsteps (the MCU-driven `z_align` loses steps at 64). Without a UPS keep both, with Z at 16 microsteps.

## Calibration commands

| Command | When |
| --- | --- |
| `CALIBRATE_CUT_POS` | After changing the cutter or the toolhead |
| `MOTOR_CALIBRATE AXIS=XY` | When `MOTOR_STATUS` flags a motor calibration, or after mechanical work on X/Y |
| `BEDPID`, `NOZZLE_PID`, `NOZZLE_PID_HIGH` | After changing a heater or a thermistor |
| `PRTOUCH_HOME` | Z home with several touches, more accurate than a single `G28 Z` |
| `TEST_PRESSURE_ADVANCE`, `PA_CALIBRATE` | Pressure advance measured with the nozzle load cell, per flow (experimental, needs the [Kalico MCU firmware](../KALICO_MCU.md) and `[pa_tester]`; see below) |
| `SHAPER_CALIBRATE` | After mechanical work or a motor tuning change (see [Motor tuning](../MOTOR_TUNING.md)) |
| `LUBRICATE_RAILS` | Spreads the rail lubricant |
| `TEST_SPEED`, `ACCELL_TEST_X/Y`, `WARMUP` | Skipped-step and motion stress tests |

### Adaptive pressure advance (experimental)

From kalico-k2pro #119, ported from Jacob10383's `native-mcu-beta`:

- `SET_PRESSURE_ADVANCE ADVANCE=<k> FLOW_EXPONENT=<n> [MIN_FLOW=<flow>] [MAX_FLOW=<flow>]` makes pressure advance follow the volumetric flow: `k × flow^-n`. Works with either MCU firmware. `FLOW_EXPONENT=0` goes back to a single value. While a curve is active, a plain `SET_PRESSURE_ADVANCE ADVANCE=` from the slicer is ignored; a CFS slot load still sets the slot's single value, and `START_PRINT` resets the curve, so set it after `START_PRINT`.
- `TEST_PRESSURE_ADVANCE` (`[pa_tester]`, commented out in `macros/native_mcu.cfg`, needs `numpy`) extrudes in place with the nozzle hot and above the bed, and reports the pressure advance per flow, the fitted curve as a `SET_PRESSURE_ADVANCE` line and an OrcaSlicer adaptive PA model. It applies nothing; `PA_CALIBRATE` applies the result. Give the loaded filament's own maximum flow (`HIGH_FLOW=`, `FLOWS=` or `MAX_FLOW=`).

On the reference printer (Sunlu PETG Matte at 245 °C) `FLOWS=4,8,12,16,20` gave 0.051-0.058 at 4-8 mm³/s down to 0.034-0.035 at 20 mm³/s, repeatable within ±0.002. Four cubes printed with the curve and with the slicer's single value 0.048 showed no visible difference. The per-flow test is a good way to check a hand-calibrated value; the curve matters more on parts whose flow changes a lot within a layer.

All commands: [G-code reference](../GCODE_COMMANDS.md).
