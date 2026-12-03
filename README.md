# Modelli Avid I-A517

Pagina web (un solo file `index.html`, nessuna dipendenza), in italiano, inglese e francese, con cinque modelli più diario, taratura e dati dell'aereo modificabili, fisici tarati sull'Avid Flyer Mk IV STOL I-A517 (Rotax 582 UL DCDI). Pensata per il telefono: barra delle schede in basso, guida iniziale con tour, impostazioni salvate sul dispositivo.

## Modelli

| Scheda | Cosa calcola | Formule |
|---|---|---|
| Forze | portanza, peso, trazione, resistenza, CL, fattore di carico in virata, stallo nella condizione, potenza all'albero, consumo, rateo di salita | L = n·W, n = 1/cos φ, CL = 2L/(ρSV²), CD = CD0 + CL²/(π·e·A), P = D·V/η |
| Planata | raggio raggiungibile da motore piantato, tempo in aria, rateo di discesa, effetto del vento | R = h·E, t = h/(V/E), spostamento = Vvento·t |
| Carburante | autonomia, carburante necessario (volo + alternato + 30 min), litri all'arrivo, spia riserva | t = (L − 1)/consumo |
| Peso | peso al decollo, margine sul massimo, carburante massimo caricabile, carico alare, stallo stimato | M = vuoto + occupanti + bagaglio + L·0,72 |
| Vento | componenti frontale e traverso per La Carolina 18/36 e Il Falco 07/25, pista consigliata | frontale = V·cos α, traverso = V·sin α |

## Dati usati (verificati dal proprietario, prevalgono sul manuale)

- Apertura alare 9,09 m; superficie alare 11,38 m² (122,46 ft², dato pubblicato Avid Flyer); allungamento ≈ 7,3
- Peso a vuoto 165 kg; massimo al decollo 382 kg; carburante 73 L (35 + 35 + 3 di riserva), inutilizzabile < 1 L, spia riserva a 3 L
- Rotax 582 mod. 99: 48 kW; consumo specifico 425 g/kWh
- Stallo con flaperon: 45 km/h solo, 51,5 km/h in due → CLmax ≈ 2,55
- Salita misurata ~1600 ft/min solo a 90 km/h tutto gas; consumi misurati ~10 L/h a 90–100 km/h, ~14 L/h a 110 km/h
- Limiti +6 / −3 g; MoGas senza etanolo, 0,72 kg/L

## Ipotesi e taratura

Il modello è tarato su tre misure di volo di I-A517, che si cambiano dalla scheda Diario → Taratura:

| Misura | Valore iniziale | Cosa ne ricava il modello |
|---|---|---|
| Planata (verificata con Fabio) | 1:11,5 al minimo, 90 km/h, massa sotto i 382 kg (valore iniziale 340 kg, da precisare) | resistenza della cellula: CD0 ≈ 0,027 + elica al minimo 0,004 |
| Salita a tutto gas | 1600 ft/min, 90 km/h, 280 kg | trazione disponibile ≈ 28 kW (≈ 43 kW all'albero con elica 65%) |
| Consumo | 14 L/h a 110 km/h, 382 kg | catena benzina → trazione: ≈ 1,5 L/h per kW utile |

- In questo modo elica e carburazione reali entrano nel calcolo: non si usano un rendimento dell'elica o un consumo specifico da manuale, ma il risultato misurato. Se si cambia elica o si mettono a punto i carburatori, va rifatta la misura del consumo (ed eventualmente della salita).
- La densità dell'aria dipende da quota e temperatura esterna (cursore e scenari «Estate 30 °C» / «Inverno 0 °C»); la potenza disponibile scala con la densità (motore aspirato).
- Massa: cursore libero fino a 382 kg; dal Diario le forze usano il peso al decollo calcolato.
- Fattore di Oswald 0,75 e CLmax ≈ 2,55 dagli stalli misurati. Una sola misura di planata non separa la resistenza parassita dall'indotta: una seconda planata misurata a velocità diversa (per esempio 110 km/h) permetterebbe di tarare anche il fattore di Oswald.
- Elica a motore spento (stime): ferma ΔCD 0,0025, al minimo 0,004, in mulinello 0,012.
- Con i valori iniziali il modello dà 11,7 L/h a 90 km/h (misurati ~10) e 14,0 a 110. Il rendimento benzina → albero risulta ≈ 11% con elica supposta al 70%: o l'elica in crociera rende meno del 70% o il motore consuma più del dato di manuale; il modello non ha bisogno di separarli.
- Limiti: modello stazionario, nessun effetto suolo; il centraggio non è calcolato finché non sono noti i bracci del peso a vuoto e dei serbatoi. Effetto P e soffio dell'elica usano una geometria stimata (vedi registro modifiche).

## Uso

Apri `index.html` nel browser (anche offline) o dalla pagina GitHub Pages del repository. La scheda si sceglie anche dall'indirizzo: `#forze`, `#planata`, `#carburante`, `#peso`, `#vento`.

## Registro modifiche

- 2026-12-01 — prima versione: cinque modelli, guida iniziale, salvataggio impostazioni sul dispositivo. Base per l'integrazione in HORIZON 2 (versione personale).
- 2026-12-01 — scheda Forze: il disegno generico è sostituito dalla sagoma reale di I-A517 (vista laterale e frontale), ritagliata dalle foto usate nel libro «Capire il volo» (inserto prove HB-YEE). Le immagini sono incluse nella pagina in formato WebP, quindi funziona anche offline.
- **2026-12-01** — Forze espresse in N/kN con l'equivalente in kg tra parentesi (figura, letture e frase di sintesi); etichette T e D su due righe sopra le frecce; riquadro "Vista frontale" riposizionato per non sovrapporsi.
- **2026-12-01** — scheda Forze: sotto i pulsanti delle configurazioni c'è il riquadro «Perché vola». Spiega a parole le forze (portanza, CL usato rispetto al massimo, resistenza) e il bilancio energetico: benzina → energia chimica (Hi 43,5 MJ/kg) → potenza all'albero (rendimento ≈19%, da 425 g/kWh) → elica 70% → trazione utile = resistenza parassita + indotta, con equazione `ṁ·Hi = Q + (1−ηe)·P_albero + D_par·V + D_ind·V`, barra di ripartizione e riserva a tutto gas (m·g·Vz). Testo dedicato per ognuna delle cinque configurazioni, testo generato per le combinazioni libere. Aggiunto il passo corrispondente nella guida iniziale.
- **2026-12-01** — scheda Forze: emergenza a motore spento. Nuova scelta «Motore» (acceso / spento con elica in mulinello / spento con elica ferma) e configurazione «Motore piantato» (382 kg, 90 km/h). A motore spento il modello calcola la planata (W·sinγ = D, efficienza, discesa, miglior planata) e il bilancio `m·g·Vz = D_par·V + D_ind·V + D_elica·V`. Calcola anche cosa sparisce quando il motore si ferma a tutto gas: velocità persa al secondo tenendo la quota e tempo allo stallo, soffio dell'elica sulla coda (pressione dinamica e perdita di efficacia dei comandi), effetto P, scia elicoidale sulla deriva e coppia di reazione. Con il senso di rotazione del 582 (elica oraria vista da davanti) a motore acceso l'aereo tende a destra; quando si pianta scarta a sinistra. A motore acceso il riquadro «Perché vola» indica anche quanta velocità si perderebbe se si piantasse in quel momento. Ipotesi stimate da verificare: ΔCD elica in mulinello 0,026 (tarato su 1:7), elica ferma 0,006, Ø elica 1,70 m, deriva 0,8 m² a 3,6 m, metà della coda nel getto, calettamento ala 2°, incidenza pala 6°.
- **2026-12-01** — Carburante per singolo serbatoio: ala sinistra, ala destra e riserva hanno ciascuna un cursore e si regolano anche trascinando il livello nel disegno, a passi di 0,5 L. Nuove letture «Totale a bordo» e «Squilibrio ali» (in kg), con avviso sopra gli 8 L di differenza. Il totale passa in automatico alla scheda Peso; se si cambia il carburante dalla scheda Peso, viene ripartito riserva prima e poi metà per ala. Le impostazioni salvate in precedenza vengono convertite da sole.
- **2026-12-01** — Nuova scheda **Diario** (sesta voce della barra). Ogni voce contiene data e ora, contaore di bordo e note, più l'istantanea di tutte le impostazioni: carburante per serbatoio, peso, vento, planata e forze, con la massa delle forze pari al peso al decollo calcolato. «Carica e simula» ripristina tutto e apre le Forze. Mostra le ore tra una voce e l'altra e chiede conferma se il contaore inserito è inferiore all'ultimo. Esporta e importa in JSON. Dati salvati sul dispositivo (chiave `avid-d`). Nella guida iniziale ci sono due nuovi passi (serbatoi e diario), che aprono da soli la scheda giusta.
- **2026-12-01** — Diario: «Esporta» funziona anche dentro la pagina pubblicata su Claude, tramite il salvataggio file della piattaforma. Su GitHub Pages resta il download normale.
- **2026-12-01** — Correzione grafica su telefono: i valori delle letture vanno a capo invece di uscire dal riquadro; «Squilibrio ali» in forma breve («+0,7 kg sx»); la barra in basso con sei schede rimpicciolisce il testo e ci sta tutta, Vento compreso. Controllato a 360 px di larghezza su tutte le schede.
- **2026-12-01** — **Ritaratura sulle misure reali.** Un pilota con lo stesso aereo ha osservato che i calcoli non tenevano conto di peso, densità (estate/inverno), elica e carburazione. Ora: (1) la resistenza viene dalla planata verificata con Fabio, 1:11,5 a motore al minimo (prima era stimata 1:8,3 dalla salita); (2) la potenza disponibile viene dalla salita misurata e scala con la densità; (3) il consumo viene da quello misurato, quindi elica e carburazione reali sono incluse; (4) nuova temperatura esterna nelle Forze, con scenari Estate 30 °C e Inverno 0 °C e lettura della densità; (5) nuova scelta motore «Al minimo» e scenario «Planata al minimo», che riproduce la misura; (6) nuovo pannello Diario → Taratura per inserire e aggiornare le misure, con il confronto modello/misure; (7) Planata: scala fino a 1:14, scenari «Misurata 1:11,5» e «Prudente 1:9». Le resistenze in crociera scendono da ~520 N a ~300 N a 110 km/h; consumi e salita restano allineati alle misure. Aggiunto un passo nella guida.
- **2026-12-01** — Taratura: la planata 1:11,5 è stata misurata con massa inferiore a 382 kg. Il valore iniziale della massa diventa 340 kg (stima, da sostituire con quello vero); chi aveva già 382 salvato viene aggiornato una volta sola. L'effetto sul modello è piccolo: tra 280 e 382 kg il CD0 ricavato varia meno del 3%, perché 90 km/h è vicino alla velocità di miglior planata. Lo scenario «Planata al minimo» usa massa e velocità della misura inserita.
- **2026-12-02** — scheda Forze: nuovo riquadro **Calcoli della portanza** sotto «Perché vola». Mostra passo per passo, con i numeri della configurazione scelta: q = ½ρV², L = q·S·CL, CL = L/(qS), D = q·S·CD, CD = CD0 + CL²/(πeA), il momento a ¼ di corda M = q·S·c·CM e la risultante R = √(L²+D²) con il suo angolo e L/D. C'è anche il grafico CL–incidenza con il punto attuale e la linea del CLmax. Valori stimati: corda media 1,25 m (S/apertura), CM −0,08, pendenza della retta di portanza dall'allungamento, incidenza a portanza nulla −4°. Aggiunto un passo nella guida.
- **2026-12-02** — Calcoli della portanza: il profilo di I-A517 è concavo-convesso (sotto-curvo) e l'ala ha diedro positivo, come indicato dal proprietario. Curvatura stimata 6%: incidenza a portanza nulla ≈ −6,3° (prima −4°) e CM ≈ −0,15 (prima −0,08), con regole ricavate dai profili NACA a 4 cifre. Aggiunte due spiegazioni: perché il profilo concavo-convesso dà le doti STOL e un momento picchiante più forte, e come il diedro positivo dà stabilità laterale. L'angolo di diedro non è ancora noto e non viene usato nei calcoli. Per coerenza anche l'effetto P usa la nuova incidenza a portanza nulla (incidenza del corpo = α ala − calettamento stimato 2°).
- **2026-12-02** — Dati dal manuale di costruzione Avid Flyer (Drive, «aManual part 2», sezione High Lift Wing): svergolamento con estremità del longherone posteriore rialzata di 2" e spaziatura longheroni circa 27,5", cioè circa 4,2° di svergolamento negativo all'estremità. Aggiunta la spiegazione nei Calcoli della portanza. Profilo: sezione STOL custom di Dean Wilson, ad alta portanza, spessore circa 13% attorno al longherone da 2,5". Il manuale non riporta né le coordinate del profilo né l'angolo di diedro, quindi curvatura (6%) e diedro restano stime o non usati.
- **2026-12-02** — Ricerca sul profilo e documenti HB-YEE.
  - **Profilo:** sezione STOL custom di Dean Wilson, spessore circa 13%, concavo-convessa. Non esistono coordinate pubblicate (non è nel database UIUC/Lednicer). Le stime di forum e della ricerca indicano α a portanza nulla tra −4° e −6°, Cm da −0,12 a −0,15 e Cl max 2D da 1,6 a 1,8 a flaperon neutro: sono coerenti con i valori del modello (−6,3°, −0,15).
  - **Corda:** 42" (1,07 m), 51" (1,30 m) con il flaperon (scheda Avid).
  - **Diedro:** circa 2°, misurato da proprietari su ali di serie. Su I-A517 va misurato, perché dipende dai montanti. Nel modello entra solo nella spiegazione.
  - **Documenti HB-YEE** (Technical part 1 e 2), regolazioni dei comandi misurate il 10/11/1989:
    - alettoni su 19,5/18°, giù 20/21°;
    - equilibratore su 31/28°, giù 13,8/16,5°;
    - timone sinistra 22,4°, destra 24,4°;
    - flaperon reali 10,4/10,2° per 10°, 14/13° per 15°, 17/16° per 20°.
  - **Prova statica dell'ala** (10/5/1989): categoria N, 3,0 g, MTOW 385 kg.
  - **Elica originale:** Perry 71×37 (180×94 cm). Su I-A517 oggi c'è una DUC Windspoon bipala; nel modello resta un diametro stimato di 1,70 m.
- **2026-12-02** — Elica: I-A517 monta oggi una **DUC Windspoon bipala**, diversa dall'originale Perry 71×37 di HB-YEE. Nel pannello Diario → Taratura c'è il nuovo campo «diametro elica» (valore iniziale 1,70 m, stimato), che si usa per il soffio sulla coda, l'effetto P e la scia elicoidale nel calcolo dell'emergenza. Il diametro vero va misurato.
- **2026-12-02** — **Correzione del senso di rotazione dell'elica.** Il proprietario conferma che a motore acceso deve dare **piede destro**: l'elica gira in senso orario vista dal posto di pilotaggio e l'aereo tende a sinistra. Prima il modello, interpretando il manuale Rotax («clockwise, viewed towards propeller flange»), diceva il contrario. Nella spiegazione dell'emergenza ora: a motore acceso l'aereo tende a sinistra e serve piede destro; quando il motore si pianta, il muso scarta a destra e si molla il piede destro. I valori in N·m non cambiano. Vale il principio del progetto: il dato verificato dal proprietario prevale sull'interpretazione del manuale.
- **2026-12-02** — **Senso di rotazione, chiarimento finale.**
  - **Verso:** il proprietario ha osservato che, guardando l'aereo di fronte, l'elica gira in senso orario. È lo stesso verso del manuale Rotax («clockwise, viewed towards propeller flange»), quindi antiorario dal posto di pilotaggio. La correzione precedente viene ritirata.
  - **Cosa dice la fisica:** con questo verso effetto P, scia e coppia spingono il muso a destra e chiederebbero piede sinistro.
  - **Cosa riporta il proprietario:** deve dare piede destro. Le cause possibili sono la regolazione della deriva o del timone, oppure un'ala più pesante; sono da verificare.
  - **Testo dell'emergenza:** quando il motore si pianta, la componente dovuta all'elica sparisce e il muso tende a sinistra; si centra la pallina senza dare per scontato il lato.
- **2026-12-02** — **Versione multilingue e aereo modificabile (v2).**
  - **Tre lingue:** italiano, inglese e francese, con il selettore IT/EN/FR in alto. La lingua del telefono è proposta al primo avvio e la scelta resta salvata (chiave `avid-lang`). Cambiano tutti i testi, le spiegazioni, la guida, le date e il formato dei numeri.
  - **Aereo e motore modificabili** (Diario → «Aereo e motore»), così la pagina si può condividere con colleghi che hanno un altro Avid o un aereo simile. Si possono cambiare:
    - marche, modello, apertura, superficie alare, CLmax, fattore di Oswald;
    - peso a vuoto, massa massima, VNE, densità della benzina;
    - serbatoi sinistro, destro e riserva, spia riserva, carburante inutilizzabile, minuti di riserva;
    - motore, potenza in kW e in cv, riduttore, giri in decollo, consumo specifico;
    - diametro e senso di rotazione dell'elica, piede che serve in salita;
    - limite personale di vento al traverso e piste (testo «Nome 18/36; …»).
  - **Motori predefiniti:**

    | Motore | Potenza | Riduttore | Giri in decollo | Consumo specifico |
    |---|---|---|---|---|
    | Rotax 582 UL | 48 kW | 2,58 | 6200 | 425 g/kWh |
    | Rotax 503 UL | 37 kW | 2,58 | 6000 | 450 g/kWh |
    | Rotax 912 UL (80 cv) | 59,6 kW | 2,27 | 5500 | 285 g/kWh |
    | Rotax 912 ULS (100 cv) | 73,5 kW | 2,43 | 5500 | 285 g/kWh |
    | Personalizzato | a scelta | a scelta | a scelta | a scelta |

    I valori di consumo specifico e i giri in decollo sono indicativi.
  - **Cambio motore:** cambiando motore, la salita e il consumo misurati vengono azzerati e si usano i dati del motore.
  - **Taratura:** ogni misura vale 0 se non è stata fatta. Senza la salita misurata, la trazione disponibile è potenza × 65%. Senza il consumo misurato, il consumo è il consumo specifico × la potenza all'albero, più una portata di base di circa l'8% di quella a piena potenza.
  - **Scenari e messaggi** si adattano ai pesi, ai serbatoi e alla potenza inseriti.
  - **«Condividi (file)»** salva aereo e taratura in un JSON. **«Esporta»** salva anche il diario. **«Importa»** accetta i file nuovi, chiede se usare l'aereo contenuto, e accetta ancora i diari esportati in precedenza.
  - **Compatibilità:** le impostazioni salvate in precedenza restano valide; per esempio la pista 18/36 diventa la prima della lista.
  - **Guida iniziale rinnovata**, con 12 passi tra cui lingua e «Aereo e motore»: viene riproposta una volta (chiave `avid-tour2`).
  - **Spiegazione del senso dell'elica** ora generica: cosa dice la fisica secondo il senso inserito, con la nota sulla regolazione se il piede osservato è diverso.
- **2026-12-02** — **Glossario e conversioni** (IT/EN/FR).
  - **Dove si apre:** con il tasto «?» in alto, oppure in fondo alla scheda Forze.
  - **Definizioni:** L, W, T, D, CL (cosa indica e valori tipici), CLmax, CD, CD0, resistenza indotta, CM, q, ρ, S·b·A, e, α, γ, n, E = L/D, Vz, Vs/Vbg/VNE, potenza e rendimento dell'elica, consumo specifico e potere calorifico, effetto P, scia, coppia, svergolamento e diedro.
  - **Conversioni:**
    - forze: kgf, N, kN;
    - potenza: kW, cv, hp;
    - velocità: kt, mph, km/h, m/s;
    - lunghezze e superfici: ft, m, in, ft²;
    - salita: ft/min, m/s;
    - masse e volumi: lb, kg, US gal, litro di benzina (in kg e in energia);
    - pressione e temperatura: inHg, hPa, °F, °C;
    - energia: kWh, MJ;
    - atmosfera standard ISA.
  - **Guida iniziale:** c'è un passo nuovo dedicato al glossario.
  - **Intestazione:** va a capo sugli schermi stretti, così i pulsanti non escono dal bordo.
- **2026-12-02** — Correzione: il tasto «?» non apriva il glossario sul telefono (doveva portare in fondo alla scheda Forze scorrendo la pagina). Ora apre il glossario in un pannello sopra la pagina, da qualunque scheda, con il pulsante «Chiudi»; si chiude anche toccando fuori o con Esc. Provato con il tocco su telefono e dentro la pagina pubblicata su Claude. Il glossario resta anche in fondo alla scheda Forze.
- **2026-12-03** — Scheda Forze: nuovo riquadro **Incidenza e stallo** (IT/EN/FR), sotto «Calcoli della portanza».
  - **Comandi:** cursore dell'incidenza α (da −6° a 30°) e scelta flaperon (0/10/15/20°).
  - **Disegno:** profilo inclinato con linee di flusso; quando il flusso si stacca compaiono i vortici, e la freccia indica il rapporto L/W.
  - **Calcoli mostrati:**
    - CL ≈ 2π(α − α₀) del profilo (teoria dei profili sottili);
    - CL dell'ala finita, 2π·A/(A+2)·(α − α₀), più il contributo dei flaperon;
    - L/W alla velocità e massa della configurazione;
    - velocità di volo livellato v = √(2W/(ρ·S·CL)).
  - **Letture:** incidenza di stallo, α₀ e stato del flusso (attaccato o staccato).
  - **Avvisi:** stallo con la manovra di uscita, portanza minore del peso, oppure g in richiamata.
  - **Ipotesi stimate:** stallo dell'ala pulita verso 15°; flaperon a 20° portano il CL fino al CLmax dell'aereo e anticipano lo stallo di circa 2°; oltre lo stallo il CL cala in modo indicativo.
  - **Glossario:** nuove voci v_level e α₀ · αst.
  - **Guida iniziale:** nuovo passo dedicato al riquadro.
