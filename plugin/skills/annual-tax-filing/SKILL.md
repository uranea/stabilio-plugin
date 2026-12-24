---
name: annual-tax-filing
description: Prepara in Stabilio la pratica fiscale annuale del condominio - Certificazioni Uniche (CU) dei fornitori con ritenuta d'acconto - dalla creazione alla consegna e al file telematico per l'Agenzia, passando per anomalie, stime da confermare, congelamento dei PDF, esiti, scarti, sostituzioni e annullamenti. Usala per "prepara le CU 2026", "quali CU mancano?", "congela e consegna le certificazioni", "genera il file delle CU da inviare", "registra l'esito della trasmissione", "perché le ritenute non tornano con il riepilogo annuale?".
---

# Pratica fiscale annuale (CU dei fornitori)

> Serve il connettore Stabilio. Se i suoi tool non sono disponibili, segui la sezione "Se il connettore non è collegato" della skill `getting-started`.

Il condominio, come sostituto d'imposta, rilascia ogni anno una CU a ciascun fornitore a cui ha trattenuto una ritenuta. Stabilio precompila le CU dai pagamenti, le tiene in una pratica per anno d'imposta e produce i PDF. Genera anche il file telematico da trasmettere, ma non lo invia all'Agenzia delle Entrate: l'invio lo fa l'amministratore o il commercialista con il software dell'Agenzia (vedi "Trasmissione").

## Flusso

1. **Modo di lavoro.** `get_tax_filing` dice se la pratica esiste. Se no, o se la fiscalità è disattivata, chiedi all'utente chi trasmette le CU all'Agenzia e imposta `set_tax_filings_mode`: `self` (l'amministratore), `accountant` (il commercialista o un altro intermediario; preparazione, congelamento, PDF e consegna ai fornitori restano comunque in Stabilio), `off`. Serve un piano che include la fiscalità. Per `off` il tool chiede `confirm: true`: prima avverti l'utente che si spengono le CU del condominio: il registro delle ritenute resta nella sezione Fiscalità, e senza un piano che include la fiscalità le CU tornano solo con un piano che la include.
2. **Creare e precompilare.** `refresh_tax_filing` con l'anno d'imposta (se non lo indichi vale il precedente fino a ottobre e quello in corso da novembre, e la risposta dice quale ha usato: verificalo con l'utente): crea la pratica se manca e precompila le CU. Si ripete ogni volta che cambiano pagamenti o spese: aggiorna le bozze; le CU congelate non cambiano e le differenze compaiono nella risposta.
3. **Leggere il quadro.** `get_tax_filing`: CU in bozza, pronte, congelate da consegnare, consegnate, da annullare e lo stato della trasmissione (da trasmettere, in attesa di esito, accolte, scartate, da sostituire), anomalie, scadenze (consegna ai percipienti 16 marzo; trasmissione per causale) e quadratura con il riepilogo annuale. `get_tax_filing` elenca anche le CU (filtro `status`: draft, ready, to_transmit, in_submission, accepted, rejected, to_replace, to_cancel, cancelling, cancelled, delivered); `get_tax_certificate` per il dettaglio di una.
4. **Anomalie.** Per ognuna spiega il messaggio all'utente e risolvi:
   - dubbi su una voce: `resolve_tax_issue` con `include` (conta nella CU), `exclude` (esclusa: serve sempre un motivo, chiedilo all'utente) o `category` (cambia la causale);
   - anagrafica del fornitore incompleta: `update_tax_certificate` con `recipient`, e per riportarla nel contatto sempre `update_tax_certificate` con `copy_recipient_to_contact` e `confirm: true` (sovrascrive il profilo fiscale del contatto: chiedi prima conferma);
   - anomalie bloccanti della pratica (es. codice fiscale del firmatario mancante): finché ci sono, nessuna CU si congela, nemmeno quelle pronte. Non proporre il congelamento: risolvi prima e rifai `refresh_tax_filing`.
5. **Stime.** Gli importi stimati (non ricavati da fattura o pagamento) vanno mostrati all'utente e poi confermati con `update_tax_certificate` e `confirm_estimates`, o corretti riga per riga (`lines`, ogni riga indicata con il suo `subject`, es. `withholding:<uuid>`, come lo mostra `get_tax_certificate`).
6. **Congelare.** Per ogni CU pronta, dopo il via libera dell'utente, `finalize_tax_certificate` con `confirm: true` (o `freeze_ready_tax_certificates` per tutte le pronte, mostrando prima l'elenco; le rifiutate tornano col motivo): crea una revisione immutabile e il PDF, e restituisce un link di download valido 1 ora (per uno nuovo, `get_tax_certificate`). Una modifica successiva genera una revisione nuova da congelare e riconsegnare.
   Una CU congelata che resta senza compensi (pagamento stornato, causale o fornitore cambiati) diventa "da annullare": non va consegnata: si annulla con `cancel_tax_certificate` (vedi "Trasmissione").
7. **Consegnare.** Quando l'utente ha consegnato il PDF al fornitore (a mano, email, PEC o posta), `record_tax_certificate_delivery` con la data e il canale, dopo conferma. Il PDF si scarica dalla pagina della pratica nella web app o dal link temporaneo di `get_tax_certificate`, da dare all'utente.

## Trasmissione

Il file telematico (formato CUR) si genera solo per anni d'imposta di cui Stabilio ha il tracciato: oggi il 2025 (CU 2026). Per l'anno successivo la generazione è bloccata finché l'Agenzia non pubblica le specifiche (di norma a metà gennaio): dillo all'utente, non aggirare il blocco.

1. **Prepara.** Congela le CU pronte (passo 6). `list_tax_submissions` mostra le forniture già generate, le CU trasmissibili (ordinarie e correzioni), quelle da congelare e quelle bloccate col motivo. Mai CU ordinarie e correzioni nello stesso file: sono due tipi di fornitura (`ordinary`, `corrections`) e il tipo di operazione lo decide Stabilio dallo stato della CU, non l'utente.
2. **Modo `accountant`.** Prima `update_tax_filing` con `intermediary` (`tax_code`, `name`, `prepared_by` `withholding_agent` o `intermediary`, `commitment_date`): senza, la generazione è bloccata. Per toglierlo `intermediary: null`. In modo `self` il fornitore del file è l'amministratore.
3. **Genera.** `create_tax_submission` con `kind` e, se l'utente ne esclude qualcuna, `certificate_ids`; richiede `confirm: true`. Restituisce il file con un link valido 1 ora (`get_tax_submission` ne dà uno nuovo). Dai il file all'utente: lo controlla con il software dell'Agenzia, lo importa in Desktop Telematico e lo invia (o lo passa al commercialista). Una fornitura generata e non inviata si elimina con `delete_tax_submission` (`confirm: true`): le CU tornano come prima.
4. **Registra l'invio.** Quando l'utente ha inviato, `record_tax_submission_sent` con data (non futura) e protocollo della fornitura (17 cifre, dalla ricevuta di trasmissione), dopo conferma. Da qui la fornitura e il suo file non cambiano più.
5. **Ricevuta.** Se l'utente ha la ricevuta dell'esito, `get_tax_receipt_upload_info` spiega come caricarla (PDF o testo, fino a 10 MB): il connettore non legge i file del suo dispositivo. Una volta caricata, `get_tax_submission` riporta il link per scaricarla.
6. **Registra l'esito.** `record_tax_submission_outcome` con `confirm: true`, nelle due forme:
   - file scartato per intero: `result: "file_rejected"` e `reason` dalla ricevuta;
   - file elaborato: `result: "processed"` e `items` con una voce per **ogni** CU della fornitura: `progressive` (la riga nel file, da `get_tax_submission`), `outcome` `accepted` con `accepted_progressive`, oppure `rejected` con `reason`. Il **progressivo attribuito** è quello che il servizio telematico assegna a ogni CU accolta e che sta nella ricevuta: non è il progressivo del file e non va mai presunto uguale. Insieme al protocollo identifica la CU accolta. Chiedi all'utente di leggerlo dalla ricevuta; se non lo ha, non inventarlo.
   L'esito è immutabile: ricontrolla i dati con l'utente prima di registrarlo. Se il server rifiuta (progressivo sconosciuto, CU mancanti, riferimenti non validi) riporta il messaggio e correggi con `get_tax_submission`.
7. **Scarti.** Una CU scartata torna da correggere: `update_tax_certificate` (nuova revisione in bozza), congela e reinvia in una nuova fornitura. Se a essere scartata è una sostituzione, resta valida la versione accolta prima; se è un annullamento, la CU resta da annullare.
8. **Sostituzioni.** Dopo l'accoglimento, una modifica genera una revisione nuova: congelala e trasmettila in una fornitura di correzioni (sostituzione, con il riferimento alla versione accolta). Una CU in attesa di esito si può modificare ma non congelare.
9. **Annullamenti.** `cancel_tax_certificate` con `reason` e `confirm: true`. È un'operazione distruttiva: chiedi sempre conferma. Una CU mai accolta e senza compensi si annulla subito, senza trasmettere, e non si può ripristinare; una CU accolta passa a "annullamento richiesto" e va trasmessa in una fornitura di correzioni. Con `withdraw: true` si ritira la richiesta finché non è in una fornitura. Per togliere compensi a una CU non basta annullarla: si usano le esclusioni (`resolve_tax_issue`). Una CU annullata perché rimasta senza compensi torna da trasmettere da sola, con `refresh_tax_filing`, se i compensi ricompaiono (anomalia `cancelled_compensations_returned`). Una CU annullata di proposito con i compensi ancora in contabilità resta annullata anche dopo l'aggiornamento (anomalia `cancelled_with_compensations`): chiedi all'utente se va certificata di nuovo; se sì, `reactivate_tax_certificate` con `confirm: true` la riporta da congelare o da trasmettere, altrimenti escludi i compensi con `resolve_tax_issue`. Dopo un annullamento accolto la CU riattivata si trasmette come ordinaria.

Una CU scartata con compensi resta fra le priorità finché non è reinviata e accolta. Se la fiscalità è disattivata o il piano è sceso, restano consentiti lettura, download, registrazione di invii ed esiti, ma non la generazione.

## Quando rimandare al commercialista

- Causali fuori perimetro (es. locazioni brevi) e voci escluse come `out_of_scope`: Stabilio non le prepara.
- Dubbi sulle "altre somme non soggette" (codice 22): vanno verificate sulla fattura; nel dubbio non indovinare.
- Invio vero e proprio all'Agenzia (Desktop Telematico, Entratel o Fisconline), esiti poco chiari della ricevuta e Modello 770. In modo `accountant` il file lo consegna l'utente al commercialista, che lo invia.

## Regole

- **Prima di cominciare, leggi la guida.** Le descrizioni dei tool sono brevi: regole complete e conferme richieste sono nella guida del server. Chiama `get_guide` con topic `"ritenute"` e, per un singolo tool, `get_guide` con `tool`.
- **Cassa, non competenza.** Le CU contano i compensi pagati nell'anno d'imposta; `get_withholding_annual_summary` conta per anno della spesa. Se i due totali differiscono, la quadratura di `get_tax_filing` spiega la differenza (spese di altri anni, pagamenti dopo fine anno, voci escluse).
- **Forfettari e minimi.** Chi è in regime forfettario o dei minimi non subisce ritenuta: finisce fra le voci escluse con il motivo, non è un errore.
- Congelare, generare una fornitura, registrare invii, esiti e consegne, annullare ed eliminare richiedono sempre la conferma esplicita dell'utente: non farlo "in blocco" senza mostrare l'elenco delle CU coinvolte.
