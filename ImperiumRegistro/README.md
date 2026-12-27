![](banner.png)

**[⬇️ Baixar (GitHub)](https://github.com/ImperiumHubMods/hytale-plugins/releases/tag/ImperiumRegistro-1.2.3)** · **[⬇️ Baixar no CurseForge](https://www.curseforge.com/hytale/mods/imperiumregistro)** · [💬 Ajuda no Discord](https://discord.gg/h6AZN8qkQm) · [🐞 Relatar problema](https://github.com/ImperiumHubMods/hytale-plugins/issues/new/choose)

**Português** · [English](README.en.md) · [Todos os plugins](../README.md)

# ImperiumRegistro — registro de blocos, baús e itens com inspetor, pesquisa, desfazer com prévia e backup de inventário

> Versão 1.2.3 · Hytale >=0.8.0 <0.9.0 (testado na 0.8.3) · Java 25 · Autor: ImperiumHub

## O que faz
Saiba quem quebrou, colocou, tirou do baú ou matou — e desfaça com prévia. O Registro anota o que acontece no servidor num **diário
local só de acréscimo** (com corrente de hashes) e, se você quiser, também num banco MariaDB/MySQL. A equipe consulta tudo por telas
ou pelo chat: inspetor (bater num bloco e ver o histórico dele), pesquisa com filtros e desfazer/refazer com prévia e confirmação.

Ele também guarda **cópias do inventário** (os dados dos itens, com durabilidade e metadados — não uma imagem) na morte, ao sair, no
teleporte, na troca de mundo e a cada N minutos, e devolve sem duplicar. Funciona sozinho: nenhum outro plugin é obrigatório.

**Desfazer e devolução nascem desligados** (`rollbackAtivo` e `devolucaoAtiva` = `false`). Registro, inspetor, pesquisa e backups
funcionam desde a instalação; o dono do servidor liga o resto de propósito, no `config.json` ou na tela de Configuração.

## Recursos
- Registra: colocar/quebrar blocos (jogador, criatura, explosão), fogo e líquidos que destroem, itens que entram e saem de baús e
  bancadas (com jogador olhando), itens jogados e pegos com a tecla, portas/alavancas/botões/bancadas, mortes (causa e matador),
  criaturas mortas por jogador, entrada/saída/troca de mundo, chat e comandos (argumentos de comandos sensíveis nunca gravados).
- **Nenhum rastro perdido:** diário gravado em disco a cada 250 ms, com número sequencial e corrente de hashes; qualquer linha
  alterada, apagada ou inserida aparece no `/registroadm conferir`. Fila cheia grava direto (nunca descarta).
- **Desfazer/refazer com prévia:** o plano é mostrado antes (nada muda), vale `validadePrevia` minutos, é refeito e comparado na hora
  de executar (se o mundo mudou, é recusado) e roda só com `/registro confirmar <id>`. Bloco que alguém mexeu depois é pulado
  (conflito), nunca apaga construção de outro jogador.
- **Rollback seguro por padrão:** só faz mudanças de bloco que não criam item. Bloco quebrado por jogador, por fogo/criatura/explosão
  e roubo de baú vão para a **equipe**, com tudo listado (o jogo salva jogador e mundo em momentos diferentes, então mover item entre os
  dois pode duplicar numa queda). Opções para quem aceita o risco: `rollback.moverItens`, `rollback.quebraDeJogador` e
  `rollback.quebraSemDono`.
- **Backup de inventário** por jogador e motivo, item a item: devolver tudo, devolver só alguns slots ou entregar num baú.
- **Sem duplicação:** cada devolução/rollback é uma operação única gravada antes de entregar; repetir, clicar duas vezes, dois admins
  ou reiniciar no meio nunca entregam duas vezes. Backup consumido por slot; depois de devolver um backup, os anteriores do mesmo
  jogador ficam bloqueados (linhagem). Slot devolvido nunca volta a ficar livre. A origem de cada item entregue fica registrada.
- **Modo seguro:** se o disco falhar ou um arquivo de estado estiver danificado, desfazer e devolver ficam bloqueados (o registro
  continua) e a equipe online é avisada.
- **Vigia embutido (desde a 1.2.0):** o ImperiumVigia agora vem dentro deste jar como módulo (`/vigia`, mesma pasta e mesmas chaves). Tire o `ImperiumVigia-*.jar` antigo; se ele ficar, o módulo não sobe, para nunca haver duas portas abertas.
- **Lixeira:** o que um plugin de lixeira apaga fica guardado. O jogador desfaz os últimos 10 itens por 10 minutos; a equipe recupera por 30 dias. Cada item sai uma vez só.
- **Sentinela de permissões:** registra quem ganhou ou perdeu permissão e de onde veio (plugin, comando ou mudança feita por fora do jogo) e avisa a equipe quando é permissão crítica (`*`, grupos de equipe, `.admin`). Só observa: nunca dá nem tira permissão.
- **Funções que faltavam do CoreProtect**, cada uma com seu interruptor: fluidos em seções marcadas, vida de criaturas, item que sumiu do chão (o que expirou vai para a Lixeira de quem jogou), movimento, texto de placa, `#contar`, `#somar`, `#silencioso`, `#detalhado`, seleção por área e expurgo manual com confirmação dupla.
- **Desfazer grande sem travar o mundo:** anda em lotes; 10.000 blocos foram desfeitos em 53 s com o mundo rodando normal.
- Convive com o CoreProtect (usa `/registro`, não `/co`).
- Telas no molde Imperium, em pt-BR e en-US, e todas as opções do `config.json` editáveis dentro do jogo com o ImperiumCore 1.4+.

## Telas
- `/registro` (apelido `/reg`) — abas **Inspetor** · **Pesquisar** (filtros por botões, resultados em páginas, detalhe e "ir até lá") ·
  **Desfazer/Refazer** (assistente: o quê → onde → quando → quem → prévia → confirmar) · **Inventários** (backups por jogador e motivo,
  item a item, devolver tudo, devolver marcados, entregar no baú mais perto) · **Estatísticas** (saúde, volume por dia, maiores autores,
  operações pendentes, últimos avisos) · **Configuração** (o que registrar, cópia periódica, desfazer/devolução ligados).
- `/registroadm` — abre direto em **Estatísticas**.

Caminho no **Menu do Reino** (com o ImperiumEssentials): **Equipe › Registro**.

As telas seguem o molde padrão das telas Imperium (caminho no topo, abas, Voltar, Início, Voltar ao menu com o ImperiumEssentials,
Fechar; ação perigosa pede Confirmar/Cancelar). Cada aba e cada clique conferem a permissão e chamam o mesmo serviço do comando.
Ficam fora da tela só o toque do inspetor no bloco e a entrega num baú escolhido por coordenada.

## Comandos
### Equipe
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| /registro (apelido `/reg`) | `/registro` | Abre a tela | `imperiumregistro.usar` | Tela |
| ajuda | `/registro ajuda` | Lista os comandos e o formato do filtro | livre | Chat |
| inspetor (`i`) | `/registro inspetor` | Liga/desliga o inspetor: bater/usar num bloco não mexe nele e mostra o histórico | `imperiumregistro.inspetor` | Chat |
| pesquisar (`p`, `lookup`) | `/registro pesquisar <filtro>` | Pesquisa no histórico | `imperiumregistro.pesquisar` | Chat |
| pagina | `/registro pagina [n]` | Próxima página (ou a página n) da última pesquisa | `imperiumregistro.pesquisar` | Chat |
| perto | `/registro perto [raio]` | O que aconteceu perto de você (padrão: raio 5, 3 dias) | `imperiumregistro.pesquisar` | Chat |
| desfazer (`rollback`, `rb`) | `/registro desfazer <filtro>` | Prévia de desfazer (nada muda) | `imperiumregistro.desfazer` | Chat |
| refazer (`restore`, `rs`) | `/registro refazer <filtro>` | Prévia de refazer (nada muda) | `imperiumregistro.desfazer` | Chat |
| confirmar | `/registro confirmar <id>` | Executa exatamente o plano da prévia | `imperiumregistro.desfazer` (+ `.global` com `r:#global`) | Chat |
| inventario (`inv`) | `/registro inventario <nick>` · `ver <id>` | Backups de um jogador · itens de um backup | `imperiumregistro.inventario` | Chat |
| inventario backup | `/registro inventario backup <nick>` | Faz um backup agora | `imperiumregistro.inventario.devolver` | Chat |
| inventario devolver | `/registro inventario devolver <id> [slots]` | Devolve o backup (tudo ou só os slots) | `imperiumregistro.inventario.devolver` | Chat |
| inventario bau | `/registro inventario bau <id> <mundo x y z> [slots]` | Entrega o backup num baú para conferir | `imperiumregistro.inventario.devolver` | Chat |
| … forcar | `… devolver/bau <id> [slots] forcar <motivo>` | Devolve um backup que a regra não deixa (jogador vivo, morte, túmulo), uma vez por slot; fica registrada como possível duplicação | `imperiumregistro.inventario.redevolver` | Chat |
| lixeira | `/registro lixeira <nick>` · `ver <id>` · `recuperar <id> [slots]` · `bau <id> <mundo x y z> [slots]` | O que a lixeira apagou · recuperar (cada item uma vez só) | `imperiumregistro.lixeira.ver` (recuperar: `.lixeira.recuperar`) | Chat e aba Lixeira |
| area | `/registro area 1\|2\|ver\|limpar` | Marca os cantos de uma área (use `#area` no filtro) | `imperiumregistro.pesquisar` | Chat |

**Filtro:** `u:jogador t:10m|2h|3d r:raio|#global a:colocar,quebrar,ambiente,bau,tirar,por,item,usar,morte,sessao,chat,comando
b:bloco/item m:mundo x: y: z:`. No jogo, o centro do raio é a sua posição. Raio sem centro ou acima de `rollback.raioMaximo` é
recusado (nunca vira "servidor inteiro"); desfazer sem área só com `r:#global` e a permissão `imperiumregistro.desfazer.global`.

### Administração
| Comando | Sintaxe | O que faz | Permissão | Tela ou chat |
|---|---|---|---|---|
| /registroadm | `/registroadm` | Abre a aba Estatísticas | `imperiumregistro.admin` | Tela |
| estado (`status`) | `/registroadm estado` | Diário, banco, fila, pendências, últimos avisos, desfazer/devolução ligados | `imperiumregistro.admin` | Chat |
| conferir (`verify`) | `/registroadm conferir` | Confere a corrente de hashes do diário e buracos no banco | `imperiumregistro.admin` | Chat |
| operacoes | `/registroadm operacoes` | Operações pendentes e recentes | `imperiumregistro.admin` | Chat |
| operacao | `/registroadm operacao <id> concluida\|desfeita <motivo>` | Decide uma operação inconclusiva | `imperiumregistro.admin.decidir` | Chat |
| idioma | `/registroadm idioma exportar\|conferir <codigo>` | Traduções | `imperiumregistro.admin` | Chat |
| recarregar | `/registroadm recarregar` | Relê `config.json` e idiomas | `imperiumregistro.admin` | Chat |
| sentinela | `/registroadm sentinela` · `sentinela conferir` | Estado da sentinela de permissões · conferir agora | `imperiumregistro.admin` | Chat |
| fluidos | `/registroadm fluidos marcar\|desmarcar [raio]\|limpar\|lista\|estado` | Seções onde os fluidos são registrados | `imperiumregistro.admin` | Chat |
| expurgar | `/registroadm expurgar <AAAA-MM-DD\|90d> [#otimizar]` → `expurgar confirmar <código>` (duas vezes) | Apaga o diário antigo antes da data, com prévia e dois códigos | `imperiumregistro.admin.decidir` | Chat |
| /vigia | `/vigia status` · `/vigia conectar` | Módulo Vigia: estado e como conectar um programa externo | permissões do Vigia | Chat |

O console do servidor pode usar todos os comandos.

## Permissões
| Nó | Quem deve ter | O que libera |
|---|---|---|
| `imperiumregistro.usar` | Equipe | Abrir a tela `/registro` (Menu do Reino › Equipe) |
| `imperiumregistro.inspetor` | Equipe | Modo inspetor: clicar num bloco ou baú e ver quem mexeu |
| `imperiumregistro.pesquisar` | Equipe | Pesquisar o histórico (jogador, área, período, tipo de ação) |
| `imperiumregistro.desfazer` | Moderação | Desfazer (rollback) mudanças numa área limitada pelo raio máximo |
| `imperiumregistro.desfazer.global` | Administração | Desfazer no servidor inteiro (sem raio) |
| `imperiumregistro.inventario` | Moderação | Ver os backups de inventário dos jogadores |
| `imperiumregistro.inventario.devolver` | Moderação | Devolver um backup de inventário ao jogador |
| `imperiumregistro.inventario.redevolver` | Administração | Devolver "forçando" um backup que a regra bloqueia (uma vez por slot; slot usado nunca volta) |
| `imperiumregistro.admin` | Administração | Estado, conferência, recarregar e a tela de Configuração do plugin |
| `imperiumregistro.admin.decidir` | Administração | Decidir uma operação que ficou inconclusiva (concluir ou desfazer) |
| `imperiumregistro.lixeira.ver` | Moderação | Ver o que a lixeira apagou (aba Lixeira e `/registro lixeira`) |
| `imperiumregistro.lixeira.recuperar` | Administração | Recuperar um item da lixeira (até 30 dias; cada item uma vez só) |

## Configuração
Arquivo: `mods/ImperiumHub_ImperiumRegistro/config.json`. Recarregar: `/registroadm recarregar`.

| Chave | Padrão | O que faz |
|---|---|---|
| `idioma` | `pt-BR` | Idioma padrão do servidor |
| `servidor` | `principal` | Nome deste servidor no registro e no banco — troque pelo nome do seu |
| `prefixo` | `&8[&6Registro&8] &r` | Prefixo das mensagens no chat |
| `rollbackAtivo` | `false` | Liga desfazer/refazer |
| `devolucaoAtiva` | `false` | Liga a devolução de backups (os backups são gravados de qualquer forma) |
| `porPagina` | `8` | Linhas por página nas pesquisas (3–20) |
| `retencaoDias` | `365` | Dias que os eventos ficam guardados no banco (0 = para sempre) |
| `retencaoLogDias` | `30` | Dias de log técnico |
| `registrar.blocos` / `ambiente` / `recipientes` / `itens` / `interacoes` / `mortes` / `sessao` / `chat` / `comandos` | `true` | Liga/desliga cada tipo de registro |
| `registrar.mundosIgnorados` | vazio | Mundos que não são registrados (ex.: arenas temporárias) |
| `registrar.blocosIgnorados` | vazio | Ids de blocos que nunca são registrados |
| `backup.ligado` | `true` | Liga os backups de inventário |
| `backup.minutos` | `10` | Cópia periódica a cada N minutos (0 = desliga) |
| `backup.morte` / `saida` / `teleporte` / `trocaMundo` | `true` | Momentos em que a cópia é feita |
| `backup.maximoPorJogador` | `60` | Cópias guardadas por jogador (mínimo 5; as mais antigas não usadas saem primeiro) |
| `backup.diasMorte` | `30` | Dias que as cópias de morte ficam guardadas |
| `backup.marcarItens` | `true` | Marca invisível de origem nos itens devolvidos |
| `rollback.maximoMudancas` | `20000` | Limite de mudanças num único desfazer |
| `rollback.raioMaximo` | `200` | Raio máximo aceito, em blocos |
| `rollback.validadePrevia` | `10` | Minutos que uma prévia vale (1–60) |
| `rollback.moverItens` | `false` | `true` = passos de baú e "recuperar do autor" automáticos (risco de duplicar numa queda, aceito pelo dono) |
| `rollback.quebraDeJogador` | `recuperar` | Bloco quebrado por jogador: `recuperar` (tira 1 item do inventário do autor online; sem item vai para a equipe) ou `restaurar` (recria o bloco, marcado na auditoria) |
| `rollback.quebraSemDono` | `equipe` | Bloco quebrado por fogo/criatura/explosão: `equipe` (não recria) ou `restaurar` (recria e marca) |
| `devolucao.morteSemForcar` | `false` | Devolver backup de morte sem "forçar" (só vale sem o ImperiumTumulo instalado) |
| `diario.loteMs` | `250` | Intervalo de gravação em disco, em ms (50–1000) |
| `diario.fila` | `50000` | Tamanho da fila em memória (cheia = grava direto) |
| `diario.conferirMinutos` | `30` | Conferência periódica diário × banco, em minutos |
| `banco.*` | desligado | Ver "Banco de dados (opcional)" |
| `laboratorio` | `false` | Comandos de teste de desenvolvimento (`/registroadm teste`, só console). Deixe `false` |

**Qual backup pode ser devolvido sem forçar:** só o backup "antes de devolver" de uma devolução com entrega provada, com "devolver
tudo". Backup de morte (com o ImperiumTumulo os itens estão no túmulo; sem ele, caíram no chão) e de jogador vivo (periódico, saída,
teleporte, manual) só **forçando**, com a permissão `imperiumregistro.inventario.redevolver` e um motivo.

Arquivos em `mods/ImperiumHub_ImperiumRegistro/`: `diario/` (a fonte da verdade; não é apagado automaticamente), `operacoes.jsonl`,
`desfeitos.jsonl`, `rollback-estados.jsonl`, `backups/<uuid>/<id>.json`, `logs/` e `idiomas/`.

## Painel de configurações (ImperiumCore 1.4+)
Com o **ImperiumCore 1.4+**, todas as opções do `config.json` acima são editáveis dentro do jogo pela tela **Menu do Reino › Equipe ›
Configurações** (`/imperiumconfig`, permissão `imperiumcore.config.editar`): valor atual, padrão, faixa e descrição; o valor é conferido
pela própria classe de config, o arquivo anterior vira `.bak`, o plugin recarrega na hora e cada mudança vai para a auditoria.

As permissões deste plugin aparecem no catálogo `/permissoes` (Menu do Reino › Equipe › Permissões) e no **LuckPerms** (`/lp tree
imperiumregistro`, editor web), com autocompletar via `/permissoes dar <grupo|jogador> <nome> <Tab>`.

Sem o Core 1.4, edite o `config.json` (ou use a aba Configuração do próprio Registro) e `/registroadm recarregar` — tudo funciona igual.

## Banco de dados (opcional)
O plugin funciona em dois modos, escolhidos por `banco.ligado`:
- **Sem banco (`false`, padrão de fábrica):** tudo fica no diário local. Registro, inspetor, pesquisa, desfazer, backups, devolução,
  operação única e telas funcionam normalmente. A pesquisa varre o diário (mais lenta em servidores grandes) e a aba Estatísticas não
  mostra volume por dia nem maiores autores.
- **Com banco MariaDB/MySQL (`true`):** cada evento vai **primeiro para o diário** e depois para o banco (o banco nunca é o único
  lugar). A pesquisa fica rápida, as estatísticas completas aparecem e a operação única ganha uma segunda trava no banco. Se o banco
  cair, os eventos ficam pendentes no diário e são reenviados sozinhos quando ele volta; uma conferência periódica procura buracos.

Para ligar, preencha no `config.json`: `banco.ligado: true`, `host`, `porta` (3306), `base`, `usuario`, `senha` e, se quiser,
`parametros` (extras da URL JDBC), `lote` (500 eventos por envio) e `prefixoTabelas` (`registro_`; só a-z, 0-9 e `_`, troque se dois
servidores usarem a mesma base com dados separados). O plugin **cria as tabelas sozinho** na primeira conexão. O driver vem no
ImperiumCore: sem o Core, o Registro fica no modo sem banco e avisa no log. A senha fica só no `config.json` do servidor — nunca no
log nem na tela.

## Compatibilidade e recomendações

**Exigências (obrigatório)**
- Hytale `>=0.8.0 <0.9.0` (testado no servidor 0.8.3) · Java 25. Nenhum outro plugin.

**Integra com (opcional — funciona sem)**
- **ImperiumCore** 1.3+ — driver do banco e auditoria central: cada operação também é reservada e auditada no Core (aparece em
  `/auditoria` › Operações), e sessão e comandos ficam com a auditoria do Core (sem duplicar). 1.4+ para o painel de configurações.
- **ImperiumEssentials** 1.3+ — entrada no **Menu do Reino** (Equipe) e botão **Voltar ao menu** nas telas.
- **ImperiumTumulo** — o backup de morte é feito antes de o túmulo guardar os itens, e devolver esse backup exige "forçar" (os itens
  já estão no túmulo).
- **LuckPerms** — dar as permissões por grupo e autocompletar dos nós.

**Recomendados**
- MariaDB/MySQL em servidores grandes (pesquisa rápida e estatísticas).
- Pode rodar ao lado do **CoreProtect** durante uma troca (comandos diferentes).

## Não use junto com

| Mod | Tipo | O que acontece | O que fazer |
|---|---|---|---|
| CoreProtect | Substitui | O Registro faz o registro de blocos, a pesquisa, o desfazer e as funções do CoreProtect que faltavam. Os dois podem rodar juntos durante uma troca (o Registro usa `/registro`, não `/co`), e cada um guarda o próprio histórico. | Use os dois só durante a troca e depois remova o CoreProtect. Não há migrador do histórico dele. |
| ImperiumVigia (antigo) | Substitui | Vem dentro do Registro desde a 1.2.0. Se o jar antigo ficar, o módulo não sobe (nunca duas portas abertas). | Substitui — remova o jar antigo (mesma pasta e mesmas chaves). |

## Instalação
1. Pare o servidor.
2. Coloque `ImperiumRegistro-1.2.3.jar` em `mods/` (e, se quiser, o ImperiumCore e o ImperiumEssentials). Se você tinha o `ImperiumVigia-*.jar`, tire-o: o Vigia já vem dentro deste jar.
3. Suba o servidor; o `config.json` é criado em `mods/ImperiumHub_ImperiumRegistro/` e o registro começa na hora.
4. Troque `servidor` pelo nome do seu servidor.
5. Dê as permissões à equipe (veja a tabela).
6. Quando quiser, ligue `rollbackAtivo` e `devolucaoAtiva` (aba Configuração, painel do Core 1.4+ ou `config.json` +
   `/registroadm recarregar`).

Desfazer: tirar o jar. O diário, os backups e as operações ficam na pasta do plugin.

## Como traduzir
Os textos ficam em arquivos `.lang` (`chave = texto`, códigos de cor `&` e marcadores `{{nome}}` — mantenha os marcadores): `pt-BR` é o
padrão e `en-US` vem completo. Para outro idioma: `/registroadm idioma exportar es-ES` → traduza `idiomas/modelo-es-ES.lang` depois do
`=` → renomeie para `es-ES.lang` → `/registroadm recarregar` → `/registroadm idioma conferir es-ES`. Cada jogador vê no idioma do
cliente dele (pt → pt-BR, en → en-US, outro idioma carregado → ele, resto → o `idioma` do servidor).

## Auditoria e logs
- **Diário** (`diario/AAAA-MM-DD.jsonl`): só de acréscimo, com número sequencial e hash encadeado; `/registroadm conferir` (e a
  conferência na partida) acusa buraco, linha alterada, apagada ou inserida. Linha cortada por queda vai para
  `diario/incompletas.txt` (nunca apagada) e a corrente continua.
- **Operações** (`operacoes.jsonl`, `rollback-estados.jsonl`): cada devolução e cada passo de rollback é gravado antes de mexer. Depois
  de uma queda, a partida reconcilia: sem prova de que começou → desfeita; entregue com a marca achada → concluída; dúvida →
  **inconclusiva**, reservada até a equipe decidir (`/registroadm operacao`). Nunca entrega de novo sozinho.
- Com o ImperiumCore 1.3+, as operações também vão para a **auditoria central** (`/auditoria`).
- **Log técnico** por dia em `logs/` (data/hora, nível, evento, id de correlação); últimos avisos na aba Estatísticas e no
  `/registroadm estado`.

**O que o Hytale 0.8.3 ainda não permite registrar:** líquido colocado com balde, crescimento de plantas, pistões, funis mexendo em
baús sem jogador olhando, recolhimento automático de itens do chão (só o "pegar" com a tecla) e texto de placas. Quem acendeu o fogo
ou atirou a bomba também não é informado pelo jogo.

## Perguntas frequentes
- **Desfazer pode apagar construção de outro jogador?** Não: cada bloco só volta se ainda estiver como o registro deixou; se alguém mexeu
  depois, é pulado e contado como conflito.
- **O desfazer não devolveu os itens do baú roubado.** Por padrão, roubo de baú e bloco quebrado vão para a equipe com a lista exata
  (evita duplicar numa queda). Para automático, ligue `rollback.moverItens` (risco aceito pelo dono).
- **Os comandos dizem "desligado na configuração".** Ligue `rollbackAtivo` / `devolucaoAtiva`.
- **E se o servidor cair no meio de uma devolução?** Na volta, o Registro confere a marca dos itens: entregue → concluída; não começou →
  desfeita; dúvida → fica reservada e a equipe decide. Nunca entrega de novo sozinho.
- **Por que não consigo devolver o backup de morte?** Com o ImperiumTumulo, os itens estão no túmulo; sem ele, caíram no chão. Devolver
  só forçando, com motivo.
- **Funciona sem banco?** Sim (modo arquivo). O banco deixa a pesquisa mais rápida e mostra as estatísticas completas.
- **Posso usar junto com o CoreProtect?** Sim: o Registro usa `/registro`, não `/co`.

## Histórico de versões
- **1.2.3** (26/12/2026) — se a ligação com o barramento do ImperiumCore falhar no meio, nada fica ligado pela metade (sem gravar em dobro depois de recarregar); textos que chegam pelo barramento entram cortados em 200 caracteres; o Vigia avisa no log quando o nó de alertas do config é inválido.
- **1.2.2** (26/12/2026) — com o ImperiumCore, eventos de chefe, masmorra, onda, missão, compra e alerta da equipe entram no diário (`tipo:core`); licença "só junto do mod".
- **1.2.1** (26/12/2026) — todas as permissões do Registro e do Vigia aparecem no autocompletar do LuckPerms desde o boot, com ou sem o ImperiumCore.
- **1.2.0** (26/12/2026) — Vigia embutido como módulo; Lixeira; sentinela de permissões; funções do CoreProtect que faltavam; desfazer em lotes; não existem mais `/registroadm reabrir` nem `forcar ignorar-linhagem` (cada slot sai uma vez só); `/vigia conectar` e porta do Vigia só na rede interna.
- **1.1.1** (23/12/2026) — recarregar e alertas do banco no `/registroadm estado` nos dois idiomas; `servidor` = `principal` de fábrica.
- **1.1.0** (23/12/2026) — desfazer/refazer e devolução de inventário com as garantias contra duplicação: prévia refeita e comparada
  antes de executar (`rollback.validadePrevia`), rollback que só mexe em bloco sem criar item (baú e bloco quebrado vão para a equipe;
  opções `moverItens`, `quebraDeJogador`, `quebraSemDono`), linhagem de backups, devolução de morte só forçando, decisão da equipe
  fora da execução. Continuam nascendo desligados. Opções editáveis no painel do ImperiumCore 1.4+.
- **1.0.1** — registro, inspetor, pesquisa e estatísticas; desfazer e devolução desligados; diário mais resistente (linha quebrada,
  UTF-8 inválido, escrita parcial) e pesquisa no banco igual à do diário.
- **1.0.0** — primeira versão: registro, inspetor, pesquisa, desfazer/refazer com prévia, backup de inventário, telas, pt-BR e en-US.

## Licença
Copyright © 2026 ImperiumHub. Todos os direitos reservados. Uso grátis em qualquer servidor de Hytale, pessoal ou comercial. Pode configurar e traduzir à vontade. Proibido revender ou redistribuir o plugin, original ou modificado, fora do CurseForge e do repositório oficial (github.com/ImperiumHubMods/hytale-plugins).

## Combina com

| | Plugin | |
|---|---|---|
| <img src="../ImperiumCompeticao/icone.png" alt="" width="32"> | [ImperiumCompeticao](../ImperiumCompeticao/README.md) | Coliseu PvP 1x1, temporadas e gincanas. |
| <img src="../ImperiumFiltro/icone.png" alt="" width="32"> | [ImperiumFiltro](../ImperiumFiltro/README.md) | Migrado: agora vem dentro do ImperiumCore. |
| <img src="../ImperiumGuarda/icone.png" alt="" width="32"> | [ImperiumGuarda](../ImperiumGuarda/README.md) | Punições em escada, áreas sem voo e marca de combate. |
| <img src="../ImperiumTumulo/icone.png" alt="" width="32"> | [ImperiumTumulo](../ImperiumTumulo/README.md) | Túmulo com os itens ao morrer. |
| <img src="../ImperiumVigia/icone.png" alt="" width="32"> | [ImperiumVigia](../ImperiumVigia/README.md) | Migrado: agora vem dentro do ImperiumRegistro. |
