# Kalico MCU firmware (experimental)

Updated: **2026-12-24**. [Italiano](../it/KALICO_MCU.md)

By default the K2 Pro's main and nozzle MCUs keep Creality's firmware, and Kalico talks to it with the Creality protocol. As an **experimental** option both boards can run Kalico's own MCU firmware instead. The host supports both: nothing changes for a printer that stays on the stock firmware.

!!! warning
    K2 Pro only, experienced users only. The main image is for the K2 Pro main board (`mcu0_120`, F012); it does not fit the K2 Plus main board (`mcu0_140`). Flash with the printer idle and read the [disclaimer](DISCLAIMER.md) first.

## What it is

- Kalico for the two GD32F303 boards (main `mcu0_120_G32`, nozzle `noz0_130_G30`), ported from Jacob10383's `native-mcu-beta` (K2 Plus) to the K2 Pro in [kalico-k2pro #117](https://github.com/MzTechnology97/kalico-k2pro/pull/117), with the host side in [#118](https://github.com/MzTechnology97/kalico-k2pro/pull/118).
- Each image is packed in Creality's container, so the T113's stock updater flashes it like a Creality release. The stock application 1.1.0.48 stays at the start of the image as a **boot shim**: it runs its clock set-up, then jumps to Kalico, linked at `0x0800B000`.
- **Creality's loader (`0x08000000`-`0x08002fff`) is never written.** Creality's files can always be flashed back through the same updater.
- Both boards at 230400 baud (the T113 bridges open the UARTs at that rate) and with the stock `INITIAL_PINS` of the K2 Pro boards. The nozzle board has a 192-byte serial TX buffer (main board: the default 96).

Layout and build script: [`config/k2/firmware/README.md`](https://github.com/MzTechnology97/kalico-k2pro/blob/k2-pro-openhost/config/k2/firmware/README.md).

## Why

- **The nozzle load cell becomes Kalico's `[load_cell_probe]`.** It finds the real contact point, with tap analysis and retries; `PRTOUCH_HOME` and the other `PRTOUCH_*` commands keep working on top of it.
- **The load cell streams to the host**, which [load-cell pressure advance measurement](usage/printing.md#calibration-commands) (`TEST_PRESSURE_ADVANCE`) needs.
- **The nozzle accelerometer (LIS2DW) delivers its full 1600 Hz** through Kalico's `sensor_bulk` protocol.
- Native `z_align` in real millimetres, a sequence-numbered E motor tunnel, and the motor address latch as one MCU command.

## Get the images

Two ways, both end in `~/k2oh-mcu-kalico/out` on the host:

=== "Download (menu 44)"

    ```bash
    ./helper.sh t113 mcu-kalico download              # default tag mcu-fw-2026.12.19
    ./helper.sh t113 mcu-kalico download <tag>
    ```

    Downloads the published images from the [kalico-k2pro release `mcu-fw-2026.12.19`](https://github.com/MzTechnology97/kalico-k2pro/releases/tag/mcu-fw-2026.12.19) and checks their SHA-256 against its `summary.json`. These are the images running on the reference printer since 2026-12-19:

    | Board | File | SHA-256 |
    | --- | --- | --- |
    | Main (`mcu0_120_G32`) | `mcu0_120_G32-kal0_c5d_37a.bin` | `c0d3674cb44c4a4042d448b2711a6d7cf6717275c75ffe7060b5d6a50917539e` |
    | Nozzle (`noz0_130_G30`) | `noz0_130_G30-kal0_0f6_dac.bin` | `944d4351dd8ee0e59c86935a486b9815d6acd300bf3da9f04df2411eab76eb83` |

=== "Build (menu 41)"

    ```bash
    ./helper.sh t113 mcu-kalico build
    ```

    Copies the stock main and nozzle files from the printer, builds Kalico from `~/klipper` with `scripts/k2_mcu_firmware.py` and packs both images. It installs `gcc-arm-none-eabi` when missing. Only stock files known by SHA-256 are accepted. About 20 s on a CM5. Nothing is flashed.

## Flash

1. Print finished, heaters off, bed clear.
2. Switch the configuration: in `printer.cfg`, include `macros/native_mcu.cfg` **instead of** `macros/prtouch.cfg`, in the same place. The helper's `config install` copies the file without including it. With the Creality-protocol configuration Klipper does not start on this firmware, and the other way round.
3. Flash:
   ```bash
   ./helper.sh t113 mcu-kalico flash     # menu 42
   ```
   It checks the images' SHA-256, shows the risks and asks for the typed confirmation `FLASH KALICO MCU` (`--yes` does not cover it). It builds a firmware set `kalico-<main>-<nozzle>` in the printer's library (the stock set with the two files replaced), stages it and runs Creality's updater through `mcu-fw apply`, which stops Klipper only when idle. It warns when `printer.cfg` does not include `native_mcu.cfg`.
4. Start Klipper and check the console: both MCUs report Kalico, `MOTOR_STATUS` is ready, `QUERY_PROBE` answers.
5. Set the Z offset (next section), then `G28`, a `PRTOUCH_HOME` and a first layer.

`./helper.sh t113 mcu-kalico status` shows the last build or download and the printer's firmware status.

Slot B's boot check runs Creality's updater with the **staged** set, which is now the Kalico set, so the boards keep Kalico across reboots. Booting slot A, or staging a Creality release with `t113 mcu-fw update` (menu 31), flashes Creality's files back.

## The Z offset moves

The stock PRTouch triggered with the nozzle already pressing on the bed; the native probe finds the real contact. The old `[prtouch] z_offset` is no longer used: the offset belongs to `[load_cell_probe]`.

On the reference K2 Pro `[load_cell_probe] z_offset = 0.040` (in the `SAVE_CONFIG` block; positive = nozzle lower) gave the same first layer as the stock firmware, with the slicer and filament offsets unchanged. Start from there and check your first layer. Remove a leftover `#*# [prtouch] z_offset` line from the `SAVE_CONFIG` block.

The thermal expansion setting stays where it was, as `thermal_expansion` in the `[prtouch]` section, now in `native_mcu.cfg` (see [Configuration](reference/configuration.md#prtouch-thermal-expansion-macrosprtouchcfg)).

## Restore the stock firmware

```bash
./helper.sh t113 mcu-kalico restore    # menu 43
```

It stages the stock set the Kalico set was built from (or slot B's original files) and flashes it with Creality's updater. Then include `macros/prtouch.cfg` again instead of `native_mcu.cfg` and restart Klipper. The loader was never touched, so this path always exists.

## Tested on the reference K2 Pro

Since 2026-12-19 (flashed at 230400, set `kalico-c5d37a-0f6dac`), in production prints:

| Check | Result |
| --- | --- |
| Start-up | Both MCUs Kalico, motor start-up at the first attempt, CS1237 at about 1280 SPS, no retransmits after connect |
| `G28`, E motor tunnel, CFS loads, Cartographer mesh | Work as with the stock firmware |
| `PRTOUCH_HOME` | Spread between taps 0.5-2 µm (stock: about 2.5 µm), tap quality 89-95 % |
| X axis twist with the native load cell | Same as the stock one within 4 µm |
| First layer | `z_offset 0.040`, same as stock; a 782-layer print on 2026-12-19, daily prints since |
| Accelerometer | `SHAPER_CALIBRATE` and belt tests while the load cell streams: on 2026-12-23, 10 runs, 1.84 million LIS2DW samples at 1602/s, one lost 8-sample packet in total |

Not tested yet: native `z_align` (off on the reference printer, which runs on a UPS) and `mcu-kalico restore`.

## Known limits

- **K2 Pro boards only**: main `mcu0_120` (F012). The K2 Plus main board has other initial pins.
- **230400 baud.** 312500 would need a change to the T113 bridges and is not needed.
- **TX buffer 192 on the nozzle board.** The load cell streams all the time and shares the nozzle link with the LIS2DW. With the 96-byte default, whole accelerometer packets are dropped during resonance tests (seen on a K2 Plus with Jacob's earlier build). The published images and the K2 Pro build config already have 192.
- **Hardware SPI for the LIS2DW is optional.** In `[lis2dw]`, replace the three `spi_software_*_pin` lines with `spi_bus: spi1` (pins PA6/PA7/PA5) and leave `cs_pin` and `spi_speed` as they are. It about halves the nozzle MCU load while the accelerometer streams: `mcu_awake` 0.48 instead of 0.91 with software SPI (0.305 idle), measured on 2026-12-24 at 1600 Hz with the load cell streaming. Neither capture (18.7 s each) had missing samples or retransmits: what prevents drops is the 192-byte TX buffer. Creality's nozzle firmware has no hardware SPI, so the default `sensors.cfg` keeps the software lines; put them back before you restore the stock firmware.
- **Z stops through trsync.** The load cell is on the nozzle MCU and the Z motor on the main MCU, so a nozzle touch stops Z through Klippy across the two links, not the stock wire. If homing fails with `Communication timeout during homing`, raise `multi_mcu_trsync_timeout` in `[danger_options]` (default 0.025 s).
- After a Klipper restart while the nozzle streams, a few invalid bytes are counted at connect. They are harmless.
