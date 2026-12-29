---
name: year-end-closing
description: Chiude l'esercizio di un condominio in Stabilio - controlli di chiusura, spese senza criterio di ripartizione, rendiconto per voce, consuntivo con conguagli per condomino, situazione patrimoniale e archiviazione della gestione. Usala per "chiudi l'esercizio 2026", "prepara il consuntivo per l'assemblea", "perché non posso chiudere la gestione?".
---

# Chiusura dell'esercizio

> Serve il connettore Stabilio. Se i suoi tool non sono disponibili, segui la sezione "Se il connettore non è collegato" della skill `getting-started`.

Chiudere una gestione ordinaria rende definitivo il consuntivo: i conguagli di ogni condomino passano all'esercizio successivo come saldi di apertura e si salva la fotografia della situazione patrimoniale. Va fatto dopo la fine dell'esercizio e con i conti in ordine.

Se è disponibile `render_dynamic_ui` e serve una vista interattiva, segui la skill `interactive-views`. Per confrontare preventivo e consuntivo usa grafici e tabelle con i valori del server. La vista non chiude l’esercizio. Altrimenti prosegui in chat.

## Flusso

1. **Controlli.** `get_closing_check` elenca cosa blocca la chiusura (✗), cosa va confermato con una motivazione (!) e cosa fare per ciascun punto. Mostralo all'utente così com'è e risolvi un punto alla volta.
2. **Problemi frequenti:**
   - spese senza criterio di ripartizione: `list_expenses_without_criterion`, poi `assign_expense_to_item` (collega la spesa a una voce del preventivo) o `set_expense_distribution_rule`;
   - movimenti bancari senza riscontro, o differenza con la banca: skill `bank-reconciliation`;
   - differenza di apertura del patrimonio: registra i debiti e crediti precedenti con `create_opening_item`.
3. **Numeri per l'assemblea:**
   - `get_financial_statement`: rendiconto per voce, preventivato contro speso;
   - `get_consuntivo_report`: consuntivo completo con il conguaglio di ogni condomino e la situazione patrimoniale. Per il riepilogo finanziario e il registro della gestione ordinaria passa `register={}`. Puoi filtrare dentro `register` con `account_id`, `direction` (`in` o `out`), `search` sulla causale e `page` da 1 (20 movimenti). I totali riguardano sempre tutto il periodo. Se la gestione è chiusa, distingui i flussi attuali dai saldi approvati;
   - `get_balance_sheet`: situazione patrimoniale a una data;
   - `export_building_data`: link a questi prospetti in PDF o Excel. Per il registro di contabilità usa `page=accounting-register` con il `budget_id` della gestione ordinaria. Il registro unisce banca e cassa per data, raggruppa le rate dello stesso versamento e non somma di nuovo i fondi. Riporta gli eventuali avvisi sui saldi iniziali. Per esportare tutti i risultati filtrati passa gli stessi filtri in `filters` senza `page`.
4. **Nota sintetica del rendiconto**, se richiesta. Prepara la bozza da `get_consuntivo_report`. Chiedi all'amministratore le informazioni mancanti su contratti e contenziosi. Mostra il testo completo, il condominio e il titolo con l'esercizio. Se l'utente approva e chiede di archiviarla, usa `save_document_text` con `building_id`, `title` e `text`. Il nuovo file TXT è riservato ai gestori. Riporta l'ID del documento e usa `get_document_text` per rileggerlo. In caso di risposta incerta controlla `list_documents` prima di riprovare per evitare copie.
5. **Chiusura.** Quando `get_closing_check` non ha più blocchi e l'utente ha confermato i punti aperti, chiama `close_budget`. Chiedi il consenso esplicito e spiega che un ordinario chiuso si può riaprire (`reopen_budget`) solo finché l'assemblea non ha approvato il consuntivo, mentre uno straordinario chiuso non si riapre.

## Regole

- **Prima di cominciare, leggi la guida.** Le descrizioni dei tool di Stabilio sono brevi: regole complete, casi particolari e conferme richieste sono nella guida del server. Chiama `get_guide` con topic `"preventivi"`, `"rettifiche"` e `"conti"` e, per un singolo tool, `get_guide` con `tool`. Prima di usare un tool per la prima volta leggi `get_guide` con `tool`: riporta anche la spiegazione di tutti i parametri, che nell'elenco dei tool è ridotta.
- Non chiudere mai solo perché i controlli sono verdi: la decisione è dell'amministratore.
- Il saldo di chiusura di `get_balances` resta provvisorio finché l'esercizio non è archiviato. Se mancano spese, un condomino risulta in credito anche se non lo è: segnalalo quando presenti i conguagli.
- Per gli errori trovati dopo l'approvazione in assemblea non si riapre la gestione: si usano gli storni (`reverse_payment`, `reverse_expense_payment`) nella gestione in corso.
