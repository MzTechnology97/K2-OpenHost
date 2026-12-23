# Architettura K2-OpenHost

Aggiornato: **24 dicembre 2026**. [English](../en/ARCHITECTURE.md)

K2-OpenHost mantiene l'elettronica originale della **Creality K2 Pro** e sposta Kalico su un host Linux esterno. La scheda T113 della stampante tiene lo schermo e porta i tre bus originali all'host. Per un'introduzione semplice leggi [Come funziona](getting-started/how-it-works.md); questa pagina raccoglie le scelte di progetto.

```text
LCD + touch della K2
    |
Allwinner T113, slot B (Linux di Creality + programmi K2-OpenHost)
    |-- HelixScreen, k2oh-ctl
    |-- USB gadget, tre funzioni Generic Serial
    |-- ttyGS0 <-> ttyS2  Main MCU
    |-- ttyGS1 <-> ttyS3  Nozzle MCU
    `-- ttyGS2 <-> ttyS5  RS-485: CFS, motori X/Y
           |
           | Micro-USB di servizio, USB 2.0 High-Speed
           v
Host Linux esterno (riferimento: Raspberry Pi CM5)
    |-- Kalico (kalico-k2pro, branch k2-pro-openhost)
    |-- Moonraker, Mainsail K2-OpenHost, Crowsnest
    `-- USB diretto: Cartographer (opzionale), telecamera della camera
```

## Trasporto

| Dispositivo sull'host | Gadget T113 | UART T113 | Destinazione |
| --- | --- | --- | --- |
| `/dev/k2-main` | `ttyGS0` | `ttyS2` | Main MCU |
| `/dev/k2-nozzle` | `ttyGS1` | `ttyS3` | Nozzle MCU |
| `/dev/k2-rs485` | `ttyGS2` | `ttyS5` | RS-485: CFS e motori X/Y closed-loop |
| `/dev/k2-cartographer` | - | - | Cartographer, collegato all'host |

- I tre canali vanno a 230400 baud in un unico gadget composito. I nomi `/dev/k2-*` vengono da una regola udev e sono gli stessi sullo slot A e sullo slot B.
- I bridge sono **trasparenti ai byte**: un processo per bus, nessuna interpretazione sulla T113. Ogni estremo può essere aperto da un solo processo; un secondo lettore si prende dei byte ([USB gadget](USB_GADGET.md), [Bridge USB](USB_BRIDGE.md)).
- I comandi GPIO non passano mai dai tre canali. Le linee di servizio della T113 (alimentazione delle MCU, buzzer) si raggiungono con `k2oh-ctl` via rete ([GPIO della T113](T113_GPIO.md)).

## Scelte di progetto

| Scelta | Perché |
| --- | --- |
| La T113 ha un sistema suo nello **slot B** | Lo slot A resta come lo ha fatto Creality, e spegnere e riaccendere durante un avvio di prova ci torna ([Bootstrap della T113](T113_BOOTSTRAP.md)). |
| Sulle schede resta il firmware MCU di Creality | Il trasporto non richiede flash. Il [firmware MCU di Kalico](KALICO_MCU.md) è un'opzione sperimentale. |
| Cartographer sulla USB dell'host | Un multiplexer sul terzo canale gadget ne trasportava i dati, ma i reset e un bridge duplicato lo rendevano fragile. |
| Le protezioni della CFS stanno nel livello CFS | I motori usano lo stesso bus RS-485: bloccare il trasporto fermerebbe anche loro. |
| Klipper aspetta i canali all'avvio | L'host parte prima o dopo la stampante. Il controllo all'avvio aspetta, e l'avvio dei motori riprova. |
| Le estensioni K2 stanno in un posto solo | Le estensioni di Jacob10383 e le modifiche per la K2 Pro si mantengono solo in `kalico-k2pro`; le novità upstream si confrontano con i suoi repository. |

## Repository

| Repository | Ruolo |
| --- | --- |
| [K2-OpenHost](https://github.com/MzTechnology97/K2-OpenHost) | Questa wiki, il manifest delle release, plugin e profili di OrcaSlicer |
| [k2-openhost-installer-helper](https://github.com/MzTechnology97/k2-openhost-installer-helper) | Installa e mantiene l'host, installa il lato T113 via SSH |
| [k2-openhost-t113-bootstrap](https://github.com/MzTechnology97/k2-openhost-t113-bootstrap) | Il sistema dello slot B: gadget, bridge, `k2oh-ctl`, strumenti per i firmware |
| [kalico-k2pro](https://github.com/MzTechnology97/kalico-k2pro) | Kalico con le estensioni per la K2 Pro e il profilo della stampante (`config/k2`) |
| [mainsail-k2openhost](https://github.com/MzTechnology97/mainsail-k2openhost) | Mainsail con i pannelli della CFS e dei motori |
| [helixscreen](https://github.com/MzTechnology97/helixscreen) | HelixScreen per lo schermo della stampante |
| [ha-k2-openhost](https://github.com/MzTechnology97/ha-k2-openhost) | Integrazione e scheda della CFS per Home Assistant |
| [k2-motor-tuning](https://github.com/MzTechnology97/k2-motor-tuning) | Regolazione dei motori X/Y closed-loop (sviluppo iniziale) |
| [k2-cfs-rfid-tools](https://github.com/MzTechnology97/k2-cfs-rfid-tools) | Firmware sperimentale della CFS e strumenti RFID |
| [k2-openhost-firmware-tools](https://github.com/MzTechnology97/k2-openhost-firmware-tools) | Inventario in sola lettura dei firmware delle schede |

I componenti di terze parti si usano senza modifiche: il [plugin Cartographer3D](https://github.com/Cartographer3D/cartographer3d-plugin) ufficiale, [Klippain Shake&Tune](https://github.com/Frix-x/klippain-shaketune), [moonraker-timelapse](https://github.com/mainsail-crew/moonraker-timelapse), [klipper-virtual-pins](https://github.com/pedrolamas/klipper-virtual-pins).

## Modello di sicurezza

- Le uscite dei riscaldatori hanno un `max_duration` di 3 s: una MCU che non riceve più aggiornamenti le spegne.
- Un collegamento Main o Nozzle perso manda Klipper in shutdown in circa 5 s; un collegamento RS-485 perso mette in pausa la stampa ([Perdita del collegamento seriale](SERIAL_LINK_LOSS.md)).
- L'arresto di emergenza taglia anche l'alimentazione delle MCU (`estop_on_shutdown: m112`).
- Aggiornamenti, riavvii, cambi di slot e flash dei firmware vengono rifiutati durante una stampa.

Cosa è stato verificato sulla stampante, con le date, è nello [stato dei test](TEST_STATUS.md). OpenHost invalida la garanzia e comporta rischi: leggi l'[esclusione di responsabilità](DISCLAIMER.md).
