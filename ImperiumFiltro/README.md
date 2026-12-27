![](banner.png)

**[⬇️ Baixar (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumFiltro-1.0.3)** · **[⬇️ Baixar no CurseForge](https://www.curseforge.com/hytale/mods/imperiumfiltro)** · [💬 Ajuda no Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Relatar problema](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumFiltro — console limpo, sem esconder problema de verdade

> ⚠️ **Este plugin agora faz parte do ImperiumCore.** Tudo o que está descrito aqui vem dentro do **ImperiumCore 1.5.8** (ou mais novo) e
> este jar separado não recebe mais atualizações. Instale só o ImperiumCore e remova o `ImperiumFiltro` da pasta `mods/` — a configuração continua valendo.

> Versão 1.0.7 · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Java 25 · Autor: ImperiumHub
>
> **Desde a 1.0.4 o ImperiumFiltro vem dentro do ImperiumCore 1.5.0** como módulo. Não existe mais jar separado: instale só o Core.

## O que faz

Servidores com muitos mods enchem o console e o arquivo de log com avisos repetidos e inofensivos — e aí o aviso que importa se perde no meio. O ImperiumFiltro **esconde só os avisos já conhecidos e investigados**, contando quantas vezes cada um apareceu.

A regra de ouro: **nunca esconde uma linha com exceção** (stack trace, "Caused by:"), e uma linha **SEVERE** só é escondida se a regra disser explicitamente que pode. Tudo o que não estiver na lista continua aparecendo.

O comando `/filtro status` mostra quantas linhas cada regra escondeu, e `/filtro testar` diz se uma linha seria escondida e por qual regra — bom para conferir uma regra nova antes de confiar nela.

## Recursos

- Filtra o console e, opcionalmente, o arquivo de log do servidor (`logs/*_server.log`).
- Liga o mais cedo possível (no carregamento do jar, antes dos outros plugins), para pegar também os avisos que saem durante a partida.
- Regras por etiqueta do registrador (obrigatória) + começo exato da mensagem e/ou expressão regular.
- Nunca esconde exceção; SEVERE só com `severo: true`.
- Contagem por regra e uma linha de resumo no log a cada N minutos (só quando algo foi escondido).
- Liga/desliga em tempo real (até o próximo reinício) e zera contagens.
- Se o filtro falhar por qualquer motivo, a linha é escrita normalmente — nenhum aviso se perde por defeito do plugin.
- 9 regras padrão para avisos comuns em servidores com mods (buffer nativo, SLF4J duplicado, versão alvo de plugins, chaves sem uso em assets, interação de enxada/adubo, checagem de atualização, TagSet, cavernas).
- Responde no idioma de quem pede (pt-BR ou en-US); no console, no idioma padrão do servidor.

## Telas

Nenhuma: é uma ferramenta de console para a equipe. Com o ImperiumCore 1.4+, as opções do `config.json` podem ser editadas pela tela de Configurações do Core (veja abaixo).

## Comandos

### Jogadores
Nenhum.

### Administração

| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| `/filtro status` | `/filtro status` | Situação do filtro e linhas escondidas por regra | `imperiumfiltro.admin` | Chat/console |
| `/filtro recarregar` | `/filtro recarregar` | Relê o `config.json` (regras) e os textos | `imperiumfiltro.admin` | Chat/console |
| `/filtro ligar` | `/filtro ligar` | Liga o filtro (até o próximo reinício) | `imperiumfiltro.admin` | Chat/console |
| `/filtro desligar` | `/filtro desligar` | Desliga: tudo volta a aparecer (até o próximo reinício) | `imperiumfiltro.admin` | Chat/console |
| `/filtro zerar` | `/filtro zerar` | Zera as contagens | `imperiumfiltro.admin` | Chat/console |
| `/filtro testar` | `/filtro testar <linha do log>` | Diz se a linha seria escondida (como aviso e como SEVERE) e por qual regra | `imperiumfiltro.admin` | Chat/console |

O console do servidor pode usar todos os subcomandos.

## Permissões

| Nó | Quem deve ter | O que libera |
|---|---|---|
| `imperiumfiltro.admin` | Administradores | Todos os subcomandos de `/filtro` |

## Configuração

Arquivo: `mods/ImperiumHub_ImperiumFiltro/config.json` (criado no primeiro início). Recarregar: `/filtro recarregar`.

| Chave | Padrão | O que faz |
|---|---|---|
| `idioma` | `pt-BR` | Idioma padrão dos textos do plugin |
| `prefixo` | `&8[&6Filtro&8] &r` | Prefixo das mensagens no chat |
| `ativo` | `true` | Liga/desliga o filtro inteiro (o `/filtro ligar/desligar` não grava no arquivo) |
| `filtrarArquivo` | `true` | Filtra também o arquivo de log do servidor, além do console (vale no próximo reinício) |
| `minutosResumo` | `60` | Uma linha de resumo no log a cada N minutos, só quando algo foi escondido (0 = nunca) |
| `regras` | 9 regras | Lista de regras; cada uma com `nome`, `etiqueta` (começo do nome do registrador, sem colchetes — obrigatório), `trecho` (começo exato da mensagem), `regex` (casa a partir do começo), `severo` (pode esconder SEVERE) e `nota` (só documentação) |

Regras padrão: `reallocate`, `slf4j-provedor`, `slf4j-subtipo`, `versao-de-plugin`, `chaves-sem-uso`, `enxada-e-adubo`, `checar-atualizacao`, `tagset-papel-ausente`, `cavernas-anonimas`. Revise-as para o seu servidor: são avisos vistos na 0.8.3 com mods de conteúdo; apague as que não se aplicam e acrescente as suas.

## Painel de configurações (ImperiumCore 1.4+)

Com o ImperiumCore 1.4 ou mais novo, todas as opções do `config.json` são editáveis pela tela **Menu do Reino › Equipe › Configurações** (`/imperiumconfig`, permissão `imperiumcore.config.editar`), com revisão antes de gravar, cópia do arquivo anterior e recarga automática. A lista `regras` aparece só para leitura (é uma estrutura) — edite-a no arquivo e use `/filtro recarregar`.

A permissão `imperiumfiltro.admin` aparece no catálogo `/permissoes` e no LuckPerms (`/lp tree`, editor web), com autocompletar via `/permissoes dar <grupo|jogador> <nome> <Tab>`.

Sem o Core 1.4, edita-se o `config.json` e usa-se `/filtro recarregar`.

## Banco de dados (opcional)

Não usa banco de dados: só o `config.json`. O comportamento é o mesmo em qualquer servidor.

## Compatibilidade e recomendações

**Exigências (obrigatório)**
- Hytale 0.8.x (`ServerVersion` >=0.8.0 <0.9.0), testado na 0.8.3 · Java 25.
- **ImperiumCore** (qualquer versão; a 1.4+ traz o painel de configurações).

**Integra com (opcional — funciona sem)**
- **LuckPerms** — gerencia a permissão `imperiumfiltro.admin`.
- **ImperiumIdioma** — os dois mexem na saída do console de forma encadeada; funcionam juntos sem conflito.

**Recomendados**
- **ImperiumIdioma** — console em português; com o filtro, o console fica limpo e legível.
- Servidores com muitos mods de conteúdo (criaturas, blocos, geração de mundo) são os que mais ganham com o filtro.

## Instalação

1. Pare o servidor.
2. Copie `ImperiumCore-1.5.0.jar` (ou mais novo) para a pasta `mods/`. O filtro já vem dentro dele.
   - **Vindo da 1.0.3 ou anterior:** tire o `ImperiumFiltro-*.jar` de `mods/`. A pasta `mods/ImperiumHub_ImperiumFiltro/`, o `config.json`, o `/filtro` e a permissão `imperiumfiltro.admin` continuam os mesmos. Se o jar antigo ficar, o módulo espera desligado (nunca dois filtros ao mesmo tempo); `/imperiumcore status` mostra o estado.
   - Para desligar só o filtro: `modulos.filtro.ligado: false` no `config.json` do Core (vale no próximo reinício).
3. Suba o servidor; o `config.json` é criado com as regras padrão.
4. Depois de um tempo, use `/filtro status` para ver o que foi escondido.
5. Para incluir um aviso novo: teste com `/filtro testar <linha>`, adicione a regra no `config.json` e use `/filtro recarregar`.

## Como traduzir

Os textos ficam em `mods/ImperiumHub_ImperiumFiltro/idiomas/` (`pt-BR.lang` padrão, `en-US.lang` completo). As respostas do `/filtro` saem no idioma do jogo de quem pede (pt → pt-BR, en → en-US); no console, no padrão do servidor. Para outro idioma, crie `idiomas/<código>.lang` (ex.: `es-ES.lang`) com as mesmas chaves — sem recompilar; chave que faltar cai no padrão. Com o ImperiumCore, `/imperiumcore idioma exportar` gera o arquivo modelo e `/imperiumcore idioma conferir` aponta chaves faltando ou sobrando. Depois, `/filtro recarregar`.

## Auditoria e logs

O filtro não executa ações de jogo. Tudo o que ele faz vai para o log do servidor: instalação no console e no arquivo, ligar/desligar por comando, zerar contagens, recarga das regras, regras inválidas e o resumo periódico de quantas linhas cada regra escondeu. Ao desligar o servidor, registra o total escondido na sessão.

## Perguntas frequentes

**Vou deixar de ver um erro importante?** Linhas com exceção nunca são escondidas, e SEVERE só é escondida se a regra tiver `severo: true`. O que não estiver na lista sempre aparece.

**Desliguei com /filtro desligar e voltou depois de reiniciar.** O comando vale até o próximo reinício; para desligar de vez, use `ativo: false` no `config.json` (ou pela tela de Configurações do Core 1.4+).

**Como escrevo uma regra?** Informe a `etiqueta` (nome do registrador sem colchetes, ex.: `AssetStore`) e o `trecho` com o começo exato da mensagem, ou uma `regex` que case a partir do começo. Teste antes com `/filtro testar`.

**O arquivo de log também fica limpo?** Sim, com `filtrarArquivo: true` (padrão).

**Alguns avisos do começo do boot continuam aparecendo.** O que sai antes de os plugins carregarem (cabeçalho do boot, por exemplo) fica no log como sempre.

## Histórico de versões

- **1.0.7** (27/12/2026) — o histórico do antispam é limpo a cada minuto (contas sem fala nos últimos 30 s saem); vem no ImperiumCore 1.5.7.
- **1.0.6** (27/12/2026) — o antispam entra no filtro de chat do ImperiumCore 1.5.5 (`Texto.filtrarChat`), um histórico para todos os canais.
- **1.0.5** (26/12/2026) — passa a guardar o antispam único do servidor (vem no ImperiumCore 1.5.1); ainda sem canal de chat ligado.
- **1.0.4** (26/12/2026) — vira módulo do ImperiumCore 1.5.0; mesmo comportamento, mesma pasta, config e permissão.
- **1.0.3** (23/12/2026) — notas das regras de fábrica revisadas.
- **1.0.2** — o `/filtro` responde no idioma de quem pede; textos em inglês completos.
- **1.0.1** — opções editáveis pelo painel de configurações do ImperiumCore 1.4+.
- **1.0.0** — primeira versão: filtro do console e do arquivo de log, 9 regras padrão, `/filtro status|testar|ligar|desligar|zerar|recarregar`.

## Licença
Copyright © 2026 ImperiumHub. Todos os direitos reservados. Uso grátis em qualquer servidor de Hytale, pessoal ou comercial. Pode configurar e traduzir à vontade. Proibido revender ou redistribuir o plugin, original ou modificado, fora do CurseForge e do repositório oficial (github.com/ImperiumHubMods/hytale-plugins).

## Combina com

| | Plugin | |
|---|---|---|
| <img src="../ImperiumIdioma/icone.png" alt="" width="32"> | [ImperiumIdioma](../ImperiumIdioma/README.md) | Migrado: agora vem dentro do ImperiumCore. |
| <img src="../ImperiumRegistro/icone.png" alt="" width="32"> | [ImperiumRegistro](../ImperiumRegistro/README.md) | Registro de blocos e baús, com desfazer. |
| <img src="../ImperiumVigia/icone.png" alt="" width="32"> | [ImperiumVigia](../ImperiumVigia/README.md) | Migrado: agora vem dentro do ImperiumRegistro. |
