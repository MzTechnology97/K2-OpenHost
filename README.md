# K2-OpenHost

**English** · [Italiano](#italiano)

K2-OpenHost runs **Kalico, Moonraker and Mainsail** for a **Creality K2 Pro** on an external Linux host, for example a Raspberry Pi 5 or CM5. The printer keeps its electronics and its own screen; its T113 board becomes a USB bridge and never loses the original system.

> [!WARNING]
> **For experienced users only. Use at your own risk.** K2-OpenHost voids the manufacturer's warranty and can damage the printer beyond repair, brick its firmware or, in case of malfunction, cause a fire. The authors accept no liability for damage to property or persons. Never leave the printer unattended while the external host controls it. Read the [disclaimer and hardware limitations](docs/en/DISCLAIMER.md) before using any of these tools.

## Start here

**The guide is the wiki: [mztechnology97.github.io/K2-OpenHost](https://mztechnology97.github.io/K2-OpenHost/)**

| Step | Page |
| --- | --- |
| 1. What you need: printer, host, cables, what stops working | [Requirements](https://mztechnology97.github.io/K2-OpenHost/getting-started/requirements/) |
| 2. Install the host with the helper script | [Prepare the host](https://mztechnology97.github.io/K2-OpenHost/installation/host/) |
| 3. Install slot B on the printer; slot A stays as it was | [Prepare the printer](https://mztechnology97.github.io/K2-OpenHost/installation/printer/) |
| 4. Checks, calibration and the first supervised print | [First start](https://mztechnology97.github.io/K2-OpenHost/installation/first-start/) |

On the host:

```bash
sudo apt update && sudo apt install -y git
git clone https://github.com/MzTechnology97/k2-openhost-installer-helper.git ~/k2-openhost-installer-helper
~/k2-openhost-installer-helper/helper.sh
```

## Status

The reference K2 Pro, with a CM5 host and one CFS, prints every day on K2-OpenHost. The modified CFS firmware, the OrcaSlicer 2.5 plugin and Kalico's own MCU firmware are experimental. What has been verified, with dates, and what is still open: [test status](docs/en/TEST_STATUS.md). What comes next: [roadmap](docs/en/ROADMAP.md).

With the T113 in USB gadget mode the printer's external USB port and the nozzle camera do not work, and the chamber camera must be rewired to the host ([details](docs/en/DISCLAIMER.md#hardware-limitations-in-openhost-mode)).

## Repositories

| Repository | What it is |
| --- | --- |
| [K2-OpenHost](https://github.com/MzTechnology97/K2-OpenHost) | This wiki, the release manifest, the [OrcaSlicer plugin and profiles](tools/orcaslicer) |
| [k2-openhost-installer-helper](https://github.com/MzTechnology97/k2-openhost-installer-helper) | The script that installs, checks, updates and backs up everything |
| [k2-openhost-t113-bootstrap](https://github.com/MzTechnology97/k2-openhost-t113-bootstrap) | The slot B system for the printer's T113 board |
| [kalico-k2pro](https://github.com/MzTechnology97/kalico-k2pro) | Kalico with the K2 Pro modules and the printer profile (`config/k2`), branch `k2-pro-openhost` |
| [mainsail-k2openhost](https://github.com/MzTechnology97/mainsail-k2openhost) | Mainsail with the CFS and motors panels |
| [helixscreen](https://github.com/MzTechnology97/helixscreen) | HelixScreen for the printer's own screen |
| [ha-k2-openhost](https://github.com/MzTechnology97/ha-k2-openhost) | Home Assistant integration and card for the CFS |
| [k2-motor-tuning](https://github.com/MzTechnology97/k2-motor-tuning) | Tuning of the closed-loop X/Y motors (early development) |
| [k2-cfs-rfid-tools](https://github.com/MzTechnology97/k2-cfs-rfid-tools) | Experimental CFS firmware and RFID tools |
| [k2-openhost-firmware-tools](https://github.com/MzTechnology97/k2-openhost-firmware-tools) | Read-only inventory of the boards' firmware |

How they fit together: [architecture](docs/en/ARCHITECTURE.md).

## Releases

The component branches move with every merge. [`releases/stable.json`](releases/stable.json) lists the commits validated together on the reference printer and the firmware they were tested with. `./helper.sh release status` compares a host with it and `./helper.sh release apply` brings the host to it ([releases](releases/README.md)).

## Credits

K2-OpenHost builds on **Klipper**, **Kalico** (KalicoCrew), **Jacob10383 / Jacobean** (Kalico for the K2, the K2 extras and the CFS workflow), **jamincollins** (k2-improvements), **CrealityOfficial** (public K2 Klipper sources), **luketot** (K2 Pro configuration), **Moonraker**, **Mainsail**, **HelixScreen** (prestonbrown), **Cartographer3D**, **Klippain Shake&Tune**, **klipper-virtual-pins** (pedrolamas), **HimAndRobot**, **grant0013**, **gitstonelabs** and other public K2 and CFS research. It does not claim authorship of code or discoveries from those projects: [credits and references](docs/en/REFERENCES.md).

---

## Italiano

K2-OpenHost esegue **Kalico, Moonraker e Mainsail** di una **Creality K2 Pro** su un host Linux esterno, per esempio un Raspberry Pi 5 o un CM5. La stampante mantiene la sua elettronica e il suo schermo; la sua scheda T113 diventa un bridge USB e non perde mai il sistema originale.

> [!WARNING]
> **Solo per utenti esperti. Uso a proprio rischio.** K2-OpenHost invalida la garanzia del produttore e può danneggiare la stampante in modo irreparabile, mandare il firmware in brick o, in caso di malfunzionamento, causare un incendio. Gli autori non sono responsabili di danni a cose o a persone. Non lasciare mai la stampante senza sorveglianza mentre è comandata dall'host esterno. Leggi l'[esclusione di responsabilità e i limiti hardware](docs/it/DISCLAIMER.md) prima di usare questi strumenti.

### Da dove iniziare

**La guida è la wiki: [mztechnology97.github.io/K2-OpenHost/it](https://mztechnology97.github.io/K2-OpenHost/it/)**

| Passo | Pagina |
| --- | --- |
| 1. Cosa serve: stampante, host, cavi, cosa smette di funzionare | [Requisiti](https://mztechnology97.github.io/K2-OpenHost/it/getting-started/requirements/) |
| 2. Installare l'host con lo script helper | [Preparare l'host](https://mztechnology97.github.io/K2-OpenHost/it/installation/host/) |
| 3. Installare lo slot B sulla stampante; lo slot A resta com'era | [Preparare la stampante](https://mztechnology97.github.io/K2-OpenHost/it/installation/printer/) |
| 4. Controlli, calibrazione e prima stampa sorvegliata | [Primo avvio](https://mztechnology97.github.io/K2-OpenHost/it/installation/first-start/) |

I comandi sono gli stessi della sezione [Start here](#start-here).

### Stato

La K2 Pro di riferimento, con un host CM5 e una CFS, stampa ogni giorno su K2-OpenHost. Il firmware modificato della CFS, il plugin per OrcaSlicer 2.5 e il firmware MCU di Kalico sono sperimentali. Cosa è stato verificato, con le date, e cosa manca: [stato dei test](docs/it/TEST_STATUS.md). I prossimi passi: [roadmap](docs/it/ROADMAP.md).

Con la T113 in modalità USB gadget la porta USB esterna della stampante e la telecamera dell'ugello non funzionano, e la telecamera della camera va ricablata all'host ([dettagli](docs/it/DISCLAIMER.md#limiti-hardware-in-modalità-openhost)).

I repository sono elencati [qui sopra](#repositories); come si combinano è nella pagina [architettura](docs/it/ARCHITECTURE.md). Release: [`releases/stable.json`](releases/stable.json), con `./helper.sh release status` e `release apply`. Riconoscimenti: [crediti e riferimenti](docs/it/REFERENCES.md).
