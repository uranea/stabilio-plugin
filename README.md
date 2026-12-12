# Stabilio, plugin per gli assistenti AI

Skill e connettore di [Stabilio](https://stabilio.cloud), il gestionale per amministratori di condominio, per Claude, ChatGPT, Codex e gli altri agenti compatibili.

La descrizione completa, le skill, l'installazione e le informazioni su dati e privacy sono nel [README del plugin](plugin/README.md).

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

## Installazione rapida

- **Claude Code**: `/plugin marketplace add uranea/stabilio-plugin`, poi `/plugin install stabilio@stabilio`.
- **skills.sh**: `npx skills add uranea/stabilio-plugin`, poi collega il connettore come spiegato nel [README del plugin](plugin/README.md).

## Licenza

MIT, vedi [LICENSE](LICENSE).
