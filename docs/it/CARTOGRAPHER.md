# Cartographer3D su K2-OpenHost

Aggiornato: **23 dicembre 2026**. [English](../en/CARTOGRAPHER.md)

K2-OpenHost usa il [plugin Cartographer3D](https://github.com/Cartographer3D/cartographer3d-plugin) **ufficiale**, lo stesso del firmware K2 di Jacob10383. Il plugin ufficiale supporta direttamente Kalico e la K2: riconoscimento dell'ambiente Kalico e relativi adattatori, riconnessione dell'MCU "non critical", ultima API di homing di Kalico e `register_as_probe`.

Il vecchio fork `cartographer3d-plugin-k2openhost` (base ufficiale di marzo 2026 più il precedente port K2 di Jacob, pensato per k2-improvements) è stato dismesso e archiviato (sola lettura) il 4 ottobre 2026.

> Cartographer in USB diretta è **validato in mixed mode** (PRTouch per Z, Cartographer per la mesh del piatto) sulla K2 Pro di riferimento dal 26/10/2026, vedi [Calibrazione in mixed mode](#calibrazione-in-mixed-mode-validata-il-26102026). Cartographer come unica sonda (`register_as_probe: true`) non è ancora validato. Leggi prima l'[esclusione di responsabilità](DISCLAIMER.md).

## Topologia

I tre canali USB gadget del T113 restano dedicati ai bus della K2. Cartographer si collega **direttamente a una porta USB dell'host esterno**:

```text
T113 ttyS2 -> ttyGS0 -> host /dev/k2-main    (Main MCU)
T113 ttyS3 -> ttyGS1 -> host /dev/k2-nozzle  (Nozzle MCU)
T113 ttyS5 -> ttyGS2 -> host /dev/k2-rs485   (RS-485 / CFS / closed loop)
Cartographer USB ----------------------> host USB  (/dev/k2-cartographer)
```

Cartographer è un MCU Klipper che trasmette di continuo e si ri-enumera quando si resetta. Un esperimento precedente lo faceva passare dal T113 con un multiplexer PTY sul terzo canale gadget: i dati arrivavano, ma i reset e un bridge GS2 duplicato lo rendevano fragile. La USB diretta evita quello strato e lascia GS2 solo all'RS-485.

## Installazione

- **K2-OpenHost Installer Helper:** menu **8) Cartographer3D**, oppure `./helper.sh install cartographer`. Esegue lo script ufficiale (pacchetto pip in `~/klippy-env` e un loader di una riga in `~/klipper/klippy/plugins/cartographer.py`, ignorato da Git), aggiunge l'aggiornamento in Moonraker e migra un host che ha ancora il vecchio fork.
- **A mano:** clona il repository ufficiale e lancia `scripts/install.sh -k ~/klipper -e ~/klippy-env`.

Moonraker lo aggiorna come pacchetto Python:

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

`./helper.sh doctor` verifica che sia installato il plugin ufficiale e che esista un solo loader (Kalico non parte se il loader è sia in `klippy/extras` sia in `klippy/plugins`).

## Configurazione

Il profilo K2 Pro contiene `macros/cartographer.cfg`, non incluso di default. La regola udev dell'installer chiama il dispositivo `/dev/k2-cartographer`; va bene anche `/dev/serial/by-id/...`. Non copiare mai l'identificativo seriale di un'altra stampante.

```ini
[mcu cartographer]
serial: /dev/k2-cartographer
restart_method: command
is_non_critical: True
reconnect_interval: 2.0

[cartographer]
mcu: cartographer
x_offset: 0
y_offset: -15            # da misurare sulla tua stampante
register_as_probe: false # mixed mode (validato); true = solo Cartographer, vedi sotto
```

Abilitalo con `[include macros/cartographer.cfg]` in `printer.cfg` solo per la sessione di validazione.

## Ruoli della sonda

| `register_as_probe` | Cartographer | PRTouch |
| --- | --- | --- |
| `true` | gestisce `probe`, `probe:z_virtual_endstop`, `PROBE`, `PROBE_ACCURACY`, `QUERY_PROBE`, `Z_OFFSET_APPLY_PROBE` | non deve registrare un oggetto `probe` |
| `false` (mixed mode) | mantiene i suoi comandi e la mesh; il suo endstop è `cartographer_probe:z_virtual_endstop` | mantiene `probe` e `probe:z_virtual_endstop` per l'homing Z e il riferimento dell'ugello |

In mixed mode `[stepper_z]` resta sull'endstop del PRTouch; non puntarlo a `cartographer_probe:z_virtual_endstop` a meno di voler fare l'homing Z con Cartographer. Un flusso tipico: homing X/Y, Z con il PRTouch, spostamento all'altezza di scansione, mesh con Cartographer. Modifica le macro di avvio stampa solo dopo aver validato le due sonde separatamente.

Con il PRTouch come sonda predefinita, Kalico manda `BED_MESH_CALIBRATE` senza `PROBE=` al PRTouch, che toccherebbe con l'ugello ogni punto della mesh (1600 tocchi per una griglia 40x40). Per questo il wrapper `BED_MESH_CALIBRATE` del profilo K2 Pro (`macros/print.cfg`) aggiunge `PROBE=cartographer` in mixed mode quando il comando non indica una sonda; ci passa anche la mesh adattiva di `START_PRINT`. L'homing con il PRTouch non richiede un modello di scansione né un Cartographer collegato (kalico-k2pro #97).

## Calibrazione in mixed mode (validata il 26/10/2026)

Il mixed mode è stato validato sulla K2 Pro di riferimento con Cartographer V4 (firmware 6.0.0 Lite) in USB diretta e il plugin ufficiale 1.10.1. Eseguila con il piatto alla tua temperatura di stampa abituale e la sonda ferma qualche millimetro sopra il piatto finché la sua temperatura si stabilizza (il modello di scansione dipende da questa):

Il 18/12/2026 la stampante di riferimento è passata al plugin 1.11.0, che supporta l'homing legato al comando introdotto dal sync di Kalico di dicembre 2026. `G28`, PRTouch, la scansione Cartographer, `PRTOUCH_AXIS_TWIST_COMPENSATION` e `START_PRINT` sono stati riverificati. kalico-k2pro funziona ancora con la 1.10.1.

1. `G28`: X/Y sullo stallo dei motori, Z con il PRTouch.
2. `CARTOGRAPHER_QUERY` a due altezze: la frequenza deve salire avvicinandosi al piatto (2,924 MHz a 5 mm, 3,004 MHz a 2 mm sulla stampante di riferimento).
3. `PRTOUCH_SCAN_CALIBRATE`: il PRTouch fissa lo zero dell'ugello al centro del piatto, poi Cartographer registra il modello di scansione (`default`) scendendo fino a 0,1 mm.
4. `CARTOGRAPHER_SCAN_ACCURACY` (facoltativo).
5. `BED_MESH_CALIBRATE PROFILE=carto`: una mesh completa di scansione.
6. `PRTOUCH_AXIS_TWIST_COMPENSATION`, poi `SAVE_CONFIG`. Da kalico-k2pro #120 misura una linea con il metodo a due passate di Kalico e la salva come mappa di torsione del Cartographer; `START_PRINT` la ripete sull'area di stampa quando l'interruttore della torsione è acceso. La [mesh ibrida](usage/printing.md#hybrid-mesh) la sostituisce e corregge anche l'errore lungo Y.

Con il [firmware MCU Kalico](KALICO_MCU.md) sperimentale la sonda dell'ugello è il `[load_cell_probe]` di Kalico invece del PRTouch stock; mixed mode, modello di scansione e linea di torsione funzionano allo stesso modo (verificato il 19/12/2026: la scansione del Cartographer non ha richiesto una nuova calibrazione, la torsione X coincideva con quella stock entro 4 µm).

In mixed mode non eseguire `CARTOGRAPHER_TOUCH_CALIBRATE` né `CARTOGRAPHER_TOUCH_HOME`: il tocco lo fa il PRTouch. I modelli di scansione o di tocco di un'altra versione del plugin si tolgono con `CARTOGRAPHER_SCAN_MODEL REMOVE=<nome>` / `CARTOGRAPHER_TOUCH_MODEL REMOVE=<nome>` e `SAVE_CONFIG`, non modificando il blocco salvato.

Risultati sulla stampante di riferimento (piatto a 60 °C, sonda a circa 52 °C):

| Passo | Risultato |
| --- | --- |
| Zero dell'ugello con il PRTouch | 3 tocchi entro 0,008 mm |
| Calibrazione della scansione | 3309 campioni |
| Precisione della scansione a 3 mm | escursione 0,002 mm, deviazione standard 0,0005 mm |
| Mesh di scansione 40x40 | 63 s; rispetto alla precedente mesh 9x9 del PRTouch: scostamento medio -0,007 mm, rms di forma 0,03 mm |
| Torsione dell'asse X | correzioni entro ±0,007 mm |
| `START_PRINT` (PLA) | mesh adattiva di scansione in 11,5 s, poi homing Z con il PRTouch entro 0,003 mm; primo layer corretto |

### Riconnessioni USB

Il Cartographer è una MCU non critica: Kalico la ricollega quando cade il suo collegamento USB. Il 01/12/2026 una riconnessione che ha ricevuto un EOF ha lasciato Kalico in attesa per sempre di una risposta sul collegamento morto, e lo `START_PRINT` successivo si è bloccato su "Starting stream". Da kalico-k2pro #113 (installato il 04/12/2026) le attese su un collegamento seriale morto falliscono subito, quindi la riconnessione viene ritentata. Anche le acquisizioni dell'accelerometro vengono rifiutate mentre una MCU non critica si riconnette (#111), invece di mandare Klipper in shutdown.

## Cartographer come unica sonda (non ancora validato)

La modalità mista qui sopra è la configurazione validata. Per far fare al Cartographer anche l'homing di Z e lo zero dell'ugello:

1. Tieni una copia di `macros/cartographer.cfg` e `prtouch.cfg` funzionanti, per tornare indietro.
2. Imposta `register_as_probe: True` in `macros/cartographer.cfg` e `register_as_probe: False` in `prtouch.cfg`. `[stepper_z]` resta su `probe:z_virtual_endstop`, che ora appartiene al Cartographer.
3. Riavvia Klipper e controlla `CARTOGRAPHER_QUERY` e `QUERY_PROBE`: la lettura deve cambiare con la distanza.
4. Calibra scansione e contatto con i comandi del plugin ufficiale (`CARTOGRAPHER_SCAN_CALIBRATE`, `CARTOGRAPHER_TOUCH_CALIBRATE`), seguendo la sua documentazione.
5. `G28`, una mesh e un primo strato, con una mano sull'arresto di emergenza.

Se qualcosa non va, rimetti i due file e riavvia Klipper: la modalità mista torna com'era.
