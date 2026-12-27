![](banner.png)

**[⬇️ Baixar (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumIdioma-1.1.3)** · **[⬇️ Baixar no CurseForge](https://www.curseforge.com/hytale/mods/imperiumidioma)** · [💬 Ajuda no Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Relatar problema](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumIdioma — console e mensagens fixas do servidor em português

> ⚠️ **Este plugin agora faz parte do ImperiumCore.** Tudo o que está descrito aqui vem dentro do **ImperiumCore 1.5.8** (ou mais novo) e
> este jar separado não recebe mais atualizações. Instale só o ImperiumCore e remova o `ImperiumIdioma` da pasta `mods/` — a configuração continua valendo.

> Versão 1.1.5 · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Java 25 · Autor: ImperiumHub
>
> **Desde a 1.1.4 o ImperiumIdioma vem dentro do ImperiumCore 1.5.0** como módulo. Não existe mais jar separado: instale só o Core.

## O que faz

O servidor do Hytale escreve no console **sempre em inglês**, mesmo quando o jogo tem a tradução pt-BR completa: ajuda de comando, erros como "Sender must be a player" e mensagens dos mods aparecem em inglês para quem administra. Um pacote de idioma comum não resolve, porque o jogo base carrega os textos antes de qualquer mod e a primeira definição de cada texto vence.

O ImperiumIdioma resolve isso **em memória**, sem alterar nenhum arquivo do jogo: ele copia cada texto do pt-BR por cima do mesmo texto em inglês que o console usa. Isso acontece ao ligar, no fim do boot e sempre que o servidor publica mensagens novas. Texto que não tem versão em pt-BR fica como está.

Ele também traduz o **texto fixo** do servidor que não passa pelo sistema de idiomas — ajuda de comando ("Argument Types", exemplos), nomes e exemplos dos tipos de argumento e erros de leitura ("Player not found", "Invalid integer") — tanto no console quanto no chat do jogador. Linhas de log técnicas nunca são traduzidas, para não quebrar ferramentas que procuram esses textos em inglês.

## Recursos

- Console em português usando a tradução pt-BR do próprio jogo e dos mods instalados.
- Reaplica automaticamente no fim do boot e sempre que as mensagens do servidor mudam.
- Tabela de 62 frases fixas do servidor traduzidas (ajuda de comando, exemplos, erros de argumento), no console e no chat.
- Corrige traduções oficiais erradas conhecidas (ex.: tipo de argumento "Double" traduzido como "Dobro" → "Decimal").
- Plugins Imperium que já trazem inglês de verdade (chaves `imperium…` com en-US diferente do pt-BR) não são sobrescritos: quem joga com o cliente em inglês vê a descrição dos comandos deles em inglês (no console, essas descrições ficam em inglês).
- Jogador com o jogo em português de Portugal (e de Angola, Moçambique etc.) recebe o pt-BR. Antes caía no inglês, porque o jogo não tem pt-PT.
- Tradução quebrada nunca chega ao jogador: se o pt-BR de uma frase tem marcador diferente do inglês (`{nome}`, `%s`…), aquela frase fica em inglês. Se a tradução inteira falhar, tudo volta ao inglês e o servidor segue; o aviso vai ao log e à auditoria.
- Correções suas por cima das de fábrica, no arquivo `correcoes.lang`, sem mexer no jar.
- `/imperiumidioma auditar` lista o que ainda está sem pt-BR, o que está igual ao inglês e os marcadores errados.
- A tradução é feita em memória: nenhum arquivo do jogo é alterado. Ao desligar, as trocas do texto fixo são desfeitas.
- Nunca traduz linhas de log técnicas (avisos de asset, carga de plugins, "Booted").

## Telas

**Tradução** (`/imperiumidioma` sem argumento): estado da tradução e botões para auditar e recarregar.

## Comandos

| Comando | O que faz | Permissão |
|---|---|---|
| `/imperiumidioma status` | Quantos textos foram trocados, quantos ficaram sem pt-BR e se a contingência foi usada | `imperiumidioma.admin` |
| `/imperiumidioma auditar` | Lista o que falta traduzir e os marcadores errados; grava `auditoria-ingles.txt` | `imperiumidioma.admin` |
| `/imperiumidioma recarregar` | Relê o `correcoes.lang` e aplica de novo | `imperiumidioma.admin` |

O console pode usar todos.

## Permissões

| Nó | Quem deve ter | O que libera |
|---|---|---|
| `imperiumidioma.admin` | Administradores | `/imperiumidioma` e a tela Tradução |

## Configuração

Pasta `mods/ImperiumHub_ImperiumIdioma/`:
- `correcoes.lang` — suas correções, uma por linha: `chave = texto`. Ficam por cima das correções de fábrica. Linha com marcador diferente do inglês ou chave que não existe é recusada com aviso no log.
- `auditoria-ingles.txt` — gerado pelo `/imperiumidioma auditar`.

A tabela de frases fixas continua dentro do jar (`textos-fixos.tsv`). Para desligar só a tradução: `modulos.idioma.ligado: false` no `config.json` do ImperiumCore (vale no próximo reinício).

## Painel de configurações (ImperiumCore 1.4+)

A permissão `imperiumidioma.admin` aparece no catálogo de permissões do Core. O liga/desliga do módulo fica no `config.json` do Core (`modulos.idioma.ligado`).

## Banco de dados (opcional)

Não usa banco de dados. A tradução acontece em memória; os únicos arquivos são o `correcoes.lang` (seu) e o relatório do auditor.

## Compatibilidade e recomendações

**Exigências (obrigatório)**
- Hytale 0.8.x (`ServerVersion` >=0.8.0 <0.9.0), testado na 0.8.3 · Java 25.
- ImperiumCore 1.5.0 ou mais novo (o Idioma vem dentro dele).
- Usa campos internos do módulo de idiomas do servidor; uma atualização do Hytale pode exigir nova versão. Se os campos não forem encontrados, o plugin só avisa no log e o console segue em inglês (nada quebra).

**Integra com (opcional — funciona sem)**
- **Qualquer mod com tradução pt-BR** — as mensagens desses mods também passam a sair em português no console.
- **ImperiumFiltro** — também é módulo do Core; os dois mexem na saída do console de forma encadeada e convivem sem conflito.

**Recomendados**
- **ImperiumFiltro** — esconde do console os avisos repetidos e inofensivos; junto com o ImperiumIdioma, o console fica limpo e em português.
- Pacotes de tradução pt-BR dos mods que você usa (LuckPerms, EssentialsPlus e outros): quanto mais traduzido, mais português no console.

## Instalação

1. Pare o servidor.
2. Copie `ImperiumCore-1.5.0.jar` (ou mais novo) para a pasta `mods/`. O Idioma já vem dentro dele.
   - **Vindo da 1.1.3 ou anterior:** tire o `ImperiumIdioma-*.jar` de `mods/`. Se ele ficar, o módulo espera desligado; `/imperiumcore status` mostra o estado.
3. Suba o servidor e confira no log as linhas "Console em português" e "Texto fixo do servidor em português".

## Como traduzir

O plugin não tem textos próprios para traduzir: ele aplica o **pt-BR que o jogo e os mods já trazem**. Para melhorar a tradução de um mod, edite o arquivo de idioma pt-BR daquele mod. A tabela de frases fixas (`textos-fixos.tsv`) vem dentro do jar; sugestões de frases novas ou correções podem ser enviadas nos comentários da página do projeto.

## Auditoria e logs

O plugin não executa ações de jogador, por isso não grava auditoria. No log do servidor ele informa, a cada aplicação, quantos textos foram trocados, quantas chaves ficaram sem pt-BR e quantas chaves de plugins bilíngues foram mantidas em inglês. Falhas (campos internos não encontrados, evento indisponível) aparecem como aviso com a causa.

## Perguntas frequentes

**Ele altera arquivos do jogo?** Não. Tudo é feito em memória; para desfazer, desligue o módulo (`modulos.idioma.ligado: false`) e reinicie.

**Jogadores com o jogo em inglês vão ver português?** Sim, nas mensagens que o servidor envia a partir das chaves do jogo base e dos mods sem inglês próprio. É um efeito colateral aceito: o plugin é feito para servidores brasileiros. Os plugins Imperium bilíngues continuam em inglês para esses jogadores.

**Algumas mensagens continuam em inglês.** São textos sem tradução pt-BR (o log informa quantos), linhas de log técnicas (de propósito não são traduzidas) ou descrições de plugins bilíngues mantidas em inglês.

**Preciso do ImperiumCore?** Sim, desde a 1.1.4: o Idioma vem dentro do Core 1.5.0.

**Posso pôr o console em outro idioma (espanhol, por exemplo)?** Não nesta versão: a origem é fixa em pt-BR.

## Histórico de versões
- **1.1.5** (26/12/2026) — pt-PT e variantes recebem o pt-BR; frase com marcador errado fica em inglês e, se tudo falhar, volta ao inglês sem parar o servidor; `correcoes.lang`; `/imperiumidioma status|auditar|recarregar` e tela Tradução.
- **1.1.4** (26/12/2026) — vira módulo do ImperiumCore 1.5.0; comportamento igual.
- **1.1.3** (23/12/2026) — recompilação com o aviso de licença (`LICENSE.txt`) dentro do jar; código igual à 1.1.2.

- **1.1.2** (23/12/2026) — descrição do plugin revisada; nada muda no funcionamento.
- **1.1.1** — plugins Imperium bilíngues mantêm o próprio inglês (não são sobrescritos pelo pt-BR).
- **1.1.0** — tradução do texto fixo do servidor (ajuda de comando, exemplos, erros de argumento) no console e no chat; correção de "Dobro" → "Decimal".
- **1.0.0** — console em português: pt-BR copiado por cima do en-US em memória, reaplicado no boot e quando as mensagens mudam.

## Licença
Copyright © 2026 ImperiumHub. Todos os direitos reservados. Uso grátis em qualquer servidor de Hytale, pessoal ou comercial. Pode configurar e traduzir à vontade. Proibido revender ou redistribuir o plugin, original ou modificado, fora do CurseForge e do repositório oficial (github.com/ImperiumHubMods/hytale-plugins).

## Combina com

| | Plugin | |
|---|---|---|
| <img src="../ImperiumFiltro/icone.png" alt="" width="32"> | [ImperiumFiltro](../ImperiumFiltro/README.md) | Migrado: agora vem dentro do ImperiumCore. |
| <img src="../ImperiumReino/icone.png" alt="" width="32"> | [ImperiumReino](../ImperiumReino/README.md) | Hologramas com dados ao vivo e guia do servidor. |
| <img src="../ImperiumVigia/icone.png" alt="" width="32"> | [ImperiumVigia](../ImperiumVigia/README.md) | Migrado: agora vem dentro do ImperiumRegistro. |
