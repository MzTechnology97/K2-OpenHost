# Parametri e taratura dei motori

Aggiornato: **23 dicembre 2026**. [English](../en/MOTOR_TUNING.md)

I motori X, Y ed E della K2 Pro sono servo-stepper closed-loop: ognuno ha il suo controller (MOT2) sul bus RS-485, con anelli di posizione, velocità e corrente, un osservatore e soglie di protezione. Il `motor_control` di Kalico ne legge tutti i parametri e può scrivere nella loro RAM un breve elenco di parametri di taratura di X/Y.

!!! warning
    Parametri dei motori sbagliati possono far fallire l'homing o mandare in errore i motori. Tutto ciò che segue è per utenti esperti; cambia un valore alla volta, con la stampante ferma e il piatto libero.

## API dei parametri dei motori

Da [kalico-k2pro #121](https://github.com/MzTechnology97/kalico-k2pro/pull/121) e [#122](https://github.com/MzTechnology97/kalico-k2pro/pull/122). Riferimento completo: [K2 Pro motor parameter API](https://github.com/MzTechnology97/kalico-k2pro/blob/k2-pro-openhost/docs/K2_MOTOR_PARAM_API.md) (in inglese).

- **Letture** di ogni parametro su X, Y ed E, da RAM e flash: `MOTOR_PARAM_GET`, `MOTOR_PARAM_DUMP`.
- **Scritture** con `MOTOR_PARAM_SET`, solo in RAM, solo su X e Y, solo parametri della lista ammessa, dentro limiti controllati dall'host (il firmware del motore non controlla alcun intervallo). Guadagni dell'anello di corrente, poli dell'osservatore, `leso_z3k` e deflussaggio richiedono `EXPERIMENTAL=1`. L'API non scrive mai la flash del motore, non la riporta mai ai valori di fabbrica e non tocca mai le impostazioni di protezione.
- **Rifiutate** durante una stampa o una pausa, durante l'homing, con un errore motore o con i motori non pronti. Una scrittura aspetta la fine dei movimenti.
- **Prima il backup**: la prima scrittura su un asse dopo un avvio di Kalico salva un dump completo RAM + flash in `motor_params/` accanto a `printer.cfg`. Senza backup, nessuna scrittura.
- **Rifai l'homing dopo una scrittura**: il controller si reinizializza, quindi X e Y perdono lo stato di homing (`motor_control.params.rehome_pending`). Lancia `G28 X Y`.
- **Annullare**: `MOTOR_PARAM_RESTORE` riscrive i valori di avvio (l'override di `[motor_control]`, altrimenti il valore nella flash del motore); lo fa anche uno spegnimento. Un semplice riavvio di Kalico riscrive solo i parametri che hanno un override.
- **Tenere un valore**: mettilo in `[motor_control]` (`macros/motor_control.cfg`) come `<asse>_<chiave del parametro>: <valore>`, per esempio `x_controller_pos_loop_pid_param_kp: 280`, e riavvia. `SAVE_CONFIG` non copre `[motor_control]`.
- **Telemetria**: `MOTOR_TELEMETRY_START` / `STOP` campionano i segnali dei controller in un CSV in `/tmp`, solo fuori dalle stampe.
- Tabelle per il firmware dei motori `mot2_002_071` (versione parametri 583) e `mot2_002_081` (587, quello della K2 Pro di riferimento su X, Y ed E). Ogni altra versione si può leggere ma non scrivere.

I comandi sono elencati in [Comandi G-code](GCODE_COMMANDS.md#7-motori-closed-loop-stato-e-manutenzione). Il pannello motori di Mainsail e gli override di avvio non cambiano.

### Guadagni morbidi dell'anello di velocità durante l'homing X/Y

La K2 fa l'homing di X e Y sullo stallo del motore. Un anello di velocità più rigido insegue meglio, ma fa scattare prima il rilevatore di stallo: sulla stampante di riferimento l'homing di X falliva con `spd_kp` 0.06. I guadagni morbidi per l'homing, facoltativi, separano le due cose:

```ini
[motor_control]
x_controller_spd_loop_pid_param_kp: 0.06
x_homing_spd_kp: 0.032
y_controller_spd_loop_pid_param_kp: 0.06
y_homing_spd_kp: 0.032
```

- Spenti se assenti. Ogni opzione richiede l'override di avvio dello stesso parametro su quell'asse.
- Ogni `G28` che fa l'homing di X o Y scrive il valore morbido subito prima dell'homing e rimette il valore normale subito dopo, anche quando l'homing fallisce o viene interrotto. Lo stato di homing resta. Un homing solo di Z non scrive nulla.
- Con l'opzione, `MOTOR_PARAM_SET` accetta `spd_kp` fino a 0.08 su quell'asse (0.06 senza).
- Costo: `G28 X Y` ha impiegato 5,23 s invece di 3,96 s.

Provato il 20/12/2026 con `spd_kp` 0.06: 20 `G28 X Y` su 20, nessun errore. La stampante di riferimento lavora con `spd_kp` 0.05 senza l'opzione.

## k2-motor-tuning

[**k2-motor-tuning**](https://github.com/MzTechnology97/k2-motor-tuning) è un plugin Kalico separato, con una pagina web nella barra laterale di Mainsail, costruito sull'API qui sopra. Misura i motori X/Y con l'accelerometro del nozzle, confronta valori dei parametri in coppie A/B in ordine casuale, tiene i migliori in `[motor_control]` (dopo un backup del file) e verifica il risultato contro i valori stock. Il metodo segue [klipper-phase-correction](https://github.com/tetsu97/klipper-phase-correction), che fa lo stesso per i driver Trinamic e non può funzionare sui controller dei motori della K2.

- Installazione: clonalo in `~`, lancia `./k2-motor-tuning/install.sh` (collega il plugin, aggiunge una voce all'update manager, non riavvia nulla), aggiungi `[k2_motor_tuning]` e riavvia Klipper. La pagina web ha il suo installer (`web/install-panel.sh`, serve sudo).
- Comandi principali: `MOTOR_TUNING_SWEEP` (vibrazione agli ordini elettrici dei motori in funzione della velocità), `MOTOR_TUNING_HOMING` (homing X/Y ripetuti), `MOTOR_TUNING_VERIFY` (stock contro i valori in uso), `MOTOR_TUNING_AUTO` (tutto il giro, "Tune automatically" nella pagina), `MOTOR_TUNING_SET` e `MOTOR_TUNING_RESTORE`.
- Ogni comando tranne lo stato rifiuta di partire durante una stampa, senza homing di X e Y, o con un errore o un motore caldo.
- Dopo un valore tenuto, ricalibra l'input shaping.

Stato (23/12/2026): sviluppo iniziale, vedi il suo README. Sulla K2 Pro di riferimento i valori ora in uso (`spd_kp` 0.05, osservatori 6000, guadagno dell'anello di corrente 3.25) tolgono circa un terzo della vibrazione dei motori rispetto allo stock (X 34 %, Y 32 %, `MOTOR_TUNING_VERIFY` del 21/12/2026). Il giro in un clic è stato provato solo offline.

## Wobblescope (facoltativo, di terze parti)

[Wobblescope](https://github.com/mjonuschat/wobblescope) è uno strumento indipendente per risonanze e vibrazioni, con una sua pagina web, installato sulla stampante di riferimento dal 20/12/2026 come secondo strumento accanto a Klippain Shake&Tune. Lì trova entrambi gli accelerometri (il LIS2DW del nozzle a 1600 Hz e l'ADXL345 del Cartographer). La sua taratura dei motori è per i driver Trinamic e non vale per la K2. Non fa parte di K2-OpenHost e l'helper non lo installa: segui il suo README.
