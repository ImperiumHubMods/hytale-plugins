<img src="icone.png" alt="" width="96" align="right">

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumHistoria — história com NPCs, Guilda dos Aventureiros e Ofícios
> Versão 1.0.0 · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Autor: ImperiumHub

## O que faz
O ImperiumHistoria traz três sistemas de progressão contados por NPCs.

**A Sombra sobre o Reino:** uma história em 5 capítulos de 5 etapas cada, contada por NPCs num salão perto do spawn. Cada etapa tem falas próprias e objetivos — ir até um lugar, derrotar criaturas, coletar blocos ou colheita, fabricar, entregar itens ao NPC, entrar numa masmorra, vencer um chefe. O NPC da vez aparece **no mapa e na bússola**. Em três momentos o jogador faz **escolhas** que mudam falas futuras e o título final. Cada capítulo pede um nível mínimo de RPG.

**Guilda dos Aventureiros:** um quadro com contratos de caça, masmorra, coleta e entrega que se renova a cada 6 horas. Cumprir contratos dá dinheiro e **reputação** em 6 níveis, que libera mais contratos ao mesmo tempo, bônus no pagamento, contratos melhores e títulos.

**Ofícios do Reino:** uma camada de prestígio sobre as habilidades de ofício do MMOSkillTree. Ao chegar aos graus Aprendiz (10), Oficial (25), Mestre (50) e Grão-Mestre (100), o jogador ganha prêmio uma única vez (inclusive retroativo), anúncio e títulos.

Tudo aparece no **Livro do Aventureiro**, uma tela com abas História, Guilda, Ofícios e Títulos; as conversas com NPCs abrem numa tela de diálogo com botões.

## Recursos
- 5 capítulos × 5 etapas, com escolhas que mudam falas e o título final; conteúdo inteiro editável em `historia.json`.
- 9 tipos de objetivo: `MATAR`, `QUEBRAR`, `COLHER`, `CRAFTAR`, `CHEFE`, `MASMORRA`, `MUNDO`, `DISTANCIA`, `ENTREGAR`.
- Gatilhos a partir de eventos que o jogo e os mods já disparam (bloco colocado por jogador não conta como coleta).
- Marcador no mapa do NPC da vez, título na tela e lembrete ao entrar.
- Guilda com quadro por jogador, prazos, reputação, tetos diários de dinheiro, chaves e contratos.
- Ofícios com graus de prestígio sobre 13 habilidades do MMOSkillTree (só lê o nível; não dá XP).
- Títulos ganhos podem ser mostrados ou escondidos no chat pelo próprio jogador.
- Prêmios por comandos configuráveis (dinheiro, chaves), XP do RPGLeveling e títulos por grupo de permissão.
- Espelho opcional num banco MariaDB/MySQL para uma página de crônica no site.

## Telas (versão 1.1.0)

Painel de ADM em tela (`/historiaadm` sem subcomando): ver jogador, objetivos, quadro, etapa, reputação, ofício, contrato, falar com NPC, resetar (história, guilda, ofícios, tudo) e ver NPC — cada botão roda o comando com as permissões de quem clica; ação perigosa mostra a linha exata antes. `simular` segue no chat.

## Comandos
### Jogadores
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| `/historia` | `/historia` | Abre o Livro do Aventureiro na aba História | livre | Tela |
| `/historia falar` | `/historia falar <npc>` | Conversa com um NPC (precisa estar a até 8 blocos; é o que o clique no NPC executa) | livre | Tela |
| `/historia diario` | `/historia diario` | Etapa atual e objetivos | livre | Chat |
| `/historia titulo` | `/historia titulo <id>` | Mostra/esconde um título no chat | livre | Chat |
| `/guilda` | `/guilda` | Abre o Livro na aba Guilda | livre | Tela |
| `/guilda contratos` | `/guilda contratos` | Quadro de contratos | livre | Chat |
| `/guilda aceitar` | `/guilda aceitar <id>` | Aceita um contrato | livre | Chat |
| `/guilda desistir` | `/guilda desistir <id>` | Desiste de um contrato | livre | Chat |
| `/guilda renovar` | `/guilda renovar` | Renova o quadro na hora (reputação Prata ou mais) | livre | Chat |
| `/guilda entregar` | `/guilda entregar` | Entrega itens de contratos de entrega | livre | Chat |
| `/oficios` | `/oficios` | Abre o Livro na aba Ofícios | livre | Tela |
| `/oficios lista` | `/oficios lista` | Graus de cada ofício | livre | Chat |

### Administração
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| `/historiaadm status` | `/historiaadm status` | Resumo e integrações detectadas | `imperiumhistoria.admin` | Chat |
| `/historiaadm recarregar` | `/historiaadm recarregar` | Relê config, `historia.json` e idiomas | `imperiumhistoria.admin` | Chat |
| `/historiaadm ver` | `/historiaadm ver <nick>` | Progresso de um jogador | `imperiumhistoria.admin` | Chat |
| `/historiaadm etapa` | `/historiaadm etapa <nick> <etapa>` | Põe o jogador numa etapa (ex.: `c1e1`) | `imperiumhistoria.admin` | Chat |
| `/historiaadm objetivos` | `/historiaadm objetivos <nick>` | Objetivos atuais do jogador | `imperiumhistoria.admin` | Chat |
| `/historiaadm falar` | `/historiaadm falar <nick> <npc> [--acao=ver\|aceitar\|entregar\|concluir\|decidir\|escolher] [--arg=<valor>]` | Simula conversa de um jogador com um NPC | `imperiumhistoria.admin` | Chat |
| `/historiaadm resetar` | `/historiaadm resetar <historia\|guilda\|oficios\|tudo> <nick>` | Zera uma parte do progresso | `imperiumhistoria.admin` | Chat |
| `/historiaadm reputacao` | `/historiaadm reputacao <nick> <pontos>` | Ajusta a reputação na Guilda | `imperiumhistoria.admin` | Chat |
| `/historiaadm simular` | `/historiaadm simular <matar\|quebrar\|colher\|craftar\|chefe\|masmorra\|mundo\|distancia\|entregar> <nick> <valor> [--qtd=<n>]` | Simula um gatilho de objetivo | `imperiumhistoria.admin` | Chat |
| `/historiaadm oficio` | `/historiaadm oficio <nick> <HABILIDADE> <nivel>` | Simula nível de ofício | `imperiumhistoria.admin` | Chat |
| `/historiaadm quadro` | `/historiaadm quadro <nick>` | Quadro de contratos do jogador | `imperiumhistoria.admin` | Chat |
| `/historiaadm contrato` | `/historiaadm contrato <nick> <id>` | Dá um contrato ao jogador | `imperiumhistoria.admin` | Chat |
| `/historiaadm npc` | `/historiaadm npc <id>` | Grava sua posição como a do NPC (marcador e distância da conversa) | `imperiumhistoria.admin` | Chat |

O console pode usar todos os comandos de administração.

## Permissões
| Nó | Quem deve ter | O que libera |
|---|---|---|
| `imperiumhistoria.admin` | Administração | `/historiaadm` e todos os subcomandos |

Títulos são grupos de permissão `titulo_*` dados pelo comando em `titulos.comandoPor`.

## Configuração
Arquivo: `mods/ImperiumHub_ImperiumHistoria/config.json`

| Chave | Padrão | O que faz |
|---|---|---|
| `idioma` / `prefixo` / `fusoHorario` | `pt-BR` / `&8[&6Crônica&8] &r` / `America/Sao_Paulo` | Idioma, prefixo e fuso |
| `banco.*` | vazio | Conexão MariaDB/MySQL opcional do espelho |
| `usarBancoDaPonte` | `true` | Sem `banco`, usa a conexão do ImperiumPonte |
| `spawn.mundo` / `x` / `y` / `z` | `default` / `757.5` / `108` / `478.5` | Referência do spawn (distâncias e posição relativa dos NPCs) — ajuste para o seu mapa |
| `posicoesNpc` | `{}` | Posições gravadas por `/historiaadm npc` |
| `distanciaFalar` | `8` | Distância máxima para conversar |
| `exigirNivelRpg` | `true` | Exige nível RPG por capítulo |
| `guilda.ofertas` / `horasQuadro` / `horasPrazo` | `4` / `6` / `24` | Contratos no quadro, renovação e prazo |
| `guilda.chancesChave` / `caixaPorTier` | tabelas padrão | Chance de chave e caixa por tier |
| `guilda.tetoDinheiroDia` / `tetoChavesDia` / `tetoContratosDia` | `60000` / `4` / `12` | Tetos diários |
| `oficios.ativo` / `minutosReler` / `anunciar` | `true` / `10` / `true` | Ofícios |
| `avisos.tituloNaTela` / `lembreteLogin` / `segundosAposEntrar` | `true` / `true` / `10` | Avisos |
| `avisos.marcadorNoMapa` / `iconeMapa` / `anunciarCapitulo` | `true` / `Temple_GatewayCTA.png` / `true` | Marcador e anúncios |
| `titulos.ativo` / `comandoPor` / `comandoTirar` | `true` / `lp user {nick} parent add {grupo}` / `lp user {nick} parent remove {grupo}` | Títulos |
| `espelho.segundos` / `eventos` | `60` / `true` | Espelho no banco |
| `nomesChaves` | raridade → nome da caixa | Nomes das caixas |
| `comandoDinheiro` / `comandoChave` | `money add {nick} {valor}` / `lootbox givekey {nick} {caixa} {qtd}` | Comandos dos prêmios |
| `permitirJogadorTeste` | `false` | Só para testes |
| `segundosSalvar` / `segundosPorComando` / `segundosPosicao` | `30` / `10` / `5` | Gravação, intervalo entre comandos e checagem de posição |

Conteúdo: `mods/ImperiumHub_ImperiumHistoria/historia.json` (nasce do padrão dentro do jar: NPCs, capítulos, etapas, falas, escolhas, contratos e ofícios; edite e use `/historiaadm recarregar`).
Dados (fonte da verdade): `dados/jogadores/<uuid>.json` (com `.bak`) e `dados/nicks.json`.
Textos da interface: `mods/ImperiumHub_ImperiumHistoria/idiomas/<idioma>.lang`.

## Dependências
- **Obrigatórias:** ImperiumHub:ImperiumCore.
- **Opcionais:** com.electro:HyCitizens (NPCs clicáveis que rodam `historia falar <id>`) · Ziggfreed:MMOSkillTree (Ofícios) · Zuxaw:RPGLeveling (nível por capítulo e prêmio de XP) · Config:Endgame&QoL (chefes) · MAJOR76:MajorDungeons (masmorras) · fof1092:EssentialsPlus (dinheiro) · GilloDaby:Better LootBox (chaves) · LuckPerms:LuckPerms (títulos) · TheNewEconomy:VaultUnlocked · ImperiumHub:ImperiumPonte (conexão do banco).
- **Banco de dados:** JSON em arquivo para o jogo; MariaDB/MySQL **opcional** só para o espelho.
- **Outros plugins Imperium:** ImperiumPonte, opcional.

## Compatibilidade e recomendações

**Exigências (obrigatório)**
- Hytale `>=0.8.0 <0.9.0` (testado no servidor 0.8.3) · Java 25.
- ImperiumCore `*`.

**Integra com (opcional — funciona sem)**
- **ImperiumEssentials** — Com o **ImperiumEssentials** (1.3.0+), aparece no **Menu do Reino** (categoria Aventura) abrindo as telas e o painel de ADM. Sem ele, tudo funciona igual pelos comandos.
- **ImperiumMissoes** e **ImperiumTempo** — progresso que conversa com a história.

**Recomendados**
- **ImperiumMissoes** · **ImperiumCompeticao**.

## Instalação
1. Pare o servidor.
2. Coloque os jars da ImperiumCore e do ImperiumHistoria em `mods/` (e os mods opcionais que quiser usar).
3. Suba o servidor: o `historia.json` padrão é criado.
4. Ajuste `spawn` e, se precisar, edite `historia.json` para o seu mapa e seus mods.
5. Crie os NPCs no HyCitizens com a ação de clique `historia falar <id do npc>`; depois, parado no lugar de cada NPC, rode `/historiaadm npc <id>`.
6. Crie os grupos de título, dê `imperiumhistoria.admin` à administração e rode `/historiaadm recarregar`.

## Perguntas frequentes
**Posso refazer a história?** A história paga uma vez na vida. Só a administração pode zerar com `/historiaadm resetar`.

**Por que o bloco que coloquei e quebrei não contou?** Bloco colocado por jogador não conta para coleta, para evitar abuso.

**Os Ofícios dão XP de habilidade?** Não. Eles só leem o nível do MMOSkillTree e premiam os graus de prestígio.

**Fiz muitos contratos e o pagamento parou.** A Guilda tem tetos diários (dinheiro, chaves e contratos). O excesso é cortado e você é avisado.

**Como mudo as falas dos NPCs?** Edite `historia.json` e rode `/historiaadm recarregar`.

## Como traduzir
Os textos ficam em arquivos `.lang` (chave = texto): `pt-BR` é o padrão e `en-US` vem completo. Para mudar um texto, edite a cópia que o plugin cria em `mods/ImperiumHub_Historia/idiomas/` e recarregue com o comando de admin. Cada jogador vê as telas no idioma do próprio jogo (pt → pt-BR, en → en-US; outro → o padrão do servidor). Chave que faltar cai no padrão. Novos idiomas para a comunidade (ex.: `es-ES.lang`) entram pelo esquema central de idiomas do ImperiumCore.

## Auditoria e logs
Desde a 1.2.0 a Crônica grava na **auditoria central do ImperiumCore** (diário só de acréscimo com corrente de hashes + cópia no
banco; consulta em `/auditoria`, Menu do Reino › Equipe):
- História: `historia.etapa.aceitar`, `historia.etapa.concluir` (etapa, capítulo, escolha), `historia.capitulo.concluir`, `historia.fim`.
- Itens entregues aos NPCs/Mestre (saem do inventário ANTES da recompensa existir): `item.historia.entregar` e `item.contrato.entregar`
  (filtro do item, quantidade consumida, progresso antes/depois).
- Guilda: `contrato.aceitar` (e recusas: não oferecido, limite, teto do dia), `contrato.abandonar`, `contrato.vencer`, `contrato.concluir`
  (nº da conclusão), `contrato.quadro.renovar`; reputação `reputacao.ganhar` (facção guilda, pontos e nível antes/depois) e `reputacao.nivel`.
- Ofícios: `oficio.grau`, `oficio.marco`. Títulos: `titulo.historia.ganhar`, `titulo.historia.alternar`.
- Recompensas: `premio.historia.criar` (o que vai ser entregue) e um evento por parte — `premio.historia.dinheiro` (valor),
  `premio.historia.chave` (caixa e quantidade), `premio.historia.xp`, `premio.historia.titulo` (grupo) — com a situação (entregue,
  repetida/já entregue, adiada, recusada, incerta) e `premio.historia.parcial` (o que saiu e o que ficou com a equipe).
- ADM: `admin.painel`, `admin.recarregar`, `admin.etapa`/`admin.objetivos`/`admin.resetar`/`admin.reputacao` (antes/depois),
  `admin.simular`, `admin.oficio`, `admin.quadro`, `admin.contrato`, `admin.falar`, `admin.npc`, `admin.teste-premio`.

**Nada entregue em dobro.** Cada conclusão (etapa, contrato, grau, marco, título) ganha o próximo número de um contador do jogador,
gravado no MESMO arquivo dele, na mesma mudança: o id da recompensa é `historia:<uuid>:<fonte>:<ref>:<nº>` e cada parte (dinheiro,
chave, XP, título) é uma **operação única** do Core. O arquivo do jogador é gravado (troca atômica, uma gravação por vez, foto velha
nunca por cima da nova) ANTES de reservar; o id entregue vai para o arquivo. Clique duplo não conclui duas vezes (a etapa já
avançou); reinício no meio → a mesma operação já reservada nunca roda de novo. Dinheiro só por `money add … op=<ref>` do
ImperiumEssentials 1.4.2+ (o mesmo ref nunca credita duas vezes). Na volta de uma queda, o arquivo do jogador decide: id entregue →
concluída; reservada sem confirmação → **pendente para a equipe** em `/auditoria` › Operações (nunca repetida nem desfeita sozinha).
Entrega parcial nunca conta como inteira: o que faltou fica com a equipe e o jogador é avisado.

**Modo seguro.** Se o diário da auditoria parar de gravar, as recompensas ficam **guardadas no arquivo do jogador** e saem quando o
registro voltar (nada se perde, nada sai duas vezes); `/historiaadm` recusa dar reputação, etapa, objetivos, simular e ofício.
Progresso, conversas, contratos, consultas e resets continuam.

**Economia:** exige ImperiumEssentials 1.4.2+ para pagar; sem ele (ou com o /money de outro plugin) os pagamentos em dinheiro ficam
adiados — nunca em dobro.

**Log técnico.** Avisos e erros vão para `mods/ImperiumHub_ImperiumCore/logs/ImperiumHistoria/AAAA-MM-DD.jsonl` com o id da operação
como correlação; falhas tratadas nunca são engolidas.

**Idioma.** Telas, conversas, avisos e respostas seguem o idioma do jogo de quem vê, pelo ImperiumCore; anúncios e console no idioma
padrão do servidor. As falas dos NPCs (historia.json) são um texto só.

**O que não é registrado aqui:** o saldo antes/depois do crédito em dinheiro é do ImperiumEssentials (o crédito é por console; ele
registra o saldo no evento dele). Os itens entregues saem do inventário na hora; se o servidor cair antes de o jogo salvar o
inventário e o arquivo do jogador, a entrega e o progresso voltam juntos (o Hytale não expõe um salvamento atômico dos dois).

## Histórico de versões
- **1.2.0** (23/12/2026) — ligado ao ImperiumCore 1.3.3+: eventos de auditoria de tudo (história, entregas de itens, contratos,
  reputação, ofícios, títulos, recompensas e ADM), recompensas como operação única por parte com id determinístico e prova no arquivo
  do jogador, retomada depois de queda, modo seguro (recompensas adiadas), dinheiro só pelo ImperiumEssentials 1.4.2+ com op=,
  idioma por jogador, en-US traduzido por inteiro, `/historiaadm premios` e `/historiaadm testepremio` (laboratório).
- **1.1.0** (23/12/2026) — telas no molde padrão do ImperiumTale (caminho, abas, Voltar, Início, Voltar ao menu com o ImperiumEssentials, confirmação que executa exatamente o que mostrou), painel de ADM em tela, opções no Menu do Reino, textos em pt-BR e en-US. Painéis de ADM com escolha do jogador numa lista dos que estão online (em vez de digitar o nick), sugestão de nicks ao digitar os comandos (Tab), e nenhuma falha engolida em silêncio.

## Licença
A definir (Todos os direitos reservados até a definição).
