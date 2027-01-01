---
name: getting-started
description: Configura Stabilio da zero per un amministratore di condominio nuovo, un passo alla volta - profilo, primo condominio, unità dal Catasto o da una tabella millesimale, condòmini, registro di anagrafe condominiale e primo preventivo. Usala quando l'utente è nuovo, non ha ancora condomini, chiede "da dove comincio?", vuole caricare un nuovo condominio o chiede il registro di anagrafe condominiale.
---

# Primi passi con Stabilio

Stabilio è un gestionale per amministratori di condominio che si usa per intero dalla conversazione, tramite il connettore Stabilio. Questa skill guida la configurazione iniziale. Procedi un passo alla volta e chiudi ogni passo prima di aprire il successivo.

## Se il connettore non è collegato

Le skill di Stabilio funzionano solo con il connettore Stabilio, che dà accesso ai tool (`get_onboarding_status`, `list_buildings` e gli altri). Se questi tool non sono disponibili non provare a improvvisare: spiega all'utente che deve prima collegare il connettore Stabilio al suo assistente, dalla sezione dei connettori, e accedere con il suo account da amministratore Stabilio. Chi non ha un account deve prima registrarsi sul sito di Stabilio, dove trova anche la guida al collegamento (sezione Integrazioni della documentazione) e l'assistenza.

Quando il connettore è collegato, riparti dal primo passo qui sotto.

## Flusso

1. **Stato attuale.** Chiama `get_onboarding_status`: dice cosa è già fatto e qual è il prossimo passo. Richiamalo dopo ogni passo. La web app di Stabilio mostra lo stesso avanzamento in tempo reale.
2. **Profilo.** Se mancano indirizzo o cellulare, chiedili e salvali con `update_my_profile`.
3. **Condominio.** Raccogli nome, indirizzo e codice fiscale del condominio, poi chiama `create_building`. Chiedi sempre se l'esercizio va da gennaio a dicembre. Se comincia in un altro mese, per esempio a maggio, passalo in `fiscal_year_start_month`: scadenze delle rate e controlli di chiusura dipendono da questo. `create_building` vuole anche il numero di rate predefinito (`default_installments`) e se attivare i solleciti automatici (`automatic_reminders_enabled`: promemoria delle rate in scadenza e solleciti di morosità via email, PEC o SMS; con i solleciti attivi anche i giorni di anticipo del promemoria, `installment_reminder_days`, di solito 7). Chiedi entrambe le cose all'utente: non sceglierle tu.
4. **Unità immobiliari.** Scegli con l'utente una delle due strade:
   - **Dal Catasto.** Chiama `preview_catasto_units`, che trova da sé foglio e particella dall'indirizzo. Se trova più particelle, chiedi quali appartengono al condominio e salvale con `set_building_parcels` prima di ripetere l'anteprima.
   - **Da un file o da un elenco** dell'utente (Excel, PDF della tabella millesimale, testo incollato). Leggi i dati e preparali come elenco di unità.

   Il Catasto non conosce i millesimi: chiedili all'utente o ricavali dalla tabella millesimale che fornisce. Prima di `create_apartments` mostra sempre l'elenco completo (unità, proprietari, millesimi) e aspetta la conferma.
5. **Condòmini.** I proprietari si creano insieme alle unità. Gli inquilini si aggiungono con `add_apartment_tenant` (cerca prima la persona con `search_users`, se non esiste usa `create_and_assign_user`). Creare o collegare una persona non le manda nessuna email: l'invito all'app parte solo con `invite_user`, da usare dopo averlo chiesto all'amministratore.
   Per il registro di anagrafe condominiale (art. 1130, n. 6 c.c.) chiama `get_condominium_registry`: in testa elenca i dati obbligatori mancanti. Chiedili all'utente, senza inventarli, e completali con `update_building` (codice fiscale del condominio), `update_apartment` (foglio, particella, subalterno: passa anche i valori attuali dell'unità, perché i campi facoltativi omessi si cancellano, tranne foglio e particella) e `update_building_user` (codice fiscale e indirizzo). Il codice fiscale e la sede dello studio si completano nelle impostazioni dell'app. La sicurezza delle parti comuni si legge con `list_obligations` e `safety_items=true` (basta l'accesso a Interventi e scadenze) e si compila con `update_safety_item`, una voce alla volta: riporta solo ciò che l'utente dice o che leggi nei documenti del condominio, e se non sa se un impianto c'è lascialo non indicato. Per la stampa usa `export_building_data` con `page=condominium-registry`.
6. **Primo preventivo.** Prosegui con la skill `budget-and-fees`.

## Regole

- **Prima di cominciare, leggi la guida.** Le descrizioni dei tool di Stabilio sono brevi: regole complete, casi particolari e conferme richieste sono nella guida del server. Chiama `get_guide` con topic `"primi_passi"` e `get_guide` con topic `"condomini"` e, per un singolo tool, `get_guide` con `tool`. Prima di usare un tool per la prima volta leggi `get_guide` con `tool`: riporta anche la spiegazione di tutti i parametri, che nell'elenco dei tool è ridotta.
- Quasi tutti i tool lavorano su un condominio (`building_id`). Se l'utente ne amministra più d'uno e non lo indica, ricavalo con `list_buildings` e chiedi quando c'è un dubbio.
- Se l'utente arriva da un altro gestionale (Danea), segui la procedura di import di Danea invece di ricreare tutto a mano: `get_danea_upload_info` spiega come caricare il backup. Anche alla conferma dell'import (`confirm_danea_import`) e alla conferma del controllo dei saldi (`confirm_danea_import_review`) servono numero di rate e scelta sui solleciti: chiedili all'utente. Nel controllo dei saldi `get_danea_import_review` mostra il numero di rate proposto da Danea.
- Per far arrivare documenti e fatture senza caricarli dalla conversazione, `get_forwarding_info` restituisce l'indirizzo email di acquisizione.
