![](banner.png)

[💬 Ajuda no Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Relatar problema](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumHistoria — história com NPCs, Guilda dos Aventureiros e Ofícios

> Versão 1.2.1 · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Java 25 · Autor: ImperiumHub

## O que faz
O ImperiumHistoria traz três sistemas de progressão contados por NPCs.

**A Sombra sobre o Reino:** uma história em 5 capítulos de 5 etapas cada, contada por NPCs perto do spawn. Cada etapa tem falas próprias
e objetivos — ir até um lugar, derrotar criaturas, coletar blocos ou colheita, fabricar, entregar itens ao NPC, entrar numa masmorra,
vencer um chefe. O NPC da vez aparece **no mapa e na bússola**. Em três momentos o jogador faz **escolhas** que mudam falas futuras e o
título final. Cada capítulo pode pedir um nível mínimo de RPG.

**Guilda dos Aventureiros:** um quadro com contratos de caça, masmorra, coleta e entrega que se renova a cada 6 horas. Cumprir contratos
dá dinheiro e **reputação** em 6 níveis, que libera mais contratos ao mesmo tempo, bônus no pagamento, contratos melhores e títulos.

**Ofícios do Reino:** uma camada de prestígio sobre as habilidades de ofício do MMOSkillTree. Ao chegar aos graus Aprendiz (10), Oficial
(25), Mestre (50) e Grão-Mestre (100), o jogador ganha prêmio uma única vez (inclusive retroativo), anúncio e títulos.

Tudo aparece no **Livro do Aventureiro**, uma tela com abas História, Guilda, Ofícios e Títulos; as conversas com NPCs abrem numa tela de
diálogo com botões. O conteúdo inteiro (NPCs, capítulos, falas, escolhas, contratos, ofícios) fica num arquivo editável.

## Recursos
- 5 capítulos × 5 etapas, com escolhas que mudam falas e o título final; conteúdo inteiro editável em `historia.json`.
- 9 tipos de objetivo: `MATAR`, `QUEBRAR`, `COLHER`, `CRAFTAR`, `CHEFE`, `MASMORRA`, `MUNDO`, `DISTANCIA`, `ENTREGAR`.
- Gatilhos a partir de eventos que o jogo e os mods já disparam (bloco colocado por jogador não conta como coleta).
- Marcador no mapa do NPC da vez, título na tela e lembrete ao entrar.
- Guilda com quadro por jogador, prazos, reputação e tetos diários de dinheiro, chaves e contratos.
- Ofícios com graus de prestígio sobre 13 habilidades do MMOSkillTree (só lê o nível; não dá XP).
- Títulos ganhos podem ser mostrados ou escondidos no chat pelo próprio jogador.
- Prêmios por comandos configuráveis (dinheiro, chaves), XP do RPGLeveling e títulos por grupo de permissão.
- **Nada entregue em dobro:** cada parte de cada recompensa é uma operação única, com prova no arquivo do jogador; auditoria central e
  modo seguro.
- Banco MariaDB/MySQL opcional (espelho para uma página de crônica num site).
- Todas as opções do `config.json` editáveis dentro do jogo com o ImperiumCore 1.4+.

## Telas
- `/historia` — **Livro do Aventureiro** na aba **História** (etapa atual, objetivos, capítulos); `/guilda` abre na aba **Guilda** (quadro,
  contratos, reputação); `/oficios` na aba **Ofícios** (graus de cada ofício); aba **Títulos** (mostrar/esconder no chat).
- **Diálogo** — abre ao clicar no NPC (ou `/historia falar <npc>`): falas, aceitar etapa, entregar itens, concluir, escolher.
- `/historiaadm` — **painel de ADM**: ver jogador, objetivos, quadro, etapa, reputação, ofício, contrato, falar com NPC, resetar (história,
  guilda, ofícios, tudo) e ver NPC; jogador escolhido numa lista dos online. Cada botão roda o comando com as permissões de quem clica;
  ação perigosa mostra a linha exata antes. `simular` segue no chat.

Caminho no **Menu do Reino** (com o ImperiumEssentials): **Equipe › História (admin)**. O Livro abre pelos comandos.

As telas seguem o molde padrão das telas Imperium (caminho no topo, abas, Voltar, Início, Voltar ao menu com o ImperiumEssentials,
Fechar; ação perigosa pede Confirmar/Cancelar). Sugestão de nicks ao digitar os comandos (Tab).

## Comandos
### Jogadores
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| /historia | `/historia` | Abre o Livro do Aventureiro na aba História | livre | Tela |
| falar | `/historia falar <npc>` | Conversa com um NPC (até `distanciaFalar` blocos; é o que o clique no NPC executa) | livre | Tela |
| diario | `/historia diario` | Etapa atual e objetivos | livre | Chat |
| titulo | `/historia titulo <id>` | Mostra/esconde um título no chat | livre | Chat |
| /guilda | `/guilda` | Abre o Livro na aba Guilda | livre | Tela |
| contratos | `/guilda contratos` | Quadro de contratos | livre | Chat |
| aceitar | `/guilda aceitar <id>` | Aceita um contrato | livre | Chat |
| desistir | `/guilda desistir <id>` | Desiste de um contrato | livre | Chat |
| renovar | `/guilda renovar` | Renova o quadro na hora (reputação Prata ou mais) | livre | Chat |
| entregar | `/guilda entregar` | Entrega itens de contratos de entrega | livre | Chat |
| /oficios | `/oficios` | Abre o Livro na aba Ofícios | livre | Tela |
| lista | `/oficios lista` | Graus de cada ofício | livre | Chat |

### Administração (`imperiumhistoria.admin`)
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| /historiaadm | `/historiaadm` | Abre o painel de ADM | `imperiumhistoria.admin` | Tela |
| status | `/historiaadm status` | Resumo e integrações detectadas | `imperiumhistoria.admin` | Chat |
| recarregar | `/historiaadm recarregar` | Relê config, `historia.json` e idiomas | `imperiumhistoria.admin` | Chat |
| ver | `/historiaadm ver <nick>` | Progresso de um jogador | `imperiumhistoria.admin` | Chat |
| premios | `/historiaadm premios <nick>` | Recompensas do jogador (a entregar, com a equipe, recusadas) | `imperiumhistoria.admin` | Chat |
| etapa | `/historiaadm etapa <nick> <etapa>` | Põe o jogador numa etapa (ex.: `c1e1`) | `imperiumhistoria.admin` | Chat |
| objetivos | `/historiaadm objetivos <nick>` | Objetivos atuais do jogador | `imperiumhistoria.admin` | Chat |
| falar | `/historiaadm falar <nick> <npc> [--acao=ver\|aceitar\|entregar\|concluir\|decidir\|escolher] [--arg=<valor>]` | Simula a conversa de um jogador com um NPC | `imperiumhistoria.admin` | Chat |
| resetar | `/historiaadm resetar <historia\|guilda\|oficios\|tudo> <nick>` | Zera uma parte do progresso | `imperiumhistoria.admin` | Chat |
| reputacao | `/historiaadm reputacao <nick> <pontos>` | Ajusta a reputação na Guilda | `imperiumhistoria.admin` | Chat |
| simular | `/historiaadm simular <matar\|quebrar\|colher\|craftar\|chefe\|masmorra\|mundo\|distancia\|entregar> <nick> <valor> [--qtd=<n>]` | Simula um gatilho de objetivo | `imperiumhistoria.admin` | Chat |
| oficio | `/historiaadm oficio <nick> <HABILIDADE> <nivel>` | Simula um nível de ofício | `imperiumhistoria.admin` | Chat |
| quadro | `/historiaadm quadro <nick>` | Quadro de contratos do jogador | `imperiumhistoria.admin` | Chat |
| contrato | `/historiaadm contrato <nick> <id>` | Dá um contrato ao jogador | `imperiumhistoria.admin` | Chat |
| npc | `/historiaadm npc <id>` | Grava sua posição como a do NPC (marcador e distância da conversa) | `imperiumhistoria.admin` | Chat |
| testepremio | `/historiaadm testepremio <nick> <ref> <valor>` | Recompensa de teste (só com `permitirTestes`) | `imperiumhistoria.admin` | Chat |

O console pode usar todos os comandos de administração.

## Permissões
| Nó | Quem deve ter | O que libera |
|---|---|---|
| `imperiumhistoria.admin` | Administração | `/historiaadm` e todos os subcomandos; entrada no Menu do Reino |

Os comandos de jogador são livres. Títulos são grupos de permissão `titulo_*` dados pelo comando em `titulos.comandoPor` — crie esses
grupos no seu sistema de permissões.

## Configuração
Arquivo: `mods/ImperiumHub_ImperiumHistoria/config.json`. Recarregar: `/historiaadm recarregar`.

| Chave | Padrão | O que faz |
|---|---|---|
| `idioma` / `prefixo` / `fusoHorario` | `pt-BR` / `&8[&6Crônica&8] &r` / `America/Sao_Paulo` | Idioma, prefixo e fuso |
| `banco.*` | vazio | Ver "Banco de dados (opcional)" |
| `spawn.mundo` / `x` / `y` / `z` | `default` / `757.5` / `108` / `478.5` | Centro de referência (posição relativa dos NPCs e distância dos objetivos `DISTANCIA`) — ajuste para o seu mapa |
| `posicoesNpc` | vazio | Posições exatas dos NPCs, gravadas por `/historiaadm npc` |
| `distanciaFalar` | `8` | Distância máxima (blocos) para conversar |
| `exigirNivelRpg` | `true` | Cada capítulo pede um nível mínimo do RPGLeveling |
| `guilda.ofertas` / `horasQuadro` / `horasPrazo` | `4` / `6` / `24` | Contratos no quadro, renovação e prazo |
| `guilda.chancesChave` / `caixaPorTier` | tabelas padrão | Chance de chave e caixa por tier do contrato (1–4) |
| `guilda.tetoDinheiroDia` / `tetoChavesDia` / `tetoContratosDia` | `60000` / `4` / `12` | Tetos diários (o que passar é cortado e avisado) |
| `oficios.ativo` / `minutosReler` / `anunciar` | `true` / `10` / `true` | Ofícios |
| `avisos.tituloNaTela` / `lembreteLogin` / `segundosAposEntrar` | `true` / `true` / `10` | Avisos |
| `avisos.marcadorNoMapa` / `iconeMapa` / `anunciarCapitulo` | `true` / `Temple_GatewayCTA.png` / `true` | Marcador e anúncios |
| `titulos.ativo` / `comandoPor` / `comandoTirar` | `true` / `lp user {nick} parent add {grupo}` / `lp user {nick} parent remove {grupo}` | Títulos |
| `espelho.segundos` / `eventos` | `60` / `true` | Espelho no banco |
| `nomesChaves` | raridade → nome da caixa | Nomes das caixas |
| `comandoDinheiro` / `comandoChave` | `money add {nick} {valor}` / `lootbox givekey {nick} {caixa} {qtd}` | Comandos dos prêmios |
| `permitirJogadorTeste` / `permitirTestes` | `false` / `false` | Só para testes de desenvolvimento. Deixe `false` num servidor real |
| `segundosSalvar` / `segundosPorComando` / `segundosPosicao` | `30` / `10` / `5` | Gravação, intervalo entre comandos de prêmio e checagem de posição |

Os intervalos (`segundosPosicao`, `segundosSalvar`, `oficios.minutosReler`, `espelho.segundos`) só valem depois de reiniciar.
Conteúdo: `historia.json` (nasce do padrão dentro do jar: NPCs, capítulos, etapas, falas, escolhas, contratos e ofícios; edite e use
`/historiaadm recarregar`). Dados (fonte da verdade): `dados/jogadores/<uuid>.json` (com `.bak`) e `dados/nicks.json`. Textos:
`idiomas/<idioma>.lang`.

## Painel de configurações (ImperiumCore 1.4+)
Com o **ImperiumCore 1.4+**, todas as opções do `config.json` acima são editáveis dentro do jogo pela tela **Menu do Reino › Equipe ›
Configurações** (`/imperiumconfig`, permissão `imperiumcore.config.editar`): valor atual, padrão, faixa e descrição; o valor é conferido
pela própria classe de config, o arquivo anterior vira `.bak`, o plugin recarrega na hora e cada mudança vai para a auditoria.

Por segurança, os comandos de prêmio (`comandoDinheiro`, `titulos.comandoPor` e `titulos.comandoTirar`) só mudam com a permissão
`imperiumcore.config.comandos` (Core 1.4.1+). A tela avisa quando uma opção só vale depois de reiniciar.

As permissões deste plugin aparecem no catálogo `/permissoes` (Menu do Reino › Equipe › Permissões) e no **LuckPerms** (`/lp tree
imperiumhistoria`, editor web), com autocompletar via `/permissoes dar <grupo|jogador> <nome> <Tab>`.

Sem o Core 1.4, edite o `config.json` e use `/historiaadm recarregar` — tudo funciona igual.

## Banco de dados (opcional)
O plugin funciona em dois modos:
- **Sem banco (padrão de fábrica — `banco` vazio):** tudo fica em arquivos (`dados/`). História, Guilda, Ofícios, títulos, recompensas,
  telas e auditoria funcionam normalmente. Só não há cópia para fora.
- **Com banco MariaDB/MySQL:** os arquivos **continuam sendo a fonte da verdade**; o plugin **espelha** o progresso dos jogadores, os
  ofícios, o histórico e o catálogo para tabelas próprias (para uma página de crônica num site). Banco fora do ar não afeta o jogo.

Para ligar, preencha no `config.json` o bloco `banco` (`host`, `porta` 3306, `base`, `usuario`, `senha`, e se quiser `parametros`,
`tamanhoPool`, `segundosConectar`, `segundosConsulta`). Com o ImperiumCore 1.4.3+, `banco.ligado: false` desliga de vez, mesmo com os dados
preenchidos. As tabelas do espelho **não são criadas pelo plugin**: o esquema SQL vem no pacote de download — aplique-o no seu banco. Sem as
tabelas, o plugin avisa no log e só não espelha. A senha fica só no `config.json` do servidor.

## Compatibilidade e recomendações

**Exigências (obrigatório)**
- Hytale `>=0.8.0 <0.9.0` (testado no servidor 0.8.3) · Java 25.
- **ImperiumCore** `>=1.3.3` (1.4+ para o painel de configurações).

**Integra com (opcional — funciona sem)**
- **ImperiumEssentials** 1.4.2+ — entrada no **Menu do Reino** (Equipe), botão **Voltar ao menu**, e o `/money` com confirmação única
  (`op=`), necessário para pagar recompensas em dinheiro.
- **HyCitizens** — NPCs clicáveis que rodam `historia falar <id>`.
- **MMOSkillTree** — Ofícios.
- **RPGLeveling** — nível por capítulo e prêmio de XP.
- **Endgame&QoL** — chefes · **MajorDungeons** — masmorras.
- **Better LootBox** — chaves · **LuckPerms** — títulos · **VaultUnlocked** · **EssentialsPlus**.

**Recomendados**
- **ImperiumMissoes** · **ImperiumCompeticao**.

O conteúdo padrão cita itens, criaturas e mods específicos; em outro servidor, revise `historia.json` para os seus mods e o seu mapa.

## Não use junto com

| Mod | Tipo | O que acontece | O que fazer |
|---|---|---|---|
| MajorDungeons | Conflito | A etapa "chefe derrotado" conta os chefes do MajorDungeons em qualquer mundo, não só nas masmorras dele. Com a ImperiumAventura junto, o guardião do Culto morto na Masmorra do Reino conta duas vezes (como chefe do MajorDungeons e como guardião). | Não use chefes do Culto (`md_Cult_*`) como alvo de etapa de chefe se os mesmos guardiões aparecem em outro conteúdo do servidor. |
| EssentialsPlus (economia) ou outro mod dono do `/money` | Convive (automático) | O plugin confere quem é o dono do `/money`. Se não for o ImperiumEssentials 1.4.2+, ele não roda o `/money`: a parte em dinheiro fica adiada no arquivo do jogador (não se perde e não é repetida). Nada é pago em dobro. | Use o ImperiumEssentials 1.4.2+ como dono do `/money`, ou troque `comandoDinheiro` pelo comando da sua economia com outro nome (roda uma vez, sem repetição). |

## Instalação
1. Pare o servidor.
2. Coloque o ImperiumCore e `ImperiumHistoria-1.2.1.jar` em `mods/` (e os mods opcionais que quiser usar).
3. Suba o servidor: o `config.json` e o `historia.json` padrão são criados em `mods/ImperiumHub_ImperiumHistoria/`.
4. Ajuste `spawn` e, se precisar, edite `historia.json` para o seu mapa e seus mods.
5. Crie os NPCs no HyCitizens com a ação de clique `historia falar <id do npc>`; depois, parado no lugar de cada NPC, rode
   `/historiaadm npc <id>`.
6. Crie os grupos de título, dê `imperiumhistoria.admin` à administração e rode `/historiaadm recarregar`.

Desfazer: tirar o jar. O progresso fica em `dados/`.

## Como traduzir
Os textos da interface ficam em arquivos `.lang` (`chave = texto`, códigos de cor `&` e marcadores `{{nome}}` — mantenha os marcadores):
`pt-BR` é o padrão e `en-US` vem completo. Edite a cópia que o plugin cria em `mods/ImperiumHub_ImperiumHistoria/idiomas/` e use
`/historiaadm recarregar`. Telas, conversas, avisos e respostas seguem o idioma do jogo de quem vê (pt → pt-BR, en → en-US; outro → o padrão
do servidor); anúncios e console no idioma padrão. As falas dos NPCs (`historia.json`) são um texto só. Outros idiomas sem recompilar
(ImperiumCore 1.3.1+): `/imperiumcore idioma exportar ImperiumHistoria` → copie `idiomas/_modelo.lang` para `idiomas/<codigo>.lang` →
traduza depois do `=` → `/imperiumcore idioma conferir ImperiumHistoria <codigo>` → reinicie.

## Auditoria e logs
Tudo vai para a **auditoria central do ImperiumCore** (diário só de acréscimo com corrente de hashes; consulta em `/auditoria`, Menu do
Reino › Equipe):
- História: `historia.etapa.aceitar`, `historia.etapa.concluir` (etapa, capítulo, escolha), `historia.capitulo.concluir`, `historia.fim`.
- Itens entregues aos NPCs: `item.historia.entregar` e `item.contrato.entregar` (item, quantidade, progresso antes/depois).
- Guilda: `contrato.aceitar` (e recusas), `contrato.abandonar`, `contrato.vencer`, `contrato.concluir`, `contrato.quadro.renovar`;
  `reputacao.ganhar` e `reputacao.nivel`.
- Ofícios: `oficio.grau`, `oficio.marco`. Títulos: `titulo.historia.ganhar`, `titulo.historia.alternar`.
- Recompensas: `premio.historia.criar` e um evento por parte — `premio.historia.dinheiro`, `premio.historia.chave`, `premio.historia.xp`,
  `premio.historia.titulo` — com a situação (entregue, já entregue, adiada, recusada, incerta) e `premio.historia.parcial`.
- ADM: `admin.painel`, `admin.recarregar`, `admin.etapa`, `admin.objetivos`, `admin.resetar`, `admin.reputacao`, `admin.simular`,
  `admin.oficio`, `admin.quadro`, `admin.contrato`, `admin.falar`, `admin.npc`, `admin.teste-premio`.

**Nada entregue em dobro.** Cada conclusão (etapa, contrato, grau, marco, título) ganha o próximo número de um contador do jogador, gravado
no arquivo dele na mesma mudança; cada parte da recompensa (dinheiro, chave, XP, título) é uma **operação única** do Core. O arquivo do
jogador é gravado antes de reservar. Clique duplo não conclui duas vezes; reinício no meio nunca roda de novo a mesma operação. Dinheiro
pelo UUID do jogador, com `op=` (o mesmo id nunca credita duas vezes). Depois de uma queda, o arquivo do jogador decide: entregue →
concluída; reservada sem confirmação → **pendente para a equipe** em `/auditoria` › Operações. Entrega parcial nunca conta como inteira.

**Modo seguro.** Se o diário da auditoria parar de gravar, as recompensas ficam guardadas no arquivo do jogador e saem quando o registro
voltar; `/historiaadm` recusa dar reputação, etapa, objetivos, simular e ofício. Progresso, conversas, contratos e consultas continuam.

**Log técnico.** Avisos e erros em `mods/ImperiumHub_ImperiumCore/logs/ImperiumHistoria/AAAA-MM-DD.jsonl`, com o id da operação.

**Limites honestos:** o saldo antes/depois do crédito em dinheiro é registrado pelo ImperiumEssentials. Se o servidor cair antes de o jogo
salvar o inventário e o arquivo do jogador, a entrega de itens e o progresso voltam juntos.

## Perguntas frequentes
- **Posso refazer a história?** A história paga uma vez na vida. Só a administração pode zerar com `/historiaadm resetar`.
- **Por que o bloco que coloquei e quebrei não contou?** Bloco colocado por jogador não conta para coleta, para evitar abuso.
- **Os Ofícios dão XP de habilidade?** Não. Eles só leem o nível do MMOSkillTree e premiam os graus de prestígio.
- **Fiz muitos contratos e o pagamento parou.** A Guilda tem tetos diários (dinheiro, chaves e contratos). O excesso é cortado e você é
  avisado.
- **A recompensa em dinheiro não chegou.** É preciso o ImperiumEssentials 1.4.2+; sem ele, o pagamento fica adiado (nunca em dobro). Veja
  com `/historiaadm premios <nick>`.
- **Como mudo as falas dos NPCs?** Edite `historia.json` e rode `/historiaadm recarregar`.

## Histórico de versões
- **1.2.1** (23/12/2026) — opções editáveis no painel de configurações do ImperiumCore 1.4+ (comandos de prêmio protegidos por
  `imperiumcore.config.comandos`).
- **1.2.0** — auditoria central de tudo, recompensas como operação única por parte com prova no arquivo do jogador, retomada depois de queda,
  modo seguro, dinheiro só pelo ImperiumEssentials 1.4.2+ com `op=` (pelo UUID), idioma por jogador, en-US completo, `/historiaadm premios`.
- **1.1.0** — telas no molde Imperium, painel de ADM em tela, entrada no Menu do Reino, pt-BR e en-US.
- **1.0.0** — primeira versão: A Sombra sobre o Reino, Guilda dos Aventureiros e Ofícios do Reino.

## Licença
Copyright © 2026 ImperiumHub. Todos os direitos reservados. Uso grátis em qualquer servidor de Hytale, pessoal ou comercial. Pode configurar e traduzir à vontade. Proibido revender ou redistribuir o plugin, original ou modificado, fora do CurseForge e do repositório oficial (github.com/ImperiumHubMods/hytale-plugins).

## Combina com

| | Plugin | |
|---|---|---|
| <img src="../ImperiumAventura/icone.png" alt="" width="32"> | [ImperiumAventura](../ImperiumAventura/README.md) | Masmorra sem fim e caçada às criaturas de elite. |
| <img src="../ImperiumMissoes/icone.png" alt="" width="32"> | [ImperiumMissoes](../ImperiumMissoes/README.md) | Recompensa diária, missões e passe de temporada. |
| <img src="../ImperiumTesouros/icone.png" alt="" width="32"> | [ImperiumTesouros](../ImperiumTesouros/README.md) | Tesouros extras nos baús do mundo. |
