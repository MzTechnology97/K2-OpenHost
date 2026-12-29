# Roadmap di K2-OpenHost

Aggiornata il 24/12/2026.

## Fatto

- Kalico, Moonraker e Mainsail sull'host esterno, con i tre bus della K2 Pro portati attraverso il gadget USB della T113.
- Movimento, motori a circuito chiuso, PRTouch, riscaldatori, test delle risonanze e il cicalino originale dall'host.
- La CFS in pieno funzionamento: RFID (tag Creality, Bambu e altri MIFARE), libreria filamenti, filamento residuo, mappatura automatica, cambio a fine bobina, caricamento della bobina esterna, notifiche.
- Cartographer via USB diretto in modalità mista con il PRTouch.
- Il sistema dello slot B della T113: avvio senza i servizi di Creality, bridge, aggiornamento del firmware delle MCU, ritorno allo slot A.
- HelixScreen sullo schermo della stampante con il fork K2-OpenHost, con un'interfaccia sua per la CFS e la stampa.
- Lo script helper, il manifest delle release e il sito della documentazione.
- Uso quotidiano in produzione sulla stampante di riferimento dal 21/10/2026.
- Sincronizzazione di dicembre 2026 con il Kalico di KalicoCrew: tastatura con cella di carico, calibrazione di `z_thermal_adjust`, la rielaborazione di G-code e tastatura, la compensazione della torsione basata su mesh di Kalico (tenuta come una breve linea a ogni avvio stampa).
- Il firmware di Kalico per la MCU principale e dell'ugello, come opzione sperimentale con un'immagine pubblicata e un ritorno al firmware Creality.
- L'API dei parametri per i motori X/Y a circuito chiuso e il plugin [k2-motor-tuning](https://github.com/MzTechnology97/k2-motor-tuning).
- Misura del pressure advance con la cella di carico e pressure advance adattivo (sperimentali).
- La pulizia dell'ugello per la mod del cestino con il wiper H2D.
- Un heat soak automatico e una mesh ibrida (scansione del Cartographer corretta con i contatti dell'ugello) all'avvio della stampa.
- L'installazione completa dell'helper su sistemi Debian 12 e 13 puliti, ripetuta dalla CI a ogni modifica e ogni settimana.

## Prossimi passi

- **HelixScreen 1.0.6-k2oh.12**, sulla stampante di riferimento dal 2 novembre 2026: le verifiche sullo schermo del [piano dei test](HARDWARE_TEST_PLAN.md) (T6). Il fork ha una sua [roadmap](https://github.com/MzTechnology97/helixscreen/blob/k2-openhost/docs/k2-openhost/ROADMAP.md).
- **Le prove di stampa che mancano**: una stampa a due colori, una pausa con cambio di slot, la ripresa dopo un'interruzione di corrente su una stampante senza UPS, il Cartographer come unica sonda.
- **Firmware della CFS**: R4 fino all'esaurimento completo di una bobina, poi decidere se sostituisce R3 come riferimento.
- **Una seconda stampante**: tutto il percorso, host nuovo e slot B compresi, seguendo solo la documentazione.
- **Firmware MCU Kalico**: `z_align` nativo e un ripristino ai file Creality sull'hardware, prima che smetta di essere sperimentale.
- **k2-motor-tuning**: il giro in un clic e la ricerca dei limiti sull'hardware.

## Non previsto

- Rendere predefinito il firmware MCU Kalico: il firmware Creality resta la base supportata.
- Sostituire elettronica della K2 che funziona.
- Pubblicare identificativi privati della CFS o dati RFID.
- Dare per scontato che la K2 Plus si comporti come la K2 Pro.
