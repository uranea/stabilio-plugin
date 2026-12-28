---
name: daily-priorities
description: Prepara il quadro della giornata di un amministratore di condominio con Stabilio - scadenze, obblighi normativi, segnalazioni di guasto, sinistri, morosità e documenti arrivati - e propone in che ordine affrontarli. Usala per domande come "cosa devo fare oggi?", "cosa scade questa settimana?", "a che punto sono i miei condomini?".
---

# Le priorità di oggi

> Serve il connettore Stabilio. Se i suoi tool non sono disponibili, segui la sezione "Se il connettore non è collegato" della skill `getting-started`.

Se è disponibile `render_dynamic_ui` e serve una vista interattiva, segui la skill `interactive-views`. Per un cruscotto filtrabile conserva i due gruppi di priorità e gli avvisi. Altrimenti prosegui in chat.

## Flusso

1. **Lista unica.** Parti sempre da `get_priority_items`. Copre tutti i condomini gestiti: casi in arrivo, avvisi, obblighi in scadenza, suggerimenti urgenti, import da confermare e spazio dei file quasi esaurito. Divide le voci in "da fare ora" (scadute o senza scadenza) e "prossimamente" (entro 30 giorni).
2. **Approfondisci solo dove serve.** Per una voce specifica usa il tool dell'area:
   - obblighi normativi (verifica ascensore, revisione caldaia, antincendio…): `list_obligations`, e `complete_obligation` quando l'utente dice che il controllo è stato fatto;
   - segnalazioni di guasto: `list_tickets`, `get_ticket`, e `list_pending_ticket_emails` per le email ancora da assegnare;
   - sinistri assicurativi: `list_claims`, `get_claim`;
   - morosità: `list_delinquency_cases` con `metrics: true` per il quadro d'insieme oppure con `group_by: "person"` per i totali per persona e condominio, interessi inclusi;
   - un solo condominio: `get_building_suggestions`.
3. **Rispondi in modo operativo.** Raggruppa per urgenza, poi per condominio. Per ogni voce indica cosa fare e proponi il passo successivo ("vuoi che prepari il sollecito?", "segno come completata la verifica?").

## Regole

- **Prima di cominciare, leggi la guida.** Le descrizioni dei tool di Stabilio sono brevi: regole complete, casi particolari e conferme richieste sono nella guida del server. Chiama `get_guide` con topic `"cruscotto"` e, per un singolo tool, `get_guide` con `tool`. Prima di usare un tool per la prima volta leggi `get_guide` con `tool`: riporta anche la spiegazione di tutti i parametri, che nell'elenco dei tool è ridotta.
- Non eseguire azioni che modificano dati o inviano comunicazioni solo perché compaiono nella lista: proponile e aspetta la conferma.
- Le voci sulle ritenute da versare (deleghe F24 da preparare, in scadenza, scadute, senza prova del versamento) arrivano da `get_priority_items` con il tool da usare di seguito: segui il flusso "Versamenti delle ritenute" della skill `annual-tax-filing`. Se la scadenza è passata, chiedi prima all'utente se l'F24 è già stato pagato. Stabilio non versa l'F24: registra solo il versamento fatto dall'utente.
- Se un condominio importato è "da confermare", spiega che finché non viene confermato non riceve comunicazioni (promemoria, solleciti, avvisi) e proponi di controllarne il riepilogo con `get_danea_import_review`.
- Se compaiono anagrafiche importate da Danea da verificare o nomi da dividere, mostra l'elenco di `list_danea_people_to_check`: per le anagrafiche dubbie (più persone, eredi, nomi di più parole) correggi il nome con `update_building_user` e segnale come verificate con `verify_danea_people`; per un import precedente mostra la divisione proposta prima/dopo e applicala con `split_danea_names` solo dopo la conferma dell'utente.
- Per "chi ha fatto cosa" usa `get_activity_log` (un condominio) o `get_my_activity` (l'utente).
