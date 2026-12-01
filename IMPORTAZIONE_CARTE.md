# Importazione degli estratti delle carte (2026.10.61)

**Dove:** Carte e conformità → Telepass e carte carburante → scheda **Movimenti** → pulsante **Importa estratto carte…**

Si possono scegliere uno o più file insieme. Il tipo si riconosce dalle intestazioni, non dal nome del file:

| Estratto | Come si riconosce | Che cosa diventa |
|---|---|---|
| **Eni** (.xls del sito clienti, che in realtà è un file XML, oppure .xlsx) | colonne «N° CARTA», «TIPO TRANSAZIONE», «IMPORTO» | rifornimenti, carta «Carta carburante» |
| **Eurowag carburante** (.xlsx) | colonne «Servizio», «Data e ora», «Targa», «ID OBU»; servizio **FUEL** | rifornimenti, carta «Carta carburante» |
| **Eurowag pedaggi** (.xlsx) | stesse colonne; servizio **TOLL** | pedaggi, dispositivo «Altro dispositivo pedaggi» (numero = ID OBU) |

Un file Eurowag con FUEL e TOLL insieme si importa in un colpo solo.

## Importi: sempre senza IVA
Tutti i movimenti si caricano **senza IVA**, anche quando l'estratto la riporta:
- **Eni**: l'importo pagato è IVA inclusa, si scorpora l'IVA dei Parametri (22%); nelle note resta l'importo dell'estratto.
- **Eurowag carburante e pedaggi**: si usa l'«Importo netto»; nelle note resta il lordo se diverso.
Nei movimenti importati il campo IVA è 0.

## Centro di costo: quello della carta
Il costo va al centro di costo **della carta o del dispositivo**, non a quello della targa. Nella finestra, per ogni gruppo di carte nuove (Eni, Eurowag carburante, Eurowag pedaggi/OBU) scegli il centro di costo di appartenenza. Le carte nuove si creano **senza targa**. Per le carte già censite senza centro di costo il programma avvisa; si assegna da «Dispositivi e carte» (selezione multipla → «Assegna centro di costo…»).

## Regole Eni
- Si importano le operazioni **Sale** e **Advice** approvate.
- Le **preautorizzazioni** («Authorization + Reservation», per esempio i 900 € bloccati prima del rifornimento) si escludono: conta l'Advice che segue, con l'importo effettivo.
- Le operazioni **negate** (PIN errato, carta bloccata, plafond) si escludono.
- Uno **storno** (Reversal) con lo stesso numero di autorizzazione e lo stesso importo di una vendita annulla entrambe: nessuna delle due viene importata.
- Litri = somma delle righe prodotto di carburante; i prodotti sono tradotti in Gasolio, Benzina, AdBlue.

## Regole Eurowag
- Servizio FUEL = rifornimento, TOLL = pedaggio (ID OBU come numero del dispositivo).

## Cosa fa in più
- **Carte e dispositivi mancanti** si creano da soli (fornitore Eni o Eurowag, se esistono in «Clienti e fornitori»), con il centro di costo scelto e senza targa.
- **Targa del movimento, dipendente, cliente e riaddebito** si attribuiscono con le stesse regole dei movimenti inseriti a mano (un mezzo a noleggio al cliente alla data del movimento è proposto da riaddebitare e finisce nel riepilogo di fatturazione).
- **Niente doppioni:** ogni movimento porta un riferimento univoco dell'estratto (colonna nascosta «Riferimento estratto»). Ricaricare lo stesso file, o un file che ne contiene una parte, importa solo le righe nuove.
- L'anteprima mostra, prima di caricare: tipo di file riconosciuto, righe da importare, già presenti ed escluse (con il motivo), carte da creare, movimenti senza targa o con targa non in anagrafica.
