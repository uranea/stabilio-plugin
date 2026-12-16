---
name: bank-reconciliation
description: Riconcilia l'estratto conto del condominio in Stabilio - abbina ogni movimento bancario a un versamento delle rate o a una spesa, registra giroconti e anticipi dell'amministratore, verifica che il saldo calcolato quadri con la banca. Usala per "riconcilia la banca", "ci sono movimenti senza riscontro?", "il saldo non torna con l'estratto conto".
---

# Riconciliazione bancaria

> Serve il connettore Stabilio. Se i suoi tool non sono disponibili, segui la sezione "Se il connettore non è collegato" della skill `getting-started`.

Ogni movimento del conto corrente del condominio deve avere un riscontro: un versamento delle rate, una spesa, oppure un movimento di cassa (giroconto, entrata varia, anticipo o restituzione all'amministratore). Finché ci sono movimenti senza riscontro, il saldo calcolato da Stabilio non quadra con la banca.

## Flusso

1. **Movimenti aggiornati.** Se il conto è collegato in open banking (`get_bank_connection`), `sync_bank_account` importa subito i movimenti nuovi. La banca consente circa quattro letture al giorno: oltre il limite va riprovato più tardi.
2. **Cosa manca.** `list_bank_movements` della gestione, filtrando i movimenti senza riscontro.
3. **Per ogni movimento**, chiama `suggest_bank_movement_matches`: propone le rate o le spese compatibili senza scrivere nulla. Mostra le proposte all'utente.
4. **Dopo la conferma**, chiudi il movimento con un solo tool:
   - entrata da un condomino: `reconcile_bank_movement` con `apartment_id` (ripartisce sulle rate dalla più vecchia) oppure con `allocations` per importi precisi su rate precise;
   - uscita per una spesa già registrata: `reconcile_bank_movement` con `expense_id`;
   - uscita per una spesa non ancora registrata: prima `create_expense` (con la voce del preventivo, così ha già il criterio di ripartizione), poi `reconcile_bank_movement` con il suo `expense_id`;
   - giroconti, entrate varie, anticipi e restituzioni all'amministratore: `allocate_bank_movement`.
5. **Verifica finale.** `get_bank_check` confronta il saldo calcolato con quello della banca alla data dell'ultimo movimento.

## Regole

- **Prima di cominciare, leggi la guida.** Le descrizioni dei tool di Stabilio sono brevi: regole complete, casi particolari e conferme richieste sono nella guida del server. Chiama `get_guide` con topic `"banca"` e `get_guide` con topic `"conti"` e, per un singolo tool, `get_guide` con `tool`. Prima di usare un tool per la prima volta leggi `get_guide` con `tool`: riporta anche la spiegazione di tutti i parametri, che nell'elenco dei tool è ridotta.
- Non abbinare mai senza conferma dell'utente quando ci sono più candidati o l'importo non coincide.
- Non creare una spesa per un'uscita che ne ha già una: controlla sempre le proposte prima.
- Un versamento già registrato a mano senza movimento compare tra i candidati: collegalo con `existing_payment_id` invece di registrarne un secondo.
