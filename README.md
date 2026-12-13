# Stabilio, plugin per gli assistenti AI

Skill e connettore di [Stabilio](https://stabilio.cloud), il gestionale per amministratori di condominio, per Claude, ChatGPT, Codex e gli altri agenti compatibili.

La descrizione completa, le skill e le informazioni su dati e privacy sono nel [README del plugin](plugin/README.md).

## Struttura del repository

```
plugin/                      plugin per Claude (quello inviato alla directory di Anthropic)
  .claude-plugin/plugin.json manifesto
  .claude-plugin/icon.png    icona
  .mcp.json                  connettore https://mcp.stabilio.cloud/mcp
  skills/<nome>/SKILL.md     le skill, condivise da tutte le piattaforme
.claude-plugin/marketplace.json  marketplace per Claude Code (punta a plugin/)
.codex-plugin/plugin.json    manifesto per ChatGPT e Codex (usa le skill di plugin/)
.codex-mcp.json              connettore per OpenAI, con l'autorizzazione OAuth
skills.sh.json               dove skills.sh trova le skill
```

I file per OpenAI stanno fuori da `plugin/` perché la directory di Anthropic non accetta, dentro il plugin, configurazioni MCP con un blocco OAuth.

## Installazione

**Claude Code**

```
/plugin marketplace add uranea/stabilio-plugin
/plugin install stabilio@stabilio
```

**Claude (web e desktop) e Cowork**: installa il plugin Stabilio dalla directory dei plugin. Al primo utilizzo il connettore Stabilio ti chiede di accedere con il tuo account.

**ChatGPT e Codex**: installa il plugin Stabilio dalla directory dei plugin di OpenAI. Anche qui, al primo utilizzo, accedi con il tuo account Stabilio.

**skills.sh** (gli agenti supportati dalla CLI `skills`):

```
npx skills add uranea/stabilio-plugin
```

Questo comando installa solo le skill, non il connettore: aggiungilo a parte nella configurazione MCP del tuo agente, come server remoto HTTP all'indirizzo `https://mcp.stabilio.cloud/mcp`. Per esempio, nei client che usano il formato `mcpServers`:

```json
{
  "mcpServers": {
    "stabilio": {
      "type": "http",
      "url": "https://mcp.stabilio.cloud/mcp"
    }
  }
}
```

Al primo utilizzo si apre la pagina di accesso di Stabilio. Le istruzioni per i singoli client sono nella [documentazione](https://stabilio.cloud/docs/integrazioni/claude-desktop-mcp/).

## Licenza

MIT, vedi [LICENSE](LICENSE).
