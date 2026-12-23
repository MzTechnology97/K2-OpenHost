# Motor parameters and tuning

Updated: **2026-12-23**. [Italiano](../it/MOTOR_TUNING.md)

The K2 Pro's X, Y and E motors are closed-loop servo steppers: each has its own controller (MOT2) on the RS-485 bus, with position, speed and current loops, an observer and protection thresholds. Kalico's `motor_control` reads all of their parameters and can write a short list of X/Y tuning parameters to their RAM.

!!! warning
    Wrong motor parameters can make homing fail or fault the motors. Everything here is for experienced users; change one value at a time with the printer idle and the bed clear.

## Motor parameter API

From [kalico-k2pro #121](https://github.com/MzTechnology97/kalico-k2pro/pull/121) and [#122](https://github.com/MzTechnology97/kalico-k2pro/pull/122). Full reference: [K2 Pro motor parameter API](https://github.com/MzTechnology97/kalico-k2pro/blob/k2-pro-openhost/docs/K2_MOTOR_PARAM_API.md).

- **Reads** of every parameter on X, Y and E, from RAM and flash: `MOTOR_PARAM_GET`, `MOTOR_PARAM_DUMP`.
- **Writes** with `MOTOR_PARAM_SET`, to RAM only, on X and Y only, only allow-listed parameters, inside host-side bounds (the motor firmware checks no range). Current-loop gains, observer poles, `leso_z3k` and field weakening need `EXPERIMENTAL=1`. The API never writes the motor flash, never resets it to factory values and never touches the protection settings.
- **Refused** while printing or paused, while homing, with a motor fault or with the motors not ready. A write waits for the moves to end.
- **Backup first**: the first write to an axis after a Kalico start saves a full RAM + flash dump to `motor_params/` next to `printer.cfg`. No backup, no write.
- **Re-home after a write**: the controller re-initialises, so X and Y lose their homed state (`motor_control.params.rehome_pending`). Run `G28 X Y`.
- **Undo**: `MOTOR_PARAM_RESTORE` writes the boot values back (the `[motor_control]` override, else the motor's flash value); a power cycle does too. A Kalico restart alone writes back only the parameters that have an override.
- **Keep a value**: put it in `[motor_control]` (`macros/motor_control.cfg`) as `<axis>_<parameter key>: <value>`, for example `x_controller_pos_loop_pid_param_kp: 280`, and restart. `SAVE_CONFIG` does not cover `[motor_control]`.
- **Telemetry**: `MOTOR_TELEMETRY_START` / `STOP` sample controller signals to a CSV in `/tmp`, outside prints only.
- Tables for the motor firmware `mot2_002_071` (parameter version 583) and `mot2_002_081` (587, what the reference K2 Pro runs on X, Y and E). Any other version can be read but not written.

The commands are listed in [G-code commands](GCODE_COMMANDS.md#7-closed-loop-motors-status-and-maintenance). Mainsail's motor panel and the start-up overrides are unchanged.

### Soft speed-loop gains while X/Y home

The K2 homes X and Y on a motor stall. A stiffer speed loop tracks better but makes the stall detector fire early: on the reference printer X homing failed at `spd_kp` 0.06. Optional soft homing gains split the two:

```ini
[motor_control]
x_controller_spd_loop_pid_param_kp: 0.06
x_homing_spd_kp: 0.032
y_controller_spd_loop_pid_param_kp: 0.06
y_homing_spd_kp: 0.032
```

- Off when absent. Each option needs the start-up override of the same parameter on that axis.
- Every `G28` that homes X or Y writes the soft value just before homing and puts the normal value back right after, also when homing fails or aborts. The homed state is kept. A Z-only homing writes nothing.
- With the option, `MOTOR_PARAM_SET` accepts `spd_kp` up to 0.08 on that axis (0.06 without).
- Cost: `G28 X Y` took 5.23 s instead of 3.96 s.

Tested on 2026-12-20 at `spd_kp` 0.06: 20 of 20 `G28 X Y`, no fault. The reference printer itself runs `spd_kp` 0.05 without the option.

## k2-motor-tuning

[**k2-motor-tuning**](https://github.com/MzTechnology97/k2-motor-tuning) is a separate Kalico plugin with a web page in Mainsail's sidebar, built on the API above. It measures the X/Y motors with the nozzle accelerometer, compares parameter values in randomised A/B pairs, keeps the better ones in `[motor_control]` (after a backup of the file) and verifies the result against stock. The method follows [klipper-phase-correction](https://github.com/tetsu97/klipper-phase-correction), which does the same for Trinamic drivers and cannot run on the K2's motor controllers.

- Install: clone it into `~`, run `./k2-motor-tuning/install.sh` (links the plugin, adds an update manager entry, restarts nothing), add `[k2_motor_tuning]` and restart Klipper. The web page has its own installer (`web/install-panel.sh`, needs sudo).
- Main commands: `MOTOR_TUNING_SWEEP` (vibration at the motors' electrical orders against speed), `MOTOR_TUNING_HOMING` (repeated X/Y homing), `MOTOR_TUNING_VERIFY` (stock against the values in use), `MOTOR_TUNING_AUTO` (the whole run, "Tune automatically" on the page), `MOTOR_TUNING_SET` and `MOTOR_TUNING_RESTORE`.
- Every command except the status refuses to run during a print, without homed X and Y, or with a motor fault or a hot motor.
- After a kept value, calibrate input shaping again.

Status (2026-12-23): early development, see its README. On the reference K2 Pro the values now in use (`spd_kp` 0.05, observers 6000, current loop gain 3.25) remove about a third of the motor vibration against stock (X 34 %, Y 32 %, `MOTOR_TUNING_VERIFY` on 2026-12-21). The one-click run has been tested offline only.

## Wobblescope (optional, third party)

[Wobblescope](https://github.com/mjonuschat/wobblescope) is an independent resonance and vibration tool with its own web page, installed on the reference printer since 2026-12-20 as a second instrument next to Klippain Shake&Tune. It finds both accelerometers there (the nozzle LIS2DW at 1600 Hz and the Cartographer's ADXL345). Its own motor tuning is for Trinamic drivers and does not apply to the K2. It is not part of K2-OpenHost and the helper does not install it: follow its README.
