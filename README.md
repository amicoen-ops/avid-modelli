# Modelli Avid I-A517

Pagina web (un solo file `index.html`, nessuna dipendenza) con cinque modelli fisici tarati sull'Avid Flyer Mk IV STOL I-A517 (Rotax 582 UL DCDI). Pensata per il telefono: barra delle schede in basso, guida iniziale con tour, impostazioni salvate sul dispositivo.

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

- Massa in salita solo stimata 280 kg; rendimento elica 0,65 (salita) e 0,70 (crociera); fattore di Oswald 0,75
- Dalla salita misurata si ricava la resistenza a 90 km/h (≈ 355 N) e quindi CD0 ≈ 0,062; efficienza massima stimata ≈ 8,3 (elica ferma). Per la planata il valore predefinito è 7, da sostituire con quello misurato in volo
- Verifica: il modello stima 9 L/h a 90 km/h e 13 L/h a 110 km/h, contro i ~10 e ~14 misurati
- Limiti: modello stazionario, nessun effetto suolo; oltre ~140 km/h il rendimento dell'elica cambia e il modello è meno affidabile. Il centraggio non è calcolato finché non sono noti i bracci del peso a vuoto e dei serbatoi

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
