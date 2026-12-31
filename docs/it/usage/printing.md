# Stampare

## G-code di avvio e fine nello slicer { #slicer-start-and-end-g-code }

Il profilo K2 esegue tutta la sequenza di avvio in `START_PRINT`. Nelle impostazioni stampante dello slicer usa:

=== "G-code di avvio (OrcaSlicer)"

    ```text
    START_PRINT EXTRUDER_TEMP=[nozzle_temperature_initial_layer] BED_TEMP=[bed_temperature_initial_layer_single] MATERIAL={filament_type[initial_tool]} CHAMBER_TEMP=[overall_chamber_temperature] MIN_CHAMBER_TEMP=[chamber_minimal_temperature]
    T[initial_no_support_extruder]
    ```

    La stampante di riferimento aggiunge una linea di spurgo dopo il comando `T`; `LINE_PURGE` (KAMP) è un'alternativa.

=== "G-code di fine"

    ```text
    END_PRINT
    ```

=== "G-code di pausa"

    ```text
    PAUSE
    ```

Lascia vuoto *Change filament G-code*: i comandi `T<n>` dello slicer vanno al CFS attraverso la mappa dei tool della stampa. Imposta il G-code flavour su **Klipper**.

## Cosa fa `START_PRINT`

1. Riporta a un valore singolo una curva di pressure advance adattivo rimasta dalla stampa precedente.
2. Avvia il riscaldamento di piatto e camera e fa l'homing degli assi non ancora referenziati (`[z_align]` porta prima il piatto al finecorsa in basso).
3. Mentre il piatto si scalda, pulisce il nozzle caldo sopra il cestino (temperatura di stampa − 10 °C), lo pulisce ancora a 175 °C mentre si raffredda, poi raffredda fino alla temperatura di tastatura (140 °C) con la ventola pezzo. Vedi [Pulizia dell'ugello](nozzle-cleaning.md).
4. Attende il piatto (`BED_TEMP`) e la camera (`CHAMBER_TEMP`; `MIN_CHAMBER_TEMP` attende un minimo), poi l'[heat soak](#heat-soak) se è attivo, e pulisce il nozzle un'ultima volta.
5. Bed mesh adattiva, corretta con la [mesh ibrida](#hybrid-mesh) o con la [linea di torsione](#axis-twist-line) se una delle due è attiva.
6. Homing Z con il tocco del nozzle (PRTouch, o la sonda a cella di carico con il [firmware MCU Kalico](../KALICO_MCU.md)) alla temperatura di stampa.
7. Scalda il nozzle a `EXTRUDER_TEMP`.

Impostazioni in `macros/overrides.cfg` (`_START_PRINT_VARS`):

| Variabile | Predefinito | Significato |
| --- | --- | --- |
| `variable_heat_soak` | 0 | Tempo fisso di heat soak, minuti |
| `variable_heat_soak_auto` | 0 | Valore predefinito dell'interruttore **Heat Soak Auto** |
| `variable_heat_soak_auto_max` | 30 | Durata massima dell'heat soak automatico, minuti |
| `variable_hybrid_mesh` | 0 | Valore predefinito dell'interruttore **Hybrid Mesh** |
| `variable_offset_<MATERIALE>` | 0 | Z offset per materiale, es. `variable_offset_ASA` |
| `variable_offset_DEFAULT` | 0.00 | Z offset di riserva |
| `variable_hot_clean` | 1 | Pulisce il nozzle caldo prima di raffreddarlo alla temperatura di tastatura |
| `variable_hot_clean_offset` | 10 | Temperatura di pulizia a caldo = temperatura di stampa − questo valore |
| `variable_final_clean_temp` | 175 | Pulizia in più durante il raffreddamento, quando i residui sono ancora morbidi. 0 la disattiva |
| `variable_prtouch_scrub` | 0 | Strofina il nozzle sulla linguetta del piatto |
| `variable_adaptive_axis_twist_comp` | 0 | Valore predefinito dell'interruttore axis twist (`START_PRINT_ATC`) |

I tre interruttori qui sotto compaiono in Mainsail dopo il menu 37 dell'helper. Sono spenti finché non li accendi e mantengono lo stato tra i riavvii.

### Heat soak

Telaio, trave X e piatto continuano a muoversi mentre la camera si scalda o si raffredda. Una mesh misurata in quel momento non è più giusta alla fine del primo layer: una parte viene troppo bassa e ondulata.

- **Heat Soak Auto** (kalico-k2pro #131, #132) attende che la temperatura della camera resti entro 0,5 °C per 5 minuti, con qualsiasi materiale, al massimo per `variable_heat_soak_auto_max` minuti. La testa aspetta sopra il centro del piatto, così si scalda anche la trave X. A stampante calda bastano circa 5 minuti, e la pulizia dell'ugello ne copre già una parte; a stampante fredda, nelle stampe registrate, ne sono serviti da 12 a 21.
- `SOAK_TIME=<minuti>` nella riga di `START_PRINT`, oppure `variable_heat_soak`, è un tempo fisso. `SOAK_TIME=` sostituisce l'heat soak automatico per quella stampa; `SOAK_TIME=0` lo salta.

Lascia la porta com'è fino alla fine del primo layer. Sulla stampante di riferimento chiuderla ha spostato la camera di 2 °C e la forma del piatto fino a 0,03 mm.

Anche dopo l'heat soak, durante un primo layer lungo l'ugello si avvicina lentamente al piatto. Misurato con i tocchi dell'ugello il 2026-12-31: da 0,04 a 0,075 mm in 37 minuti partendo da fredda, 0,025 mm in 23 minuti a stampante calda, più al centro che ai lati. Se le ultime parti del primo layer escono increspate, lì alza Z di 0,01 mm alla volta.

Una parte viene dalla trave X: la guida in acciaio sopra un tubo di alluminio la fa piegare quando cambia la temperatura. Sulla stampante di riferimento, allentare le viti della guida, scaldare la camera a circa 45 °C e stringerle a caldo ha portato il valore a stampante calda da 0,025 a 0,010 mm. È una sola prova su una sola stampante, con la camera che nella seconda misura si raffreddava di 1 °C; la partenza da fredda non è ancora stata verificata. Dopo, rifai la mesh.

### Mesh ibrida { #hybrid-mesh }

Il Cartographer legge il piatto di fianco all'ugello e il suo errore non è uguale ovunque: sulla stampante di riferimento lungo Y pende da un lato a sinistra del piatto e dall'altro a destra, e cambia con il piatto montato. **Hybrid Mesh** (kalico-k2pro #132) scansiona il piatto con il Cartographer, poi tocca con l'ugello fino a 4x4 punti dell'area di stampa e corregge la scansione con la differenza (`BED_MESH_TOUCH_CORRECT`). Richiede la modalità mista e sostituisce la linea di torsione.

Misure del 29/12/2026 rispetto a 70 contatti dell'ugello su 250x245 mm, piatto a 60 °C:

| Correzione | Errore tipico (rms) | Punto peggiore |
| --- | --- | --- |
| Nessuna | 0,014 mm | 0,045 mm |
| Linea di torsione | 0,014 mm | 0,040 mm |
| Mesh ibrida | 0,008 mm | 0,020 mm |

I contatti richiedono circa 40 s su tutto il piatto. Per compensare si può accorciare la scansione: `probe_count: 40, 20` e `speed: 400` in `[bed_mesh]` impiegano 22 s invece dei 65 s di una 40x40 a 200 mm/s, con una differenza di 0,004 mm rms, vicina a quella tra due scansioni identiche (0,003 mm).

### Linea di torsione dell'asse { #axis-twist-line }

L'interruttore **Axis Twist Compensation** in Mainsail (installato dal menu 37 dell'helper) o `START_PRINT_ATC ENABLE=0|1` attiva o disattiva la calibrazione all'avvio della stampa. Viene saltata quando la sola sonda dell'ugello fa anche la mesh (senza Cartographer): allora non c'è torsione da compensare.

La calibrazione misura una linea lungo X sull'area di stampa con il metodo a due passate di Kalico: prima tutti i punti del Cartographer, poi tutti i contatti dell'ugello (`home_samples` per punto). Il risultato è la mappa di torsione del Cartographer (kalico-k2pro #120, la compensazione della torsione basata su mesh di Kalico). Comandi: `PRTOUCH_AXIS_TWIST_COMPENSATION`, `AXIS_TWIST_COMPENSATION_LINE`, `AXIS_TWIST_COMPENSATION_CLEAR` nel [riferimento G-code](../GCODE_COMMANDS.md#6-calibrazioni). Sulla stampante di riferimento le linee a Y=50, 150 e 250 sono rimaste entro ±0,016 mm (21/12/2026).

## Avviare una stampa

| Da | Cosa succede |
| --- | --- |
| Mainsail → G-code files → **Print** | La [finestra di stampa](mainsail.md#print-dialog-with-cfs-mapping) abbina ogni tool a uno slot CFS |
| OrcaSlicer → **Upload and print** | Kalico abbina i tool automaticamente, oppure usa gli slot scelti nel [pannello del plugin](orca-plugin.md) |
| OrcaSlicer → solo **Upload** | Il file aspetta in Mainsail; avvialo dalla finestra di stampa |
| HelixScreen | Avvia il file; si applica l'abbinamento automatico |

La porta USB esterna della stampante non funziona in modalità OpenHost: invia i file in rete.

## Durante la stampa

- **Cambi tool**: `T<n>` taglia, scarica, carica lo slot abbinato e spurga nel cestino (volumi di spurgo dalla matrice dello slicer).
- **Fine filamento**: con il runout swap attivo, il box continua su una bobina identica; altrimenti la stampa va in pausa e suona il cicalino.
- **Rilevamento intasamenti**: pausa se l'estrusore spinge mentre il CFS non ricarica.
- **Collegamento RS-485 perso** (CFS e motori X/Y muti per 10 s): la stampa va in pausa (`link_lost_action: pause`).
- **CFS offline**: tre letture di stato mancate di fila segnano una box come scollegata. Se alimenta la stampa, la stampa va in pausa; `RESUME` riprova appena la box risponde di nuovo. Una box spenta e riaccesa riprende da sola il suo indirizzo entro circa 15 s, mentre niente si muove.
- **Conflitto di corsia nell'hub** (filamento in più di una corsia dell'hub): la stampa va in pausa con "pull out the filament that should not be there, then RESUME"; caricamenti e cambi vengono rifiutati finché il conflitto non sparisce.
- **Pezzo spezzato**: l'hub vede filamento nella corsia dello slot caricato ma l'ingresso dell'hub e il sensore della testina no: un avviso per toglierlo a mano.
- **Controllo del filamento in tempo reale**: ogni minuto, il filamento che serve ancora a ogni tool confrontato con quanto resta sulla sua bobina.

## Pausa, ripresa, annullamento

| Comando | Cosa fa |
| --- | --- |
| `PAUSE` | Salva la temperatura, abbassa il nozzle a 140 °C, ritrae e pulisce, alza Z, pulisce e parcheggia sul cestino, spegne il raffreddamento del pezzo |
| `RESUME` | Completa le operazioni CFS interrotte, scalda e innesca sul cestino, ripristina le ventole, torna alla stampa |
| `CANCEL_PRINT` | Annulla ed esegue `END_PRINT` |
| `END_PRINT` | Ritrae se caldo, spegne riscaldatori e ventole, alza Z, parcheggia sul cestino |

Se un'operazione CFS ha bloccato la stampa, il pannello CFS mostra un avviso di recupero con il motivo; risolvi la causa, poi `RESUME`.

## Ripresa dopo un'interruzione di corrente

Il profilo attiva `[power_loss_recovery]`, che salva dei checkpoint durante la stampa e ritrova Z sul finecorsa in basso (`[z_align]`). Un checkpoint salvato durante uno Z-hop di spostamento viene accettato alla ripresa (salva la Z più alta).

| Comando | Cosa fa |
| --- | --- |
| `PLR_STATUS` | Se una stampa si può riprendere e da dove |
| `PLR_RECOVER CONFIRM=1` | Riprende dal checkpoint: porta il piatto al finecorsa, fa l'homing di X/Y, ripristina riscaldatori, CFS, mesh e posizione |
| `PLR_DISCARD` | Cancella il checkpoint |

!!! note
    `PLR_RECOVER` non è ancora stato validato con una vera interruzione di corrente sorvegliata. Con un UPS puoi disattivare `[power_loss_recovery]` e `[z_align]`; senza di essi, Z può lavorare a 64 microstep (lo `z_align` comandato dalla MCU perde passi a 64). Senza UPS tienili entrambi, con Z a 16 microstep.

## Comandi di calibrazione

| Comando | Quando |
| --- | --- |
| `CALIBRATE_CUT_POS` | Dopo aver cambiato la taglierina o la testina |
| `MOTOR_CALIBRATE AXIS=XY` | Quando `MOTOR_STATUS` segnala una calibrazione dei motori, o dopo lavori meccanici su X/Y |
| `BEDPID`, `NOZZLE_PID`, `NOZZLE_PID_HIGH` | Dopo aver cambiato un riscaldatore o un termistore |
| `PRTOUCH_HOME` | Homing Z con più tocchi, più preciso di un singolo `G28 Z` |
| `TEST_PRESSURE_ADVANCE`, `PA_CALIBRATE` | Pressure advance misurato con la cella di carico dell'ugello, per flusso (sperimentale, serve il [firmware MCU Kalico](../KALICO_MCU.md) e `[pa_tester]`; vedi sotto) |
| `SHAPER_CALIBRATE` | Dopo lavori meccanici o un cambio di taratura dei motori (vedi [Taratura dei motori](../MOTOR_TUNING.md)) |
| `LUBRICATE_RAILS` | Distribuisce il lubrificante delle guide |
| `TEST_SPEED`, `ACCELL_TEST_X/Y`, `WARMUP` | Test di passi persi e di stress del movimento |

### Pressure advance adattivo (sperimentale) { #adaptive-pressure-advance-experimental }

Da kalico-k2pro #119, portato dal `native-mcu-beta` di Jacob10383:

- `SET_PRESSURE_ADVANCE ADVANCE=<k> FLOW_EXPONENT=<n> [MIN_FLOW=<flusso>] [MAX_FLOW=<flusso>]` fa seguire al pressure advance il flusso volumetrico: `k × flusso^-n`. Funziona con entrambi i firmware MCU. `FLOW_EXPONENT=0` torna a un valore singolo. Con una curva attiva, un semplice `SET_PRESSURE_ADVANCE ADVANCE=` dello slicer viene ignorato; il caricamento di uno slot CFS imposta comunque il valore singolo dello slot, e `START_PRINT` azzera la curva, quindi impostala dopo `START_PRINT`.
- `TEST_PRESSURE_ADVANCE` (`[pa_tester]`, commentato in `macros/native_mcu.cfg`, serve `numpy`) estrude sul posto con l'ugello caldo sollevato dal piatto e riporta il pressure advance per ogni flusso, la curva interpolata come riga `SET_PRESSURE_ADVANCE` e un modello di PA adattivo per OrcaSlicer. Non applica nulla; `PA_CALIBRATE` applica il risultato. Indica il flusso massimo del filamento caricato (`HIGH_FLOW=`, `FLOWS=` o `MAX_FLOW=`).

Sulla stampante di riferimento (PETG Sunlu Matte a 245 °C) `FLOWS=4,8,12,16,20` ha dato 0,051-0,058 a 4-8 mm³/s fino a 0,034-0,035 a 20 mm³/s, ripetibile entro ±0,002. Quattro cubi stampati con la curva e con il valore singolo 0,048 dello slicer non hanno mostrato differenze visibili. Il test per flusso è un buon modo per controllare un valore tarato a mano; la curva conta di più su pezzi in cui il flusso cambia molto dentro un layer.

Tutti i comandi: [riferimento G-code](../GCODE_COMMANDS.md).
