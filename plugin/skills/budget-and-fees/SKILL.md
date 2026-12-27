---
name: budget-and-fees
description: Prepara e approva il preventivo di un condominio con Stabilio e gestisce il piano rate che ne deriva - voci, criteri di ripartizione, millesimi, scadenze e importi delle rate, registrazione dei versamenti dei condòmini. Usala per "prepara il preventivo 2027", "approva il preventivo", "cambia le scadenze delle rate", "il signor X ha pagato", "chi è in regola con le rate?".
---

# Preventivo e rate

> Serve il connettore Stabilio. Se i suoi tool non sono disponibili, segui la sezione "Se il connettore non è collegato" della skill `getting-started`.

In Stabilio una gestione si chiama preventivo: ordinario (uno per esercizio) o straordinario (lavori, collegato all'ordinario). Approvando un preventivo si genera il piano rate di tutte le unità.

Se è disponibile `render_dynamic_ui` e serve una vista interattiva, segui la skill `interactive-views`. Per simulare variazioni di spesa usa `budget_scenario` con importi in centesimi. La simulazione non modifica il preventivo. Altrimenti prosegui in chat.

## Preparare il preventivo

1. **Base di partenza.** Di solito conviene `create_preventivo` con `from_chart_of_accounts: true`: una voce per ogni voce attiva del piano dei conti, con criterio di ripartizione e importo dell'anno prima. Le voci senza importo restano "da compilare".
2. **Voci.** Completa gli importi con `update_preventivo_item`, aggiungi voci con `add_preventivo_item`, togli quelle inutili con `delete_preventivo_item`. L'approvazione rifiuta le voci a 0 €.
3. **Millesimi.** Le voci si ripartiscono sulle tabelle millesimali (`list_millesimi_types`, `list_millesimi_values`). Se una tabella non somma 1000, segnalalo prima di approvare.
4. **Lavori straordinari.** `create_preventivo_straordinario`, collegato all'ordinario dello stesso esercizio.

## Approvare

- Prima di `approve_preventivo` riepiloga voci, totale e numero di rate (quello impostato sul condominio, di default 4) e chiedi conferma. L'approvazione genera il piano rate in un'unica operazione.
- Se l'assemblea ha deliberato date o importi diversi, impostali dopo con il tool che modifica le rate del piano. Il totale di ogni unità deve restare quello del preventivo.
- `unapprove_preventivo` riporta in bozza ma **elimina il piano rate**: usalo solo con conferma esplicita e mai se ci sono pagamenti confermati.

## Versamenti

- Un versamento di un condomino (bonifico, assegno, contanti) si registra con `record_apartment_payment`, che lo ripartisce dalle rate più vecchie. Prima chiedi conferma di importo, data e pagatore.
- Se il versamento compare nell'estratto conto, non registrarlo a mano: abbinalo al movimento bancario (skill `bank-reconciliation`), altrimenti risulta due volte.
- Per vedere chi è in regola: `get_rate_schedule` con `detail: "full"`, oppure `get_balances` per i saldi per unità.

## Regole

- **Prima di cominciare, leggi la guida.** Le descrizioni dei tool di Stabilio sono brevi: regole complete, casi particolari e conferme richieste sono nella guida del server. Chiama `get_guide` con topic `"preventivi"`, `"ripartizione"` e `"rate"` e, per un singolo tool, `get_guide` con `tool`. Prima di usare un tool per la prima volta leggi `get_guide` con `tool`: riporta anche la spiegazione di tutti i parametri, che nell'elenco dei tool è ridotta.
- Gli importi nei tool sono in euro, salvo dove il tool dice diversamente.
- Un saldo positivo è un credito del condomino, uno negativo un debito.
- I saldi di apertura dell'esercizio vengono dalla chiusura del precedente. `set_balance` li sovrascrive a mano: usalo solo per il primo esercizio caricato in Stabilio, e con conferma.
- Per rate importate da Danea usa le quote nominative di `get_rate_schedule` con `detail: "full"`. Una scadenza può essere condivisa fra uscente e subentrante. Mostra il dovuto e il pagato di ciascuno, anche se manca un utente collegato.
