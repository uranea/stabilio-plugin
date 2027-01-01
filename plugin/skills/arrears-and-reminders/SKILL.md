---
name: arrears-and-reminders
description: Gestisce i condòmini morosi in Stabilio - chi è in ritardo con le rate, solleciti di pagamento via email o PEC, pratiche di morosità con escalation, piani di rientro e coobbligati in solido. Usala per "chi non ha pagato?", "manda un sollecito", "concorda un piano di rientro", "passa la pratica al legale".
---

# Morosità e solleciti

> Serve il connettore Stabilio. Se i suoi tool non sono disponibili, segui la sezione "Se il connettore non è collegato" della skill `getting-started`.

Stabilio apre da solo una pratica di morosità quando le rate restano scadute, e manda in automatico i promemoria secondo l'escalation configurata. Questa skill serve per le azioni manuali e per decidere se gli invii automatici restano attivi.

Se è disponibile `render_dynamic_ui` e serve una vista interattiva, segui la skill `interactive-views`. Per esaminare le rate scadute usa una tabella filtrabile. Una selezione non autorizza invii. Altrimenti prosegui in chat.

## Vedere la situazione

- Morosi di un condominio: `list_delinquent_tenants`. Una voce per persona, con contatti, totale dovuto e tutte le sue rate scadute, anche su più unità.
- Pratiche aperte (tutti i condomini o uno solo): `list_delinquency_cases`; con `group_by: "person"` mostra il totale per persona e condominio, interessi inclusi, e il dettaglio delle unità filtrate. Con `metrics: true` il quadro d'insieme (totale in sofferenza, per anzianità e per condominio).
- Dettaglio di una pratica (importi, interessi, comunicazioni già inviate, piano di rientro): `get_delinquency_case`.
- Solleciti manuali già mandati per una rata: `get_reminder_history`.

## Azioni

- **Sollecito a un condomino**: `send_payment_reminder` con `user_id` e `recipient_type` presi da `list_delinquent_tenants`. Parte un messaggio solo con tutte le rate scadute della persona e il totale, anche se ha più unità: non mandare un sollecito per unità.
- **Sollecito di una sola rata**, solo se l'amministratore lo chiede: `send_payment_reminder` con `installment_id` e `recipient_id`.
- **Passo successivo dell'escalation** senza aspettare i giorni previsti: `transition_delinquency_case` con `escalate`. Prima mostra tutte le pratiche aperte della persona allo stesso livello nello stesso condominio e chiedi conferma per il gruppo. Con `confirm: true` basta una sola chiamata su una di queste pratiche. Un solo messaggio le fa avanzare insieme. Verifica gli ID inclusi nella risposta ed evita di ripetere l'operazione sulle altre unità perché invieresti il livello successivo.
- **Coobbligati in solido** (acquirente e venditore di un subentro, usufruttuario e nudo proprietario): `remind_delinquency_co_debtor`.
- **Piano di rientro** concordato: `create_delinquency_payment_plan`. Sospende l'escalation finché le rate del piano vengono pagate.
- **Avvocato incaricato**. Usa `get_delinquency_lawyer` con `building_id` per il riferimento del condominio. Aggiungi `case_id` per conoscere l’incarico effettivo di una pratica in fase legale, con email e PEC. Cerca il professionista nella rubrica con `list_contacts` e verifica la categoria avvocato con `get_contact`. In caso di omonimia chiedi quale scegliere.
- **Assegnazione**. Usa `set_delinquency_lawyer` con `building_id` e `contact_id`. Specifica anche `case_id` per cambiare solo quella pratica. Con `contact_id` a null la pratica torna a seguire il condominio. Senza `case_id` la modifica vale per tutte le pratiche senza incarico specifico e null rimuove il riferimento del condominio. L’assegnazione non invia comunicazioni e non cambia lo stato della pratica.
- **Chiusura**: `transition_delinquency_case` con `resolve` (debito saldato) o `legal` (passa al legale, fuori dall'escalation automatica).
- **Testi delle comunicazioni** del condominio: `list_communication_templates`, `upsert_communication_template`. Nei testi `{{building_iban}}` riporta l'IBAN del condominio su cui pagare: tienilo quando riscrivi un template. Se il condominio non ha l'IBAN, proponi di impostarlo con `update_building`.
- **Solleciti automatici del condominio**: `set_automatic_reminders`. Accende o spegne insieme i promemoria delle rate in scadenza e i solleciti di morosità automatici. Lo stato attuale è in `get_building`. Da spenti le pratiche restano aggiornate ma non avanzano, e gli invii manuali qui sopra restano possibili. Chiedi conferma prima di cambiarlo.

## Regole

- **Prima di cominciare, leggi la guida.** Le descrizioni dei tool di Stabilio sono brevi: regole complete, casi particolari e conferme richieste sono nella guida del server. Chiama `get_guide` con topic `"morosita"` e `get_guide` con topic `"rate"` e, per un singolo tool, `get_guide` con `tool`. Prima di usare un tool per la prima volta leggi `get_guide` con `tool`: riporta anche la spiegazione di tutti i parametri, che nell'elenco dei tool è ridotta.
- Ogni sollecito è un invio reale per email o PEC e non si può ritirare. Prima di inviare mostra destinatario, canale, rate (unità, scadenza, importo) e totale, e procedi solo con la conferma esplicita dell'amministratore. Per più condòmini, mostra l'elenco completo e chiedi una conferma per l'elenco.
- Prima di sollecitare controlla che il versamento non sia già arrivato in banca e non ancora abbinato (skill `bank-reconciliation`): sollecitare chi ha già pagato è l'errore più costoso.
- La PEC funziona solo se è configurata nelle impostazioni dell'amministratore: se il tool lo segnala, proponi l'email o spiega come configurarla.
- Una pratica con "sollecito automatico fermo: manca l'email" (o la PEC, o il cellulare) non riceve nulla finché il debitore non ha quel recapito; la segnala anche `get_priority_items`. Proponi di aggiungere il recapito con `update_building_user` o di inviare il sollecito con un altro canale.
- Se la rata arriva da Danea, verifica le quote nominative con `get_rate_schedule` e `detail: "full"`. Non sollecitare al subentrante il debito di un uscente. Se il riparto è da verificare, controlla prima gli importi e i versamenti con l’amministratore.
