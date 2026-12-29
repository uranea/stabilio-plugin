---
name: assemblies
description: Organizza un'assemblea condominiale con Stabilio dall'inizio alla fine - ordine del giorno, convocazione con modulo di delega, invio per PEC o email, registro presenze e quorum, votazioni con le maggioranze di legge, verbale, PDF e invio del verbale. Usala per "convoca l'assemblea", "registra le presenze", "scrivi il verbale", "manda il verbale ai condòmini".
---

# Assemblee

> Serve il connettore Stabilio. Se i suoi tool non sono disponibili, segui la sezione "Se il connettore non è collegato" della skill `getting-started`.

Il ciclo di vita di un'assemblea è: bozza → convocata → svolta (oppure annullata).

Se è disponibile `render_dynamic_ui` e serve una vista interattiva, segui la skill `interactive-views`. Per visualizzare il quorum usa `progress` con i totali del server. Per una bozza usa `editable_table` solo se la guida lo prevede e il registro ha una versione. Altrimenti prosegui in chat.

## 1. Preparazione e convocazione

1. `create_assemblea` con date di prima e seconda convocazione, luogo e ordine del giorno.
2. `generate_convocazione_draft` scrive la lettera di convocazione con il modulo di delega e la salva. Falla rileggere all'amministratore; le correzioni si salvano con `update_convocazione`.
3. Allegati (preventivo, rendiconto, documenti dei lavori): si collegano all'assemblea e partono con la convocazione.
4. Destinatari e canali disponibili: `list_convocazione_recipients`.
5. **Invio.** `send_convocazione` è un invio reale e irreversibile. Prima mostra testo (`get_convocazione`), destinatari e canale (PEC o email), e procedi solo con la conferma esplicita.
6. Dopo l'invio porta l'assemblea a convocata con `set_assemblea_status` (`scheduled`).

## 2. Il giorno dell'assemblea

1. **Presenze.** `set_assemblea_attendance`, unità per unità: in persona, per delega (serve il nome del delegato) o assente. Indica anche presidente, segretario e in quale convocazione si è tenuta. Per una bozza interattiva conserva la `register_version` letta con `get_assemblea_register`. Verifica i dati iniziali e chiedi conferma esplicita in chat prima di passare la stessa versione come `expected_version`. Se manca o cambia, oppure il server segnala un conflitto, rileggi il registro e chiedi una nuova conferma. Non salvare mai una demo.
2. **Quorum.** `get_assemblea_register` restituisce il registro con il quorum costitutivo (art. 1136 c.c.) e gli avvisi sulle deleghe (art. 67 disp. att. c.c.). Se il quorum non c'è, l'assemblea non può deliberare: dillo chiaramente.
3. **Votazioni.** `record_assemblea_votes` per ogni punto all'ordine del giorno. Con `default_vote` si assegna un voto a tutti i presenti non elencati, per esempio "tutti favorevoli tranne…". Il tool restituisce l'esito secondo la maggioranza di legge.

## 3. Verbale

1. `generate_minutes_draft` scrive la bozza. Se presenze e voti sono registrati li riporta esattamente: basta aggiungere le note sulla discussione.
2. Correzioni con `update_verbale`.
3. `analyze_verbale` propone gli avvisi da creare dalle delibere (lavori, scadenze di pagamento) senza salvare nulla.
4. `confirm_verbale` rende il verbale definitivo, porta l'assemblea a svolta e crea gli avvisi scelti. Chiedi conferma: dopo non si modifica più.
5. `generate_verbale_pdf` per il documento di stampa, poi `send_verbale` per l'invio, con la stessa conferma esplicita della convocazione.

## Regole

- **Prima di cominciare, leggi la guida.** Le descrizioni dei tool di Stabilio sono brevi: regole complete, casi particolari e conferme richieste sono nella guida del server. Chiama `get_guide` con topic `"assemblee"` e, per un singolo tool, `get_guide` con `tool`. Prima di usare un tool per la prima volta leggi `get_guide` con `tool`: riporta anche la spiegazione di tutti i parametri, che nell'elenco dei tool è ridotta.
- Usa i dati del registro (`get_assemblea_register`), non stime: quorum e maggioranze dipendono dai millesimi di Proprietà generale e dal numero di teste.
- Un'assemblea che non si terrà va annullata con `set_assemblea_status` (`cancelled`), non eliminata.
