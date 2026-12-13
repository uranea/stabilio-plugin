# Stabilio

Il plugin di Stabilio porta nel tuo assistente AI il lavoro quotidiano dell'amministratore di condominio. Con questo plugin puoi gestire dalla conversazione preventivi e rate, versamenti, riconciliazione bancaria, morosità e solleciti, assemblee e verbali, e la chiusura dell'esercizio, sui dati del tuo account [Stabilio](https://stabilio.cloud).

*English: Stabilio is condominium management software for Italian building administrators. This plugin connects your AI assistant to your Stabilio account and adds skills for the main workflows: budgets and fee schedules, payments, bank reconciliation, arrears, owners' meetings and year-end closing. The skills and the service are in Italian.*

## Cosa contiene

- **Il connettore Stabilio** (server MCP remoto su `https://mcp.stabilio.cloud/mcp`), con oltre 270 strumenti per leggere e aggiornare i dati dei tuoi condomini.
- **Sette skill** che spiegano all'assistente i flussi di lavoro, in che ordine usare gli strumenti e quando chiederti conferma:

| Skill | A cosa serve |
|---|---|
| `getting-started` | Configurare Stabilio da zero: profilo, condominio, unità dal Catasto, condòmini |
| `daily-priorities` | "Cosa devo fare oggi?": scadenze, obblighi, segnalazioni, morosità |
| `budget-and-installments` | Preventivo, approvazione, piano rate, versamenti |
| `bank-reconciliation` | Abbinare i movimenti bancari a rate e spese, quadratura con la banca |
| `arrears-and-reminders` | Morosi, solleciti via email o PEC, piani di rientro |
| `assemblies` | Convocazione, presenze e quorum, votazioni, verbale |
| `year-end-closing` | Controlli di chiusura, consuntivo, conguagli, archiviazione |

## Requisiti

Serve un account Stabilio da amministratore di condominio. Se non ne hai uno, registrati su [stabilio.cloud](https://stabilio.cloud).

## Primo utilizzo

Alla prima richiesta il connettore Stabilio apre la pagina di accesso: entra con il tuo account da amministratore e autorizza il collegamento. Gli altri modi di usare skill e connettore, anche con ChatGPT e Codex, sono descritti nel [repository](https://github.com/uranea/stabilio-plugin).

## Come si usa

Chiedi quello che ti serve in linguaggio naturale, per esempio:

- "Cosa devo fare oggi nei miei condomini?"
- "Prepara il preventivo 2027 di Via Roma 12 partendo da quello dell'anno scorso"
- "Riconcilia i movimenti bancari di novembre"
- "Chi non ha pagato la rata di ottobre? Prepara i solleciti"
- "Convoca l'assemblea ordinaria per il 15 marzo"
- "Posso chiudere l'esercizio 2026?"

Prima di ogni operazione che non si può annullare (invio di comunicazioni, eliminazioni, approvazioni e chiusure) l'assistente ti mostra cosa sta per fare e aspetta la tua conferma.

## Modelli AI usati da Stabilio

Alcuni tool del connettore passano la richiesta a un altro modello AI, che scrive la risposta o il testo restituito: le bozze di convocazioni, verbali e comunicazioni ai condòmini, l'analisi dei verbali, la lettura dei documenti e delle fatture caricati, l'interpretazione di estratti conto, letture dei contatori e file da importare, e i suggerimenti su preventivi, segnalazioni e riconciliazione bancaria. Questi testi sono generati dai modelli **Claude** di **Anthropic, PBC**, che li esegue sui propri server come sub-responsabile del trattamento di Stabilio (elenco completo su https://stabilio.cloud/sub-responsabili.html). Gli altri tool leggono e scrivono i dati di Stabilio senza passare da un modello AI.

*In English:* some tools of the Stabilio connector pass the user's request to another AI model that writes the answer (drafts of meeting notices, minutes and letters, document and invoice extraction, import parsing, suggestions). That model is Claude, run by Anthropic, PBC, as Stabilio's sub-processor.

## Dati e privacy

- Il plugin non contiene codice eseguibile: solo le istruzioni delle skill e il collegamento al connettore.
- L'accesso avviene con OAuth sul tuo account Stabilio: l'assistente vede e modifica soltanto i dati a cui hai accesso nell'app, con gli stessi permessi.
- Le richieste che fai all'assistente e i dati dei condomini che servono a rispondere passano tra il fornitore del tuo assistente AI e i server di Stabilio (`mcp.stabilio.cloud`, in Unione Europea).
- Alcune operazioni, quando le chiedi, contattano servizi esterni: invio di email e PEC ai condòmini, ricerche al Catasto, lettura dei movimenti dalla tua banca con il consenso open banking.
- Puoi scollegare l'assistente in qualsiasi momento dalle impostazioni di Stabilio.

Informativa privacy: https://stabilio.cloud/privacy · Termini di servizio: https://stabilio.cloud/termini

## Supporto

Per problemi o domande: [apri una segnalazione](https://github.com/uranea/stabilio-plugin/issues) oppure scrivi al supporto dal sito [stabilio.cloud](https://stabilio.cloud).

## Licenza

MIT, vedi [LICENSE](LICENSE).
