# Firmware MCU Kalico (sperimentale)

Aggiornato: **24 dicembre 2026**. [English](../en/KALICO_MCU.md)

Di serie le MCU main e nozzle della K2 Pro tengono il firmware Creality, e Kalico ci parla con il protocollo Creality. Come opzione **sperimentale** entrambe le schede possono far girare il firmware MCU di Kalico. L'host supporta tutti e due: per una stampante che resta sul firmware stock non cambia nulla.

!!! warning
    Solo K2 Pro, solo utenti esperti. L'immagine main è per la scheda main della K2 Pro (`mcu0_120`, F012); non va bene per la scheda main della K2 Plus (`mcu0_140`). Flasha con la stampante ferma e leggi prima l'[esclusione di responsabilità](DISCLAIMER.md).

## Cos'è

- Kalico per le due schede GD32F303 (main `mcu0_120_G32`, nozzle `noz0_130_G30`), portato dal `native-mcu-beta` di Jacob10383 (K2 Plus) alla K2 Pro in [kalico-k2pro #117](https://github.com/MzTechnology97/kalico-k2pro/pull/117), con la parte host in [#118](https://github.com/MzTechnology97/kalico-k2pro/pull/118).
- Ogni immagine è impacchettata nel contenitore Creality, così l'updater stock del T113 la flasha come una release Creality. L'applicazione stock 1.1.0.48 resta all'inizio dell'immagine come **boot shim**: esegue l'impostazione dei clock, poi salta a Kalico, linkato a `0x0800B000`.
- **Il loader Creality (`0x08000000`-`0x08002fff`) non viene mai scritto.** I file Creality si possono sempre riflashare con lo stesso updater.
- Entrambe le schede a 230400 baud (i bridge del T113 aprono le UART a quella velocità) e con gli `INITIAL_PINS` stock delle schede K2 Pro. La scheda nozzle ha un buffer TX seriale di 192 byte (la main: il default di 96).

Layout e script di build: [`config/k2/firmware/README.md`](https://github.com/MzTechnology97/kalico-k2pro/blob/k2-pro-openhost/config/k2/firmware/README.md).

## Perché

- **La cella di carico del nozzle diventa il `[load_cell_probe]` di Kalico.** Trova il vero punto di contatto, con analisi del tocco e nuovi tentativi; `PRTOUCH_HOME` e gli altri comandi `PRTOUCH_*` continuano a funzionare sopra di esso.
- **La cella di carico invia i dati all'host in continuo**, ed è ciò che serve alla [misura del pressure advance con la cella di carico](usage/printing.md#comandi-di-calibrazione) (`TEST_PRESSURE_ADVANCE`).
- **L'accelerometro del nozzle (LIS2DW) dà i suoi 1600 Hz pieni** con il protocollo `sensor_bulk` di Kalico.
- `z_align` nativo in millimetri reali, tunnel del motore E con numero di sequenza e il latch degli indirizzi dei motori come un solo comando MCU.

## Procurarsi le immagini

Due strade, entrambe finiscono in `~/k2oh-mcu-kalico/out` sull'host:

=== "Download (menu 44)"

    ```bash
    ./helper.sh t113 mcu-kalico download              # tag predefinito mcu-fw-2026.12.19
    ./helper.sh t113 mcu-kalico download <tag>
    ```

    Scarica le immagini pubblicate dalla [release `mcu-fw-2026.12.19` di kalico-k2pro](https://github.com/MzTechnology97/kalico-k2pro/releases/tag/mcu-fw-2026.12.19) e ne controlla lo SHA-256 con il suo `summary.json`. Sono le immagini che girano sulla stampante di riferimento dal 19/12/2026:

    | Scheda | File | SHA-256 |
    | --- | --- | --- |
    | Main (`mcu0_120_G32`) | `mcu0_120_G32-kal0_c5d_37a.bin` | `c0d3674cb44c4a4042d448b2711a6d7cf6717275c75ffe7060b5d6a50917539e` |
    | Nozzle (`noz0_130_G30`) | `noz0_130_G30-kal0_0f6_dac.bin` | `944d4351dd8ee0e59c86935a486b9815d6acd300bf3da9f04df2411eab76eb83` |

=== "Build (menu 41)"

    ```bash
    ./helper.sh t113 mcu-kalico build
    ```

    Copia dalla stampante i file stock di main e nozzle, compila Kalico da `~/klipper` con `scripts/k2_mcu_firmware.py` e impacchetta le due immagini. Installa `gcc-arm-none-eabi` se manca. Accetta solo file stock noti per SHA-256. Circa 20 s su un CM5. Non flasha nulla.

## Flash

1. Stampa finita, riscaldatori spenti, piatto libero.
2. Cambia la configurazione: in `printer.cfg` includi `macros/native_mcu.cfg` **al posto di** `macros/prtouch.cfg`, nello stesso punto. Il `config install` dell'helper copia il file senza includerlo. Con la configurazione del protocollo Creality Klipper non parte su questo firmware, e viceversa.
3. Flash:
   ```bash
   ./helper.sh t113 mcu-kalico flash     # menu 42
   ```
   Controlla lo SHA-256 delle immagini, mostra i rischi e chiede la conferma digitata `FLASH KALICO MCU` (`--yes` non la copre). Crea un set firmware `kalico-<main>-<nozzle>` nella libreria della stampante (il set stock con i due file sostituiti), lo mette in stage e lancia l'updater Creality tramite `mcu-fw apply`, che ferma Klipper solo a stampante ferma. Avvisa se `printer.cfg` non include `native_mcu.cfg`.
4. Avvia Klipper e controlla la console: entrambe le MCU riportano Kalico, `MOTOR_STATUS` è pronto, `QUERY_PROBE` risponde.
5. Imposta lo Z offset (sezione seguente), poi `G28`, un `PRTOUCH_HOME` e un primo layer.

`./helper.sh t113 mcu-kalico status` mostra l'ultima build o l'ultimo download e lo stato firmware della stampante.

Il controllo all'avvio dello slot B lancia l'updater Creality con il set **in stage**, che ora è il set Kalico, quindi le schede restano su Kalico ai riavvii. Avviare lo slot A, o mettere in stage una release Creality con `t113 mcu-fw update` (menu 31), riflasha i file Creality.

## Lo Z offset si sposta

Il PRTouch stock scattava con il nozzle che già premeva sul piatto; la sonda nativa trova il contatto reale. Il vecchio `[prtouch] z_offset` non è più usato: l'offset appartiene a `[load_cell_probe]`.

Sulla K2 Pro di riferimento `[load_cell_probe] z_offset = 0.040` (nel blocco `SAVE_CONFIG`; positivo = nozzle più basso) ha dato lo stesso primo layer del firmware stock, con gli offset dello slicer e dei filamenti invariati. Parti da lì e controlla il tuo primo layer. Togli dal blocco `SAVE_CONFIG` un'eventuale riga `#*# [prtouch] z_offset` rimasta.

L'impostazione della dilatazione termica resta dov'era, come `thermal_expansion` nella sezione `[prtouch]`, ora in `native_mcu.cfg` (vedi [Configurazione](reference/configuration.md#dilatazione-termica-del-prtouch-macrosprtouchcfg)).

## Tornare al firmware stock

```bash
./helper.sh t113 mcu-kalico restore    # menu 43
```

Mette in stage il set stock da cui era nato il set Kalico (o i file originali dello slot B) e lo flasha con l'updater Creality. Poi includi di nuovo `macros/prtouch.cfg` al posto di `native_mcu.cfg` e riavvia Klipper. Il loader non è mai stato toccato, quindi questa strada esiste sempre.

## Provato sulla K2 Pro di riferimento

Dal 19/12/2026 (flash a 230400, set `kalico-c5d37a-0f6dac`), in stampe di produzione:

| Controllo | Risultato |
| --- | --- |
| Avvio | Entrambe le MCU Kalico, avvio dei motori al primo tentativo, CS1237 a circa 1280 SPS, nessuna ritrasmissione dopo la connessione |
| `G28`, tunnel del motore E, caricamenti CFS, mesh Cartographer | Funzionano come con il firmware stock |
| `PRTOUCH_HOME` | Dispersione tra i tocchi 0,5-2 µm (stock: circa 2,5 µm), qualità del tocco 89-95 % |
| Torsione dell'asse X con la cella di carico nativa | Uguale a quella stock entro 4 µm |
| Primo layer | `z_offset 0.040`, come lo stock; una stampa di 782 layer il 19/12/2026, stampe quotidiane da allora |
| Accelerometro | `SHAPER_CALIBRATE` e test delle cinghie mentre la cella di carico trasmette: il 23/12/2026, 10 prove, 1,84 milioni di campioni LIS2DW a 1602/s, un solo pacchetto da 8 campioni perso in tutto |

Non ancora provati: `z_align` nativo (spento sulla stampante di riferimento, che lavora con un UPS) e `mcu-kalico restore`.

## Limiti noti

- **Solo schede K2 Pro**: main `mcu0_120` (F012). La scheda main della K2 Plus ha altri pin iniziali.
- **230400 baud.** 312500 richiederebbe una modifica ai bridge del T113 e non serve.
- **Buffer TX da 192 sulla scheda nozzle.** La cella di carico trasmette sempre e divide il collegamento del nozzle con il LIS2DW. Con il default di 96 byte si perdono interi pacchetti dell'accelerometro durante i test di risonanza (visto su una K2 Plus con una build precedente di Jacob). Le immagini pubblicate e la configurazione di build K2 Pro hanno già 192.
- **L'SPI hardware per il LIS2DW è facoltativo.** In `[lis2dw]` sostituisci le tre righe `spi_software_*_pin` con `spi_bus: spi1` (pin PA6/PA7/PA5) e lascia `cs_pin` e `spi_speed` come sono. Quasi dimezza il carico della MCU nozzle mentre l'accelerometro trasmette: `mcu_awake` 0,48 invece di 0,91 con l'SPI software (0,305 a riposo), misurato il 24/12/2026 a 1600 Hz con la cella di carico che trasmette. Nessuna delle due acquisizioni (18,7 s ciascuna) ha avuto campioni mancanti o ritrasmissioni: a evitare le perdite è il buffer TX da 192 byte. Il firmware nozzle di Creality non ha l'SPI hardware, quindi il `sensors.cfg` predefinito tiene le righe software; rimettile prima di tornare al firmware stock.
- **Z si ferma via trsync.** La cella di carico è sulla MCU nozzle e il motore Z sulla MCU main, quindi un tocco del nozzle ferma Z tramite Klippy attraverso i due collegamenti, non con il filo stock. Se l'homing fallisce con `Communication timeout during homing`, alza `multi_mcu_trsync_timeout` in `[danger_options]` (default 0.025 s).
- Dopo un riavvio di Klipper mentre il nozzle trasmette, alla connessione vengono contati alcuni byte non validi. Sono innocui.
