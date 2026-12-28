---
name: bank-reconciliation
description: Riconcilia l'estratto conto del condominio in Stabilio - abbina ogni movimento bancario a un versamento delle rate o a una spesa, registra giroconti e anticipi dell'amministratore, divide un'uscita che paga più cose (es. rimborso a un ex condomino più quota del fondo), verifica che il saldo calcolato quadri con la banca. Usala per "riconcilia la banca", "ci sono movimenti senza riscontro?", "il saldo non torna con l'estratto conto".
---

# Riconciliazione bancaria

> Serve il connettore Stabilio. Se i suoi tool non sono disponibili, segui la sezione "Se il connettore non è collegato" della skill `getting-started`.

Ogni movimento del conto corrente del condominio deve avere un riscontro: un versamento delle rate, una spesa, oppure un movimento di cassa (giroconto, entrata varia, anticipo o restituzione all'amministratore, restituzione di quote di un fondo), oppure un rimborso a un condomino. Finché ci sono movimenti senza riscontro, il saldo calcolato da Stabilio non quadra con la banca.

Se è disponibile `render_dynamic_ui` e serve una vista interattiva, segui la skill `interactive-views`. Per confrontare i movimenti usa una tabella filtrabile. Una selezione non autorizza abbinamenti. Altrimenti prosegui in chat.

## Flusso

1. **Movimenti aggiornati.** Se il conto è collegato in open banking (`get_bank_connection`), `sync_bank_account` importa subito i movimenti nuovi. La banca consente circa quattro letture al giorno: oltre il limite va riprovato più tardi.
2. **Cosa manca.** `list_bank_movements` della gestione, filtrando i movimenti senza riscontro.
3. **Per ogni movimento**, chiama `suggest_bank_movement_matches`: propone le rate o le spese compatibili senza scrivere nulla. Mostra le proposte all'utente.
4. **Dopo la conferma**, chiudi il movimento con un solo tool:
   - entrata da un condomino: `reconcile_bank_movement` con `apartment_id` (ripartisce sulle rate dalla più vecchia) oppure con `allocations` per importi precisi su rate precise;
   - uscita per una spesa già registrata: `reconcile_bank_movement` con `expense_id`;
   - uscita per una spesa non ancora registrata: prima `create_expense` (con la voce del preventivo, così ha già il criterio di ripartizione), poi `reconcile_bank_movement` con il suo `expense_id`;
   - addebito di un F24 con una delega possibile indicata sul movimento: `confirm_f24_payment` con evidenza `bank_transaction` (skill `annual-tax-filing`), che registra anche la spesa. Se la corrispondenza è certa Stabilio l'ha già confermata da solo;
   - giroconti, entrate varie, anticipi e restituzioni all'amministratore, restituzione di quote di un fondo (`fund_payout`, con il fondo): `allocate_bank_movement`. `fund_payout` riduce il fondo per tutti: usalo solo se l'assemblea ha deliberato la restituzione. La quota del fondo di un'unità venduta resta all'unità; se il condominio la restituisce comunque al venditore, registrala come spesa ripartita al 100% sull'unità e paga quella spesa;
   - uscita che restituisce denaro a un proprietario o inquilino, anche passato (es. il conguaglio a credito al venditore dopo un subentro), o che paga più cose insieme: `split_bank_movement` con una riga per causale (`refund`, `expense_payment`, al massimo una tra `fund_payout` e `administrator_refund`). La somma delle righe è l'importo del movimento; va bene anche una sola riga `refund`. Mostra le righe all'utente prima di confermare.
5. **Verifica finale.** `get_bank_check` confronta il saldo calcolato con quello della banca alla data dell'ultimo movimento.

## Regole

- **Prima di cominciare, leggi la guida.** Le descrizioni dei tool di Stabilio sono brevi: regole complete, casi particolari e conferme richieste sono nella guida del server. Chiama `get_guide` con topic `"banca"` , `get_guide` con topic `"conti"` e, per rimborsi e uscite divise, `get_guide` con topic `"rimborsi"`; per un singolo tool, `get_guide` con `tool`. Prima di usare un tool per la prima volta leggi `get_guide` con `tool`: riporta anche la spiegazione di tutti i parametri, che nell'elenco dei tool è ridotta.
- Non abbinare mai senza conferma dell'utente quando ci sono più candidati o l'importo non coincide.
- Non creare una spesa per un'uscita che ne ha già una: controlla sempre le proposte prima.
- Un rimborso uscito dalla banca si registra sul movimento con `split_bank_movement`, non con `record_refund` (che è per i rimborsi pagati a mano, es. in contanti): altrimenti la banca lo conta due volte.
- Annullare il riscontro di un addebito F24 collegato a una delega riporta la delega e le sue ritenute da versare: dillo all'utente prima di farlo.
- Per annullare un'uscita divisa usa `reconcile_bank_movement` con `undo` true: si eliminano tutte le righe.
- Un versamento già registrato a mano senza movimento compare tra i candidati: collegalo con `existing_payment_id` invece di registrarne un secondo.
