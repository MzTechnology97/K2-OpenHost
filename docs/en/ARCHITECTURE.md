# K2-OpenHost architecture

Updated: **2026-12-24**. [Italiano](../it/ARCHITECTURE.md)

K2-OpenHost keeps the original electronics of the **Creality K2 Pro** and moves Kalico to an external Linux host. The printer's T113 board keeps the screen and carries the three original buses to the host. For a plain introduction read [How it works](getting-started/how-it-works.md); this page holds the design decisions.

```text
K2 LCD + touch
    |
Allwinner T113, slot B (Creality's Linux + K2-OpenHost programs)
    |-- HelixScreen, k2oh-ctl
    |-- USB gadget, three Generic Serial functions
    |-- ttyGS0 <-> ttyS2  Main MCU
    |-- ttyGS1 <-> ttyS3  Nozzle MCU
    `-- ttyGS2 <-> ttyS5  RS-485: CFS, X/Y motors
           |
           | service Micro-USB, USB 2.0 High-Speed
           v
External Linux host (reference: Raspberry Pi CM5)
    |-- Kalico (kalico-k2pro, branch k2-pro-openhost)
    |-- Moonraker, Mainsail K2-OpenHost, Crowsnest
    `-- direct USB: Cartographer (optional), chamber camera
```

## Transport

| Host device | T113 gadget | T113 UART | Target |
| --- | --- | --- | --- |
| `/dev/k2-main` | `ttyGS0` | `ttyS2` | Main MCU |
| `/dev/k2-nozzle` | `ttyGS1` | `ttyS3` | Nozzle MCU |
| `/dev/k2-rs485` | `ttyGS2` | `ttyS5` | RS-485: CFS and closed-loop X/Y motors |
| `/dev/k2-cartographer` | - | - | Cartographer, plugged into the host |

- The three channels run at 230400 baud through one composite gadget. The `/dev/k2-*` names come from a udev rule and are the same on slot A and slot B.
- The bridges are **byte-transparent**: one process per bus, no parsing on the T113. Exactly one process may open each end; a second reader steals bytes ([USB gadget](USB_GADGET.md), [USB bridge](USB_BRIDGE.md)).
- GPIO commands never travel on the three channels. The T113's service lines (MCU power rail, buzzer) are reached through `k2oh-ctl` over the network ([T113 GPIOs](T113_GPIO.md)).

## Design decisions

| Decision | Why |
| --- | --- |
| The T113 runs a system of its own in **slot B** | Slot A stays as Creality made it, and a power cycle during a trial boot goes back to it ([T113 bootstrap](T113_BOOTSTRAP.md)). |
| Creality's MCU firmware stays on the boards | The transport needs no flashing. [Kalico's own MCU firmware](KALICO_MCU.md) is an experimental option. |
| Cartographer on the host's own USB | A multiplexer on the third gadget channel carried its data, but resets and a duplicate bridge made it fragile. |
| CFS protections live in the CFS layer | The motors share the same RS-485 bus: blocking the transport would stop them too. |
| Klipper waits for the channels at boot | The host starts faster or slower than the printer. The start gate waits, and the motor start-up retries. |
| The K2 extras are kept in one place | Jacob10383's extras and the K2 Pro changes are maintained only in `kalico-k2pro`; upstream changes are reviewed against his repositories. |

## Repositories

| Repository | Role |
| --- | --- |
| [K2-OpenHost](https://github.com/MzTechnology97/K2-OpenHost) | This wiki, the release manifest, the OrcaSlicer plugin and profiles |
| [k2-openhost-installer-helper](https://github.com/MzTechnology97/k2-openhost-installer-helper) | Installs and maintains the host, installs the T113 side over SSH |
| [k2-openhost-t113-bootstrap](https://github.com/MzTechnology97/k2-openhost-t113-bootstrap) | The slot B system: gadget, bridges, `k2oh-ctl`, firmware tools |
| [kalico-k2pro](https://github.com/MzTechnology97/kalico-k2pro) | Kalico with the K2 Pro extras and the printer profile (`config/k2`) |
| [mainsail-k2openhost](https://github.com/MzTechnology97/mainsail-k2openhost) | Mainsail with the CFS and motors panels |
| [helixscreen](https://github.com/MzTechnology97/helixscreen) | HelixScreen for the printer's own screen |
| [ha-k2-openhost](https://github.com/MzTechnology97/ha-k2-openhost) | Home Assistant integration and card for the CFS |
| [k2-motor-tuning](https://github.com/MzTechnology97/k2-motor-tuning) | Tuning of the closed-loop X/Y motors (early development) |
| [k2-cfs-rfid-tools](https://github.com/MzTechnology97/k2-cfs-rfid-tools) | Experimental CFS firmware and RFID tools |
| [k2-openhost-firmware-tools](https://github.com/MzTechnology97/k2-openhost-firmware-tools) | Read-only inventory of the boards' firmware |

Third-party components are used unchanged: the official [Cartographer3D plugin](https://github.com/Cartographer3D/cartographer3d-plugin), [Klippain Shake&Tune](https://github.com/Frix-x/klippain-shaketune), [moonraker-timelapse](https://github.com/mainsail-crew/moonraker-timelapse), [klipper-virtual-pins](https://github.com/pedrolamas/klipper-virtual-pins).

## Safety model

- Heater outputs have a 3 s `max_duration`: an MCU that stops getting updates switches them off.
- A lost Main or Nozzle link shuts Klipper down in about 5 s; a lost RS-485 link pauses the print ([Serial link loss](SERIAL_LINK_LOSS.md)).
- An emergency stop also cuts the MCU power rail (`estop_on_shutdown: m112`).
- Updates, restarts, slot switches and firmware flashing are refused during a print.

What has been verified on the printer, with dates, is in the [test status](TEST_STATUS.md). OpenHost voids the warranty and carries risks: read the [disclaimer](DISCLAIMER.md).
