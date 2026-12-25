![](banner.png)

**[⬇️ Baixar (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumIdioma-1.1.3)** · **[⬇️ Baixar no CurseForge](https://www.curseforge.com/hytale/mods/imperiumidioma)** · [💬 Ajuda no Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Relatar problema](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumIdioma — console e mensagens fixas do servidor em português

> Versão 1.1.3 · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Java 25 · Autor: ImperiumHub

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
- Nada é gravado em disco; tirar o jar desfaz tudo. Ao desligar, as trocas do texto fixo são desfeitas.
- Nunca traduz linhas de log técnicas (avisos de asset, carga de plugins, "Booted").

## Telas

Nenhuma. O plugin age sozinho ao ligar.

## Comandos

Nenhum, nem de jogador nem de administração. O resultado aparece no log ("Console em português: N textos trocados…").

## Permissões

Nenhuma.

## Configuração

Não tem arquivo de configuração. A tabela de frases fixas vem dentro do jar (`textos-fixos.tsv`, formato `inglês<TAB>português`). O idioma de origem é fixo em pt-BR e o idioma do console em en-US (o que o servidor do Hytale usa).

## Painel de configurações (ImperiumCore 1.4+)

Não se aplica: o ImperiumIdioma não tem opções nem permissões, por isso não aparece no painel de configurações nem no catálogo de permissões do ImperiumCore. Funciona igual com ou sem o Core.

## Banco de dados (opcional)

Não usa banco de dados nem arquivos: tudo acontece em memória. Não há modo "com banco" — o comportamento é o mesmo em qualquer servidor.

## Compatibilidade e recomendações

**Exigências (obrigatório)**
- Hytale 0.8.x (`ServerVersion` >=0.8.0 <0.9.0), testado na 0.8.3 · Java 25.
- Nenhuma dependência: funciona sozinho, sem o ImperiumCore.
- Usa campos internos do módulo de idiomas do servidor; uma atualização do Hytale pode exigir nova versão. Se os campos não forem encontrados, o plugin só avisa no log e o console segue em inglês (nada quebra).

**Integra com (opcional — funciona sem)**
- **Qualquer mod com tradução pt-BR** — as mensagens desses mods também passam a sair em português no console.
- **ImperiumFiltro** — os dois mexem na saída do console de forma encadeada (cada um repassa ao anterior); podem ficar juntos sem conflito.

**Recomendados**
- **ImperiumFiltro** — esconde do console os avisos repetidos e inofensivos; junto com o ImperiumIdioma, o console fica limpo e em português.
- Pacotes de tradução pt-BR dos mods que você usa (LuckPerms, EssentialsPlus e outros): quanto mais traduzido, mais português no console.

## Instalação

1. Pare o servidor.
2. Copie `ImperiumIdioma-1.1.2.jar` para a pasta `mods/`.
3. Suba o servidor e confira no log as linhas "Console em português" e "Texto fixo do servidor em português".

## Como traduzir

O plugin não tem textos próprios para traduzir: ele aplica o **pt-BR que o jogo e os mods já trazem**. Para melhorar a tradução de um mod, edite o arquivo de idioma pt-BR daquele mod. A tabela de frases fixas (`textos-fixos.tsv`) vem dentro do jar; sugestões de frases novas ou correções podem ser enviadas nos comentários da página do projeto.

## Auditoria e logs

O plugin não executa ações de jogador, por isso não grava auditoria. No log do servidor ele informa, a cada aplicação, quantos textos foram trocados, quantas chaves ficaram sem pt-BR e quantas chaves de plugins bilíngues foram mantidas em inglês. Falhas (campos internos não encontrados, evento indisponível) aparecem como aviso com a causa.

## Perguntas frequentes

**Ele altera arquivos do jogo?** Não. Tudo é feito em memória; para desfazer, basta tirar o jar.

**Jogadores com o jogo em inglês vão ver português?** Sim, nas mensagens que o servidor envia a partir das chaves do jogo base e dos mods sem inglês próprio. É um efeito colateral aceito: o plugin é feito para servidores brasileiros. Os plugins Imperium bilíngues continuam em inglês para esses jogadores.

**Algumas mensagens continuam em inglês.** São textos sem tradução pt-BR (o log informa quantos), linhas de log técnicas (de propósito não são traduzidas) ou descrições de plugins bilíngues mantidas em inglês.

**Preciso do ImperiumCore?** Não. Este plugin não depende de nada.

**Posso pôr o console em outro idioma (espanhol, por exemplo)?** Não nesta versão: a origem é fixa em pt-BR.

## Histórico de versões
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
| <img src="../ImperiumFiltro/icone.png" alt="" width="32"> | [ImperiumFiltro](../ImperiumFiltro/README.md) | Tira do console os avisos repetidos e inofensivos. |
| <img src="../ImperiumReino/icone.png" alt="" width="32"> | [ImperiumReino](../ImperiumReino/README.md) | Hologramas com dados ao vivo e guia do servidor. |
| <img src="../ImperiumVigia/icone.png" alt="" width="32"> | [ImperiumVigia](../ImperiumVigia/README.md) | API segura para agentes de IA da equipe. |
