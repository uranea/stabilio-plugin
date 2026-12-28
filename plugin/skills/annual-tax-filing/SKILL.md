---
name: annual-tax-filing
description: Prepara in Stabilio la pratica fiscale annuale del condominio - Certificazioni Uniche (CU) dei fornitori con ritenuta d'acconto - dalla creazione alla consegna, passando per anomalie, stime da confermare e congelamento dei PDF. Usala per "prepara le CU 2026", "quali CU mancano?", "congela e consegna le certificazioni", "perché le ritenute non tornano con il riepilogo annuale?".
---

# Pratica fiscale annuale (CU dei fornitori)

> Serve il connettore Stabilio. Se i suoi tool non sono disponibili, segui la sezione "Se il connettore non è collegato" della skill `getting-started`.

Il condominio, come sostituto d'imposta, rilascia ogni anno una CU a ciascun fornitore a cui ha trattenuto una ritenuta. Stabilio precompila le CU dai pagamenti, le tiene in una pratica per anno d'imposta e produce i PDF. Non trasmette nulla all'Agenzia delle Entrate: la trasmissione resta dell'amministratore o del commercialista.

## Flusso

1. **Modo di lavoro.** `get_tax_filing` dice se la pratica esiste. Se no, o se la fiscalità è disattivata, chiedi all'utente chi trasmette le CU all'Agenzia e imposta `set_tax_filings_mode`: `self` (l'amministratore), `accountant` (il commercialista o un altro intermediario; preparazione, congelamento, PDF e consegna ai fornitori restano comunque in Stabilio), `off`. Serve un piano che include la fiscalità. Per `off` il tool chiede `confirm: true`: prima avverti l'utente che si spengono le CU del condominio: il registro delle ritenute resta nella sezione Fiscalità, e senza un piano che include la fiscalità le CU tornano solo con un piano che la include.
2. **Creare e precompilare.** `refresh_tax_filing` con l'anno d'imposta (se non lo indichi vale il precedente fino a ottobre e quello in corso da novembre, e la risposta dice quale ha usato: verificalo con l'utente): crea la pratica se manca e precompila le CU. Si ripete ogni volta che cambiano pagamenti o spese: aggiorna le bozze; le CU congelate non cambiano e le differenze compaiono nella risposta.
3. **Leggere il quadro.** `get_tax_filing`: CU in bozza, pronte, congelate da consegnare, consegnate e da annullare, anomalie, scadenze (consegna ai percipienti 16 marzo; trasmissione per causale) e quadratura con il riepilogo annuale. `get_tax_filing` elenca anche le CU (filtro `status`); `get_tax_certificate` per il dettaglio di una.
4. **Anomalie.** Per ognuna spiega il messaggio all'utente e risolvi:
   - dubbi su una voce: `resolve_tax_issue` con `include` (conta nella CU), `exclude` (esclusa: serve sempre un motivo, chiedilo all'utente) o `category` (cambia la causale);
   - anagrafica del fornitore incompleta: `update_tax_certificate` con `recipient`, e per riportarla nel contatto sempre `update_tax_certificate` con `copy_recipient_to_contact` e `confirm: true` (sovrascrive il profilo fiscale del contatto: chiedi prima conferma);
   - anomalie bloccanti della pratica (es. codice fiscale del firmatario mancante): finché ci sono, nessuna CU si congela, nemmeno quelle pronte. Non proporre il congelamento: risolvi prima e rifai `refresh_tax_filing`.
5. **Stime.** Gli importi stimati (non ricavati da fattura o pagamento) vanno mostrati all'utente e poi confermati con `update_tax_certificate` e `confirm_estimates`, o corretti riga per riga (`lines`, ogni riga indicata con il suo `subject`, es. `withholding:<uuid>`, come lo mostra `get_tax_certificate`).
6. **Congelare.** Per ogni CU pronta, dopo il via libera dell'utente, `finalize_tax_certificate` con `confirm: true`: crea una revisione immutabile e il PDF, e restituisce un link di download valido 1 ora (per uno nuovo, `get_tax_certificate`). Una modifica successiva genera una revisione nuova da congelare e riconsegnare.
   Una CU congelata che resta senza compensi (pagamento stornato, causale o fornitore cambiati) diventa "da annullare": non va consegnata; l'annullamento passa dalla trasmissione telematica, che Stabilio non fa ancora: avvisa l'utente.
7. **Consegnare.** Quando l'utente ha consegnato il PDF al fornitore (a mano, email, PEC o posta), `record_tax_certificate_delivery` con la data e il canale, dopo conferma. Il PDF si scarica dalla pagina della pratica nella web app o dal link temporaneo di `get_tax_certificate`, da dare all'utente.

## Quando rimandare al commercialista

- Causali fuori perimetro (es. locazioni brevi) e voci escluse come `out_of_scope`: Stabilio non le prepara.
- Dubbi sulle "altre somme non soggette" (codice 22): vanno verificate sulla fattura; nel dubbio non indovinare.
- Trasmissione delle CU di una pratica in modo `accountant`, correzioni su CU già trasmesse, trasmissione all'Agenzia e Modello 770.

## Regole

- **Prima di cominciare, leggi la guida.** Le descrizioni dei tool sono brevi: regole complete e conferme richieste sono nella guida del server. Chiama `get_guide` con topic `"ritenute"` e, per un singolo tool, `get_guide` con `tool`.
- **Cassa, non competenza.** Le CU contano i compensi pagati nell'anno d'imposta; `get_withholding_annual_summary` conta per anno della spesa. Se i due totali differiscono, la quadratura di `get_tax_filing` spiega la differenza (spese di altri anni, pagamenti dopo fine anno, voci escluse).
- **Forfettari e minimi.** Chi è in regime forfettario o dei minimi non subisce ritenuta: finisce fra le voci escluse con il motivo, non è un errore.
- Congelare e registrare le consegne richiedono sempre la conferma esplicita dell'utente: non farlo "in blocco" senza mostrare l'elenco delle CU coinvolte.
