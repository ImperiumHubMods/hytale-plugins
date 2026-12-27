# Changelog — ImperiumFiltro

## 1.0.7 — Português
- O antispam não guarda mais para sempre quem já falou: a cada minuto saem do histórico as contas sem mensagem nos últimos 30 segundos. O antispam funciona igual (sair e entrar continua não zerando nada). Vem no ImperiumCore 1.5.7.

## 1.0.7 — English
- The anti-spam no longer keeps everyone who ever talked forever: every minute, accounts with no message in the last 30 seconds leave the history. The anti-spam works the same (leaving and rejoining still resets nothing). Ships with ImperiumCore 1.5.7.

## 1.0.6 — Português
- O antispam passa a valer pelo filtro de chat do ImperiumCore 1.5.5 (`Texto.filtrarChat`): qualquer plugin de chat (clã, grupo, Reino) pergunta ao Core, com um histórico só para todos os canais. Sem este módulo, o Core ainda tira cores e links da mensagem — nunca passa o texto cru.

## 1.0.6 — English
- The anti-spam now works through the ImperiumCore 1.5.5 chat filter (`Texto.filtrarChat`): any chat plugin (clan, party, kingdom) asks the Core, with a single history for every channel. Without this module the Core still strips colours and links — raw text never goes through.

## 1.0.5 — Português
- O antispam único do servidor passou a morar neste módulo (vem no ImperiumCore 1.5.1). Ainda não está ligado em canal de chat: entra com o chat do ImperiumEssentials.

## 1.0.5 — English
- The server's single anti-spam now lives in this module (shipped in ImperiumCore 1.5.1). It is not wired to a chat channel yet: that comes with the ImperiumEssentials chat.

## 1.0.4 — Português
- Agora é um módulo do ImperiumCore 1.5.0 (não é mais um jar separado). Mesma pasta, config, `/filtro` e permissão `imperiumfiltro.admin`.

## 1.0.4 — English
- Now a module of ImperiumCore 1.5.0 (no longer a separate jar). Same folder, config, `/filtro` and `imperiumfiltro.admin` permission.

## 1.0.3 — Português
- Primeira versão pública.
- Esconde do console e do arquivo de log só os avisos conhecidos e inofensivos, com contagem por regra.
- Nunca esconde exceção; SEVERE só quando a regra permite.
- 9 regras padrão para servidores com mods, todas editáveis no `config.json`.
- `/filtro status`, `/filtro testar <linha>`, `/filtro ligar|desligar|zerar|recarregar`.
- Opções editáveis pelo painel de configurações do ImperiumCore 1.4+.
- Respostas no idioma de quem pede (pt-BR e en-US completos).

## 1.0.3 — English
- First public release.
- Hides only known, harmless warnings from the console and log file, with per-rule counters.
- Never hides exceptions; SEVERE only when the rule allows it.
- 9 default rules for modded servers, all editable in `config.json`.
- `/filtro status`, `/filtro testar <line>`, `/filtro ligar|desligar|zerar|recarregar`.
- Options editable through the ImperiumCore 1.4+ settings panel.
- Replies in the language of whoever asks (complete pt-BR and en-US).

### Versões anteriores / Previous versions
- 1.0.2 — respostas no idioma de quem pede e inglês completo / replies in the requester's language and complete English.
- 1.0.1 — opções no painel de configurações do ImperiumCore 1.4+ / options in the ImperiumCore 1.4+ settings panel.
- 1.0.0 — primeira versão: filtro do console e do log, 9 regras padrão / first version: console and log filter, 9 default rules.
