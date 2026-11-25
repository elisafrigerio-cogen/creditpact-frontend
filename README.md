# CreditPact — frontend demo (area risparmiatore)

Prototipo React + Vite dell'area risparmiatore di CreditPact.

## Avvio su Mac (VS Code)

1. Estrai la cartella `creditpact-frontend` sulla Scrivania, **separata** da `creditpact-vault`.
2. Apri la cartella in VS Code e apri un terminale.
3. Esegui:

```bash
npm install
npm run dev
```

4. Apri nel browser l'indirizzo visualizzato da Vite (solitamente `http://localhost:5173`).

Requisito: Node.js 20.19+ o 22.12+ (per Vite 6, Node 18+ e' generalmente sufficiente, ma usare una versione recente).

## Schermate

- Dashboard personale
- Esplora programmi
- Dettaglio challenge (depositi, periodi e finalizzazione)
- Certificato digitale dimostrativo
- Reward Center (richiesta, conferma e contestazione simulate)
- Recesso anticipato (finestra di conferma dalla challenge)

## Come provare il flusso

La demo parte al mese 2, con 300 dEUR versati nel mese 1 e 300 nel mese 2.

1. Apri `La mia challenge`.
2. Premi `Simula mese successivo`.
3. Premi `Deposita dEUR` e inserisci `400`.
4. Premi `Finalizza la challenge` e conferma.
5. Apri `Certificati`, poi `Reward Center` e usa i pulsanti della demo.
6. `Ripristina demo` ti riporta alla situazione di partenza.

Per provare il recesso: dalla challenge attiva scegli `Richiedi il recesso anticipato`, leggi l'avviso e conferma.

## Importante: non e' ancora una dApp

- Nessun wallet collegato; nessuna transazione reale o simulazione Anvil.
- I dati sono mantenuti nello stato React e si perdono ricaricando la pagina.
- Il saldo iniziale e il certificato sono illustrativi.
- Non si effettuano depositi veri, non si inviano voucher e non si restituiscono token.
- La demo implementa le regole di prodotto concordate: durante la challenge non sono previsti prelievi parziali; il recesso chiude il programma e conserva il diritto al capitale.
- Il passaggio successivo consiste nell'aggiornare e testare i contratti Solidity sul Mac, distribuirli in Anvil e collegarli tramite ethers.js, con logica di ruoli appropriata per la certificazione e la consegna dei voucher.

## Colori e stile

- Navy `#102B42` — struttura e fiducia
- Mint `#19B99C` — progresso e azioni
- Ice `#F5F8FA` — sfondo
- Amber — avvisi e condizioni da leggere

Font: Manrope e DM Sans (fallback di sistema se non disponibili).
