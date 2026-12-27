# Changelog — ImperiumIdioma

## 1.1.5 — Português
- Jogo em português de Portugal (e pt-AO, pt-MZ, pt-GW, pt-CV, pt-ST, pt-TL) recebe o pt-BR em vez do inglês.
- Frase pt-BR com marcador diferente do inglês fica em inglês sozinha (nunca mensagem quebrada); se a tradução inteira falhar, tudo volta ao inglês, o servidor segue e o aviso vai ao log e à auditoria.
- `correcoes.lang` na pasta do Idioma: suas correções por cima das de fábrica (linha com marcador errado ou chave inexistente é recusada com aviso).
- `/imperiumidioma status|auditar|recarregar` (permissão `imperiumidioma.admin`) e tela Tradução; o auditor grava `auditoria-ingles.txt`.

## 1.1.5 — English
- Game in Portuguese from Portugal (and pt-AO, pt-MZ, pt-GW, pt-CV, pt-ST, pt-TL) gets pt-BR instead of English.
- A pt-BR phrase with a placeholder different from the English stays in English on its own (never a broken message); if the whole translation fails, everything goes back to English, the server keeps running and the warning goes to the log and the audit log.
- `correcoes.lang` in the Idioma folder: your corrections on top of the factory ones (a line with a wrong placeholder or a missing key is refused with a warning).
- `/imperiumidioma status|auditar|recarregar` (`imperiumidioma.admin` permission) and the Tradução screen; the auditor writes `auditoria-ingles.txt`.

## 1.1.4 — Português
- Agora é um módulo do ImperiumCore 1.5.0 (não é mais um jar separado). O comportamento não mudou.

## 1.1.4 — English
- Now a module of ImperiumCore 1.5.0 (no longer a separate jar). Behaviour unchanged.

## 1.1.3 — Português
- Primeira versão pública.
- Console do servidor em português: o pt-BR do jogo e dos mods é aplicado por cima do inglês do console, só em memória.
- 62 frases fixas do servidor traduzidas (ajuda de comando, exemplos, erros de argumento) no console e no chat.
- Correção de traduções oficiais erradas ("Dobro" → "Decimal").
- Plugins Imperium bilíngues mantêm o próprio inglês.
- Nenhum arquivo do jogo alterado; tirar o jar desfaz tudo. Não exige nenhum outro plugin.
- **1.1.3:** recompilação com o aviso de licença (`LICENSE.txt`) dentro do jar; código igual à 1.1.2.

## 1.1.3 — English
- First public release.
- Server console in Portuguese: the game's and mods' pt-BR is applied over the console's English, in memory only.
- 62 fixed server phrases translated (command help, examples, argument errors) in console and chat.
- Fix for wrong official translations ("Dobro" → "Decimal").
- Bilingual Imperium plugins keep their own English.
- No game file is changed; removing the jar undoes everything. Requires no other plugin.
- **1.1.3:** rebuilt with the licence notice (`LICENSE.txt`) inside the jar; same code as 1.1.2.

### Versões anteriores / Previous versions
- 1.1.1 — plugins Imperium bilíngues mantêm o próprio inglês / bilingual Imperium plugins keep their own English.
- 1.1.0 — texto fixo do servidor traduzido no console e no chat / server fixed text translated in console and chat.
- 1.0.0 — console em português, em memória / console in Portuguese, in memory.
