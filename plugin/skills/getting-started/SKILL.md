---
name: getting-started
description: Configura Stabilio da zero per un amministratore di condominio nuovo, un passo alla volta - profilo, primo condominio, unità dal Catasto o da una tabella millesimale, condòmini e primo preventivo. Usala quando l'utente è nuovo, non ha ancora condomini, chiede "da dove comincio?" o vuole caricare un nuovo condominio.
---

# Primi passi con Stabilio

Stabilio è un gestionale per amministratori di condominio che si usa per intero dalla conversazione, tramite il connettore Stabilio. Questa skill guida la configurazione iniziale. Procedi un passo alla volta e chiudi ogni passo prima di aprire il successivo.

## Se il connettore non è collegato

Le skill di Stabilio funzionano solo con il connettore Stabilio, che dà accesso ai tool (`get_onboarding_status`, `list_buildings` e gli altri). Se questi tool non sono disponibili, per esempio perché le skill sono state installate da sole con `npx skills add`, non provare a improvvisare: spiega all'utente che deve prima collegare il connettore al suo assistente.

- Indirizzo del connettore: `https://mcp.stabilio.cloud/mcp` (server MCP remoto, trasporto HTTP).
- Si aggiunge come connettore personalizzato o server MCP nelle impostazioni dell'assistente. In un client a riga di comando basta di solito una voce `stabilio` con questo URL e tipo `http` nella configurazione MCP.
- Al primo utilizzo si apre la pagina di accesso di Stabilio: l'utente entra con il suo account e autorizza il collegamento. Serve un account da amministratore; chi non lo ha si registra su https://stabilio.cloud.
- Istruzioni passo per passo: https://stabilio.cloud/docs/integrazioni/claude-desktop-mcp/. Assistenza: https://stabilio.cloud/supporto.html.

Quando il connettore è collegato, riparti dal primo passo qui sotto.

## Flusso

1. **Stato attuale.** Chiama `get_onboarding_status`: dice cosa è già fatto e qual è il prossimo passo. Richiamalo dopo ogni passo. La web app di Stabilio mostra lo stesso avanzamento in tempo reale.
2. **Profilo.** Se mancano indirizzo o cellulare, chiedili e salvali con `update_my_profile`.
3. **Condominio.** Raccogli nome, indirizzo e codice fiscale del condominio, poi chiama `create_building`. Chiedi sempre se l'esercizio va da gennaio a dicembre. Se comincia in un altro mese, per esempio a maggio, passalo in `fiscal_year_start_month`: scadenze delle rate e controlli di chiusura dipendono da questo.
4. **Unità immobiliari.** Scegli con l'utente una delle due strade:
   - **Dal Catasto.** Chiama `preview_catasto_units`, che trova da sé foglio e particella dall'indirizzo. Se trova più particelle, chiedi quali appartengono al condominio e salvale con `set_building_parcels` prima di ripetere l'anteprima.
   - **Da un file o da un elenco** dell'utente (Excel, PDF della tabella millesimale, testo incollato). Leggi i dati e preparali come elenco di unità.

   Il Catasto non conosce i millesimi: chiedili all'utente o ricavali dalla tabella millesimale che fornisce. Prima di `create_apartments` mostra sempre l'elenco completo (unità, proprietari, millesimi) e aspetta la conferma.
5. **Condòmini.** I proprietari si creano insieme alle unità. Gli inquilini si aggiungono con `add_apartment_tenant` (cerca prima la persona con `search_users`, se non esiste usa `create_and_assign_user`). Creare o collegare una persona non le manda nessuna email: l'invito all'app parte solo con `invite_user`, da usare dopo averlo chiesto all'amministratore.
6. **Primo preventivo.** Prosegui con la skill `budget-and-installments`.

## Regole

- **Prima di cominciare, leggi la guida.** Le descrizioni dei tool di Stabilio sono brevi: regole complete, casi particolari e conferme richieste sono nella guida del server. Chiama `get_guide` con topic `"primi_passi"` e `get_guide` con topic `"condomini"` e, per un singolo tool, `get_guide` con `tool`. Se la descrizione di un tool rimanda a `get_guide`, leggila prima di usarlo.
- Quasi tutti i tool lavorano su un condominio (`building_id`). Se l'utente ne amministra più d'uno e non lo indica, ricavalo con `list_buildings` e chiedi quando c'è un dubbio.
- Se l'utente arriva da un altro gestionale (Danea), segui la procedura di import di Danea invece di ricreare tutto a mano: `get_danea_upload_info` spiega come caricare il backup.
- Per far arrivare documenti e fatture senza caricarli dalla conversazione, `get_forwarding_info` restituisce l'indirizzo email di acquisizione.
