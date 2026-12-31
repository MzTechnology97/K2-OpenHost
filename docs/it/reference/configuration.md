# Configurazione

L'helper installa il **profilo K2 Pro** di kalico-k2pro (`config/k2/`) in `~/printer_data/config/`. Questa pagina spiega dove si trova ogni impostazione e quali è previsto che tu cambi.

!!! tip "Dove mettere le tue modifiche"
    Metti i tuoi valori in **`macros/overrides.cfg`** quando possibile: è incluso per ultimo, quindi le sue sezioni vincono, e gli aggiornamenti del profilo non lo toccano mai. Il [confronto della configurazione](../helper/menu.md) dell'helper (menu 18) mostra cosa differisce dal profilo distribuito prima di un aggiornamento.

## Struttura dei file

```text
~/printer_data/config/
├── printer.cfg                 MCU, collegamenti seriali, cinematica, riscaldatori, include
├── moonraker.conf              Moonraker, update manager
├── cfs_filaments.json          la tua libreria filamenti (profili personalizzati)
├── k2_rfid_custom_materials.json  database K2-RFID opzionale da importare
├── k2oh_t113.token             token per k2oh-ctl (non condividerlo mai)
├── timelapse.cfg
└── macros/
    ├── system.cfg              file di stampa, ripresa dopo interruzione di corrente, timeout
    ├── sensors.cfg             temperature di MCU/host, sensore filamento, accelerometro
    ├── leds.cfg                luce della camera
    ├── print.cfg               START_PRINT, PAUSE, RESUME, CANCEL, END_PRINT
    ├── kamp.cfg                spurgo adattivo KAMP
    ├── fans.cfg                ventole, tachimetri, M106/M107/M141/M191
    ├── maintenance.cfg         PID, lubrificazione delle guide, test di movimento
    ├── box.cfg                 CFS: [box], abbinamento, parametri runtime, notifiche
    ├── box_rfid_*.cfg          RFID di terze parti (solo firmware CFS API7)
    ├── motor_control.cfg       motori closed-loop X/Y/E
    ├── k2_t113.cfg             T113: cicalino, alimentazione MCU, telemetria
    ├── prtouch.cfg             sonda PRTouch (oppure cartographer.cfg)
    ├── native_mcu.cfg          al posto di prtouch.cfg con il firmware MCU Kalico (sperimentale)
    ├── host_fan.cfg            ventola della CPU della CM5 (menu 36 dell'helper)
    ├── openhost_controls.cfg   interruttori di START_PRINT in Mainsail (menu 37 dell'helper)
    └── overrides.cfg           le TUE impostazioni, incluso per ultimo
```

Dati di esercizio fuori dalla cartella di configurazione: `~/printer_data/filament_box.json` (stato del CFS: slot, stime delle bobine, impostazioni) e `~/printer_data/power_loss_recovery/`.

## Collegamenti seriali (`printer.cfg`)

```ini
[mcu]
serial: /dev/k2-main          # T113 ttyGS0 -> Main MCU
[mcu nozzle_mcu]
serial: /dev/k2-nozzle        # T113 ttyGS1 -> Nozzle MCU
[serial_485 serial485]
serial: /dev/k2-rs485         # T113 ttyGS2 -> RS-485 (CFS, motori X/Y)
baud: 230400
link_lost_timeout: 10
link_lost_action: pause       # pause | warn | cancel | shutdown (durante una stampa)
```

I nomi `/dev/k2-*` vengono da una regola udev installata dall'helper (menu 3) e non dipendono dall'ordine di enumerazione USB né dallo slot della T113. Un `printer.cfg` più vecchio passa a questi nomi con il menu 19. Non usare mai `/dev/ttyUSBn`: i numeri cambiano dopo una riconnessione USB.

## CFS (`macros/box.cfg`)

### `[box]`: le opzioni principali

| Opzione | Predefinito | Significato |
| --- | --- | --- |
| `box_count` | 1 | Numero di unità CFS collegate (1–4). Impostalo in `overrides.cfg` |
| `hotend_feed_length` | 63 | mm spinti verso l'hotend dopo un caricamento dal CFS |
| `retract_length` | 30 | mm ritratti prima del taglio allo scaricamento |
| `fallback_purge_length` | 100 | Spurgo senza matrice di spurgo dello slicer |
| `purge_speed`, `hotend_feed_speed` | 20 | Velocità volumetriche, mm³/s |
| `clog_detection` | True | Valore predefinito dell'interruttore del rilevamento intasamenti |
| `clog_extruder_length` | 80 | mm spinti dall'estrusore senza ricarica dal CFS prima della pausa (minimo 30) |
| `cfs_live_remaining` | True | Segue il residuo in tempo reale del CFS con firmware CFG5T/CFG6 |
| `humidity_warnings` | True | Avvisa all'avvio della stampa per bobine in un CFS troppo umido |
| `notify_macro` | `_BOX_NOTIFY` | Macro che riceve gli eventi del CFS; vuoto = spento |
| `auto_register_rfid_filaments` | True | Crea profili in libreria per i materiali RFID noti |
| `auto_bambu_rfid_fallback`, `auto_mifare_rfid_fallback` | True | Decoder RFID di terze parti (solo API7) |
| `rfid_fallback_budget` / `_manual_budget` | 1 / 3 | Riletture del CFS per i tag di terze parti |
| `publish_lane_data` | True | Pubblica gli slot per il Sync di OrcaSlicer |
| `wastebin_pos_x/y`, `clean_pad_*`, `cut_pos_*` | valori K2 Pro | Posizioni di servizio; `cut_pos_x` arriva da `CALIBRATE_CUT_POS` |
| `clean_pad_passes` | 2 | Passate sul pad per ogni pulizia |
| `clean_scraper_*`, `clean_wiper_center_x`, `clean_pad_park` | valori della mod wiper H2D | Passate sul wiper e parcheggio sul pad; vedi [Pulizia dell'ugello](../usage/nozzle-cleaning.md#configurazione) |

### `[box_print_mapping]`

| Opzione | Predefinito | Significato |
| --- | --- | --- |
| `auto_map_prints` | true | Abbina automaticamente i tool dello slicer agli slot quando una stampa parte senza una mappa esplicita |
| `auto_map_block_unresolved` | true | Rifiuta l'avvio quando un tool non si può abbinare in modo sicuro |

Una riga `; K2OH_TOOL_MAP = tool:slot,...` nel file (plugin OrcaSlicer) viene usata anche con `auto_map_prints: false`.

### `[box_cfs_runtime]`

Solo per il [firmware CFS sperimentale](../cfs-firmware/parameters.md). Commentato per impostazione predefinita; `auto_apply: True` più i valori che vuoi, applicati all'avvio di Klipper con la stampante ferma.

### Notifiche

`[gcode_macro _BOX_NOTIFY]`: `variable_events`, `variable_mobileraker`, `variable_telegram`. Vedi [Notifiche](../usage/notifications.md).

## T113 (`macros/k2_t113.cfg`)

| Opzione | Predefinito | Significato |
| --- | --- | --- |
| `host` | vuoto | Indirizzo IP della stampante (T113); vuoto disattiva il modulo |
| `port` | 7130 | Porta di `k2oh-ctl` |
| `token_file` | `~/printer_data/config/k2oh_t113.token` | Token condiviso, scritto dall'helper |
| `poll_interval` | 10 | Periodo della telemetria (s), 0 = spento |
| `estop_on_shutdown` | `m112` | Toglie l'alimentazione alle MCU su arresto di emergenza (`m112`), su qualsiasi shutdown (`any`) o mai (`off`) |
| `estop_power` | `cycle` | Dopo il taglio: ripristina l'alimentazione (reset delle MCU, `cycle`) o la lascia spenta (`off`) |
| `auto_power_cycle` | False | Spegne e riaccende da solo le MCU dopo un collegamento perso (solo a riposo, al massimo ogni 10 min) |
| `sound_*` | schemi stock | Schemi del cicalino `acceso,spento,acceso,...` in ms; vuoto = muto |

## Avvio stampa (`macros/overrides.cfg`)

```ini
[gcode_macro _START_PRINT_VARS]
variable_heat_soak: 0                    # heat soak fisso, minuti
variable_heat_soak_auto: 0               # valore predefinito dello switch Heat Soak Auto
variable_heat_soak_auto_max: 30          # heat soak automatico massimo, minuti
variable_hybrid_mesh: 0                  # valore predefinito dello switch Hybrid Mesh
variable_offset_DEFAULT: 0.00            # Z offset, mm
variable_offset_ASA: 0                   # Z offset per materiale (offset_<MATERIALE>)
variable_adaptive_axis_twist_comp: 0     # valore predefinito di START_PRINT_ATC
variable_prtouch_scrub: 0                # strofina il nozzle sulla linguetta del piatto prima di PRTouch
```

## Firmware MCU Kalico (`macros/native_mcu.cfg`)

Solo con il [firmware MCU Kalico](../KALICO_MCU.md) sperimentale, incluso **al posto di** `macros/prtouch.cfg`. Contiene `[load_cell_probe]` (la cella di carico dell'ugello; il suo `z_offset` va nel blocco `SAVE_CONFIG`, 0.040 sulla stampante di riferimento), le stesse impostazioni dei comandi `[prtouch]` sopra di essa, `[lis2dw] firmware: kalico`, `[bed_mesh]`, `[z_align]` in mm reali e `[pa_tester]` commentato.

## Motori a circuito chiuso (`macros/motor_control.cfg`)

`[motor_control]` scrive i suoi override `<asse>_<chiave del parametro>: <valore>` nei motori a ogni avvio. I valori tarati vanno qui: vedi [Taratura dei motori](../MOTOR_TUNING.md). Gli opzionali `x_homing_spd_kp` / `y_homing_spd_kp` danno un guadagno dell'anello di velocità più morbido durante l'homing di X/Y; ognuno richiede l'override di avvio dello stesso parametro.

## Compensazione della torsione dell'asse (`printer.cfg`)

`[axis_twist_compensation]` tiene una mappa di torsione per sonda (la compensazione basata su mesh di Kalico, kalico-k2pro #120). `START_PRINT` misura una linea per il Cartographer a ogni stampa quando l'interruttore è acceso e la [mesh ibrida](../usage/printing.md#hybrid-mesh) è spenta; `SAVE_CONFIG` salva la mappa. I valori di linea salvati da un Kalico più vecchio passano al Cartographer al primo avvio. Per la mappa completa di upstream (`AXIS_TWIST_COMPENSATION_CALIBRATE`) aggiungi `mesh_min`, `mesh_max` e `probe_count` alla sezione.

## Dilatazione termica del PRTouch (`macros/prtouch.cfg`)

Il PRTouch tocca il piatto a 140 °C, così il nozzle non cola, ma alla temperatura di stampa il nozzle è più lungo. `PRTOUCH_HOME PRINT_TEMP=<C>`, chiamato da `START_PRINT`, abbassa lo zero di Z di `thermal_expansion × (temperatura di stampa − temperatura del tocco)`.

```ini
[prtouch]
thermal_expansion: 0.00083  # mm/°C
```

Con il firmware MCU Kalico lo stesso `[prtouch] thermal_expansion` è in `macros/native_mcu.cfg`. Il valore del profilo è un default. La K2 Pro di riferimento ha misurato 0,00077 mm/°C il 18/12/2026: a 245 °C sono 0,006 mm in meno. Per misurare il tuo nozzle:

1. Scarica il filamento (`BOX_UNLOAD`). Con la plastica dentro, il nozzle cola sopra i 210 °C circa e i tocchi si disperdono.
2. Aggiungi una sezione temporanea e riavvia Klipper:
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
3. Fai l'homing, tieni il piatto a una temperatura fissa, pulisci il nozzle (`NOZZLE_CLEAN` a 140 °C), spostati su un punto pulito 10 mm sopra il piatto e lancia:
   ```
   Z_THERMAL_ADJUST_CALIBRATE COMPONENT=nozzle CALIBRATION=NOZZLE HEATER=extruder MIN_TEMP=140 MAX_TEMP=200 MEASUREMENTS=6 SAMPLES=3 SAMPLES_RESULT=median
   ```
   Il PRTouch tocca a ogni temperatura in salita e poi in discesa, per circa 20 minuti, e un grafico viene salvato nella cartella dei log. In salita il nozzle risulta più lungo che in discesa, perché il metallo segue il termistore in ritardo; la retta sulle due direzioni lo compensa.
4. Copia il `Temperature Coefficient` riportato, senza il segno meno, in `thermal_expansion`.
5. Togli la sezione temporanea e riavvia **senza** `SAVE_CONFIG`. Non tenere mai `[z_thermal_adjust nozzle]` insieme a `PRINT_TEMP`: la dilatazione verrebbe compensata due volte.

## Ventola dell'host (`macros/host_fan.cfg`)

```ini
[host_fan cm5_fan]
control: target         # target | manual | kernel
target_temp: 55
ramp_delta: 15
min_speed: 0.3
max_speed: 1.0
full_speed_temp: 75
```

Vedi [Hardware host](../HOST.md#ventola-della-cpu).

## Ripresa dopo un'interruzione di corrente (`macros/system.cfg`)

`[power_loss_recovery]` scrive i checkpoint in `~/printer_data/power_loss_recovery` e ritrova Z con `[z_align]` (finecorsa in basso), come lo stock. Il recupero parte solo con `PLR_RECOVER CONFIRM=1`. Validalo con un'interruzione di corrente sorvegliata prima di farci affidamento. Se host e stampante sono sotto UPS puoi preferire di disattivarli entrambi, come fa la stampante di riferimento.

## Telemetria di Kalico

Il profilo imposta `[telemetry] enabled: False`: Kalico non invia dati di utilizzo.

## Macchina di riferimento

`config/k2/reference/k2pro-cm5/` in kalico-k2pro è la configurazione reale della stampante di riferimento (host CM5, CFS CFG6, RFID di terze parti, ventola dell'host, UPS). Usala come esempio, non da copiare così com'è: alcune scelte sono specifiche di quella macchina.
