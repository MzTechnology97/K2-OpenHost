# Pulizia dell'ugello

Aggiornato: **23 dicembre 2026**.

La K2 Pro pulisce l'ugello sul retro del piatto: spurga nel cestino (lo scivolo a sinistra) e strofina la punta sul pad in silicone accanto. Il codice CFS di Kalico (`[box]` in `macros/box.cfg`) e `START_PRINT` decidono quando.

## Quando viene pulito l'ugello

| Quando | Cosa |
| --- | --- |
| `START_PRINT` | Una pulizia a caldo alla temperatura di stampa − 10 °C, un'altra a 175 °C mentre l'ugello si raffredda (residui ancora morbidi, poco gocciolamento) e un'ultima alla temperatura di tastatura (140 °C) prima che l'ugello tocchi il piatto. Vedi [Stampare](printing.md#cosa-fa-start_print) |
| Caricamento e spurgo CFS | Ogni spurgo va a blocchi di al massimo 100 mm, ognuno seguito da flush-pulizia-strappo. Anche uno spurgo o un prime corto ha almeno **due** blocchi, così viene pulito anche il gocciolamento dopo il primo strappo (kalico-k2pro #125) |
| Scaricamento CFS (`BOX_UNLOAD`, lo scaricamento di HelixScreen) | Se il riscaldatore è stato usato, l'ugello viene pulito **prima** di spegnerlo: il moncone tagliato che gocciola sopra il cestino non resta più sulla punta (kalico-k2pro #125) |
| `NOZZLE_CLEAN` / `BOX_NOZZLE_CLEAN` | A mano o dalle macro: cestino, poi pad, con velocità e accelerazione ridotte |
| `PAUSE` | Retrazione, strofinata, pulizia e parcheggio al cestino |

Ogni pulizia passa sul pad `clean_pad_passes` volte (2 nel profilo). Un caricamento dura circa 10 s in più che con una sola pulizia.

## Mod del cestino con il wiper H2D

La K2 Pro di riferimento usa una mod di terze parti, **"pulizia ugello k2 plus"** di **MamIDA** ([Creality Cloud](https://www.crealitycloud.com/it/model-detail/k2-plus-nozzle-clean), licenza [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)): parti stampate al cestino che reggono un **wiper nero in silicone della Bambu Lab H2D** tra il cestino e un **pad grigio in silicone a griglia**. Scarica le parti da stampare dalla sua pagina su Creality Cloud; il progetto è del suo autore. K2-OpenHost fornisce solo la sequenza di pulizia e le opzioni di `box.cfg` per usarla (kalico-k2pro #126).

![La testina sopra il cestino, wiper nero e pad grigio a destra](../../images/hardware/h2d-wiper-mod-overview.jpg){ width="260" }

![Da davanti: cestino a sinistra, leva dello sportello, wiper nero H2D, pad grigio a griglia a destra](../../images/hardware/h2d-wiper-mod-front.jpg){ width="560" }

![Dall'alto: leva dello sportello, wiper nero, pad grigio](../../images/hardware/h2d-wiper-mod-top.jpg){ width="560" }

Misure sulla stampante di riferimento (a freddo, testina mossa a mano): wiper nero circa X138-154 (centro X146), a Y332 (il limite dell'asse); pad grigio circa X155-170. La leva dello sportello del cestino, dietro a sinistra, viene spinta solo dalla fila posteriore: a Y332 X133 è libera.

### Cosa ci fa Kalico

Da [kalico-k2pro #126](https://github.com/MzTechnology97/kalico-k2pro/pull/126):

- **`NOZZLE_CLEAN`** strofina tutto il pad grigio, poi raschia sul wiper nero, più lento e su file da 1 mm (Y332, 331, 330). Solo la fila posteriore arriva al cestino e muove la leva dello sportello; le file davanti si fermano a X134. Poi 3 passate avanti e indietro e 3 piccoli cerchi al centro del wiper, e un'ultima passata verso il cestino, che butta i residui nello scivolo.
- **Strappi dello spurgo**: retrazione di 3 mm prima della strofinata (con 1,2 mm il PETG a 245 °C continuava a gocciolare), strofinata con la coda ancora morbida, poi raffreddamento con la ventola pezzo sopra il cestino, punta libera.
- **Parcheggio sul pad** (`clean_pad_park`): fuori dalla stampa, quando il riscaldatore si spegne dopo un caricamento, uno scaricamento o un flush, l'ugello retrae 3 mm e si appoggia sul pad grigio con la ventola pezzo accesa finché non scende sotto i 60 °C. Finché è sopra i 170 °C fa piccoli cerchi sul pad, così i residui morbidi vengono via prima di indurire. Una stampa o un'altra operazione lo libera subito.

| Strappo dello spurgo sopra il cestino | Parcheggio sul pad |
| --- | --- |
| ![L'ugello sopra lo scivolo del cestino con il filo dello spurgo](../../images/hardware/h2d-wiper-mod-wastebin.jpg){ width="220" } | ![L'ugello appoggiato sul pad grigio mentre si raffredda](../../images/hardware/h2d-wiper-mod-park.jpg){ width="220" } |

Risultato sulla stampante di riferimento (PETG Sunlu Matte a 245 °C, 22-23/12/2026): l'ugello esce pulito o quasi pulito dopo ogni caricamento e scaricamento, dove prima si formava un anello di PETG sul cono. Uno scaricamento con parcheggio dura circa 44 s, un caricamento circa 119 s. Tastatura dopo un caricamento: qualità del tocco 89-94 %, range 1,1 µm.

### Configurazione

Il profilo K2 Pro (`config/k2/macros/box.cfg`) e la configurazione di riferimento la attivano. Nella sezione `[box]` di `macros/box.cfg`:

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

Misura il tuo wiper e il tuo pad prima di copiare le posizioni: una parte stampata può stare qualche millimetro più in là. Dopo la modifica riavvia Klipper, a stampante ferma.

Il `config install` dell'helper non sovrascrive un `box.cfg` che hai modificato: salva la versione del profilo come `box.cfg.k2oh-new`, quindi prendi queste righe da lì.

### Senza la mod

Tutte le nuove opzioni hanno come default il comportamento di prima. Con il cestino stock togli `clean_scraper_front_y`, `clean_scraper_velocity`, `clean_wiper_center_x`, `clean_pad_park` e `clean_scraper_left_x` (oppure imposta `clean_pad_park: False`) e rimetti `clean_pad_right_x: 165`.
