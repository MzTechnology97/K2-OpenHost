# Nozzle cleaning

Updated: **2026-12-23**.

The K2 Pro cleans the nozzle at the back of the bed: it purges into the wastebin (the chute on the left) and wipes the tip on the silicone pad next to it. Kalico's CFS code (`[box]` in `macros/box.cfg`) and `START_PRINT` decide when.

## When the nozzle is cleaned

| When | What |
| --- | --- |
| `START_PRINT` | A hot clean at print temperature − 10 °C, one more at 175 °C while the nozzle cools (residue still soft, little ooze), and a last one at the probing temperature (140 °C) before the nozzle touches the bed. See [Printing](printing.md#what-start_print-does) |
| CFS load and purge | Every purge runs in chunks of at most 100 mm, each followed by a flush-clean-snap. Even a short purge or prime gets at least **two** chunks, so the ooze after the first snap is wiped too (kalico-k2pro #125) |
| CFS unload (`BOX_UNLOAD`, HelixScreen's unload) | When the heater was used, the nozzle is cleaned **before** the heater goes off: the cut stub that oozes over the wastebin no longer stays on the tip (kalico-k2pro #125) |
| `NOZZLE_CLEAN` / `BOX_NOZZLE_CLEAN` | By hand or from macros: wastebin, then the pad, with reduced speed and acceleration |
| `PAUSE` | Retract, wipe, clean and park at the wastebin |

Each clean scrubs the pad `clean_pad_passes` times (2 in the profile). A load takes about 10 s longer than with a single clean.

## H2D wiper wastebin mod

The reference K2 Pro uses a third-party mod, **"pulizia ugello k2 plus"** by **MamIDA** ([Creality Cloud](https://www.crealitycloud.com/it/model-detail/k2-plus-nozzle-clean), licence [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)): printed parts at the wastebin that hold a **Bambu Lab H2D black silicone wiper** between the wastebin and a **grey silicone grid pad**. Download the printed parts from its Creality Cloud page; the design belongs to its author. K2-OpenHost provides only the cleaning sequence and the `box.cfg` options for it (kalico-k2pro #126).

![The toolhead over the wastebin, black wiper and grey pad on the right](../../images/hardware/h2d-wiper-mod-overview.jpg){ width="260" }

![From the front: wastebin on the left, flap lever, black H2D wiper, grey grid pad on the right](../../images/hardware/h2d-wiper-mod-front.jpg){ width="560" }

![From above: flap lever, black wiper, grey pad](../../images/hardware/h2d-wiper-mod-top.jpg){ width="560" }

Measured on the reference printer (cold, head moved by hand): black wiper about X138-154 (centre X146), at Y332 (the axis limit); grey pad about X155-170. The wastebin flap lever at the back left is pushed only from the back row: at Y332 X133 is free.

### What Kalico does with it

From [kalico-k2pro #126](https://github.com/MzTechnology97/kalico-k2pro/pull/126):

- **`NOZZLE_CLEAN`** scrubs the whole grey pad, then scrapes over the black wiper, slower and on 1 mm rows (Y332, 331, 330). Only the back row reaches the wastebin and works the flap lever; the rows in front stop at X134. Then 3 back-and-forth strokes and 3 small circles on the wiper centre, and a last stroke into the wastebin, which throws the residue into the chute.
- **Purge snaps** retract 3 mm before the wipe (1.2 mm let PETG at 245 °C keep oozing), wipe while the tail is still soft, then cool it with the part fan over the wastebin, tip free.
- **Park on the pad** (`clean_pad_park`): outside a print, when the heater goes off after a load, an unload or a flush, the nozzle retracts 3 mm and rests on the grey pad with the part fan on until it is below 60 °C. While it is above 170 °C it rubs small circles on the pad so soft residue comes off before it sets. A print or another operation releases it at once.

| Purge snap over the wastebin | Parked on the pad |
| --- | --- |
| ![The nozzle over the wastebin chute with the purge string](../../images/hardware/h2d-wiper-mod-wastebin.jpg){ width="220" } | ![The nozzle resting on the grey pad while it cools](../../images/hardware/h2d-wiper-mod-park.jpg){ width="220" } |

Result on the reference printer (Sunlu PETG Matte at 245 °C, 2026-12-22/23): the nozzle comes out clean or nearly clean after every load and unload, where a PETG ring used to build up on the cone. An unload with the park takes about 44 s, a load about 119 s. Probing after a load: tap quality 89-94 %, range 1.1 µm.

### Configuration

The K2 Pro profile (`config/k2/macros/box.cfg`) and the reference configuration enable it. In the `[box]` section of `macros/box.cfg`:

```ini
clean_pad_left_x: 155
clean_pad_right_x: 168          # grey grid of the mod reaches ~170 (stock pad: 165)
clean_pad_front_y: 324
clean_pad_back_y: 332
clean_pad_passes: 2
clean_scraper_front_y: 330      # scraper rows from clean_pad_back_y down to this Y
clean_scraper_velocity: 4800.0  # mm/min, slower so the silicone scrapes
clean_wiper_center_x: 146       # wiper centre: 3 strokes and 3 circles; remove to skip
clean_pad_park: True            # rest on the pad while the nozzle cools
wastebin_pos_x: 124.0
wastebin_pos_y: 329.0
clean_scraper_left_x: 134       # rows in front of the back row stop here (flap lever)
```

Measure your own wiper and pad before copying the positions: a printed part can sit a few millimetres off. Restart Klipper after the change, idle.

The helper's `config install` does not overwrite a `box.cfg` you changed: it saves the profile version as `box.cfg.k2oh-new`, so take these lines from there.

### Without the mod

All the new options default to the previous behaviour. On a stock wastebin remove `clean_scraper_front_y`, `clean_scraper_velocity`, `clean_wiper_center_x`, `clean_pad_park` and `clean_scraper_left_x` (or set `clean_pad_park: False`), and set `clean_pad_right_x: 165` again.
