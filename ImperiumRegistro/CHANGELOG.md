# Changelog — ImperiumRegistro

## 1.2.3 — Português
- Se a ligação com o barramento do ImperiumCore falhar no meio (ex.: Core mais antigo), as partes já ligadas saem na hora: nada fica
  ligado pela metade e nada é gravado em dobro depois de recarregar.
- Todo texto que chega pelo barramento (chefe, masmorra, invasão, missão, alerta) entra no diário cortado em 200 caracteres.
- Vigia: nó de alertas inválido no `config.json` agora gera um aviso no log (uma vez por valor), em vez de ser ignorado calado.

## 1.2.3 — English
- If hooking into the ImperiumCore event bus fails halfway (e.g. an older Core), the parts already hooked are removed at once:
  nothing stays half-hooked and nothing is logged twice after a reload.
- Every text arriving through the bus (boss, dungeon, invasion, quest, alert) goes into the log cut to 200 characters.
- Vigia: an invalid alerts node in `config.json` now logs a warning (once per value) instead of being silently ignored.

## 1.2.2 — Português
- Com o ImperiumCore, o Registro assina o barramento de eventos dele: chefe derrotado, masmorra concluída, onda vencida, missão concluída, compra feita e alerta da equipe ficam no diário (tipo `core.evento`; na pesquisa, `tipo:core`). Sem o Core nada muda.
- Licença: a arte e os arquivos do plugin são de uso só junto do mod; proibido extrair ou reaproveitar.

## 1.2.2 — English
- With ImperiumCore, the Registro subscribes to its event bus: boss defeated, dungeon cleared, wave won, quest completed, purchase made and staff alert are kept in the log (type `core.evento`; in searches, `tipo:core`). Without the Core nothing changes.
- License: the plugin's art and files are for use only together with the mod; extracting or reusing them is prohibited.

## 1.2.1 — Português
- Todas as permissões do Registro e do Vigia aparecem no autocompletar do LuckPerms (e no `/lp tree`) desde o boot, com ou sem
  o ImperiumCore: o plugin as registra sozinho no início, a partir da tabela de permissões desta página.
- Tabela de permissões completa: `imperiumregistro.lixeira.ver` e `imperiumregistro.lixeira.recuperar` (já existiam no jogo).

## 1.2.1 — English
- Every Registro and Vigia permission shows in LuckPerms tab completion (and `/lp tree`) from boot, with or without
  ImperiumCore: the plugin registers them itself at startup, from the permissions table on this page.
- Complete permissions table: `imperiumregistro.lixeira.ver` and `imperiumregistro.lixeira.recuperar` (already in game).

## 1.2.0 — Português
- O ImperiumVigia agora vem dentro deste jar como módulo (mesma pasta, config e chaves). Jar antigo do Vigia instalado junto = o módulo não sobe (nunca duas portas). Interruptores `modulos.registro.ligado` e `modulos.vigia.ligado`.
- Devolução uma vez só: não existem mais `/registroadm reabrir` nem `forcar ignorar-linhagem`. Slot devolvido nunca volta a ficar livre; "forçar" vale só para a regra de qual backup (jogador vivo, morte, túmulo), uma vez por slot.
- Permissão conferida a cada uso em todos os subcomandos.
- Desfazer em lotes, carregando uma seção por vez: 10.000 blocos em 53 s sem atrasar o mundo.
- Sentinela de permissões: registra cada mudança com a origem, compara de tempos em tempos para pegar mudança feita por fora do jogo e avisa a equipe nas críticas. `/registroadm sentinela [conferir]`.
- API para outros plugins registrarem o que mudam (blocos, túmulos, ações de ADM) e Lixeira: o jogador desfaz os últimos 10 itens por 10 min, a equipe recupera por 30 dias, cada item uma vez só. `/registro lixeira` e aba Lixeira.
- Funções que faltavam do CoreProtect, cada uma com interruptor: fluidos em seções marcadas, vida de criaturas, item que sumiu do chão, movimento, texto de placa, `#contar`, `#somar`, `#silencioso`, `#detalhado`, área (`/registro area`, `#area`) e expurgo manual com confirmação dupla.
- Vigia: `/vigia conectar` explica como ligar um programa externo; a porta só abre na rede interna e só para os IPs da lista.

## 1.2.0 — English
- ImperiumVigia now comes inside this jar as a module (same folder, config and keys). Old Vigia jar installed alongside = the module doesn't start (never two ports). Switches `modulos.registro.ligado` and `modulos.vigia.ligado`.
- Return only once: `/registroadm reabrir` and `forcar ignorar-linhagem` no longer exist. A returned slot never becomes free again; "forcing" only applies to the rule of which backup (live player, death, grave), once per slot.
- Permission checked on every use in all subcommands.
- Batched undo, loading one section at a time: 10,000 blocks in 53 s without slowing the world.
- Permission sentinel: logs every change with its origin, compares periodically to catch changes made outside the game and warns staff on critical ones. `/registroadm sentinela [conferir]`.
- API for other plugins to log what they change (blocks, graves, admin actions) and Trash: the player undoes the last 10 items for 10 min, staff recover for 30 days, each item only once. `/registro lixeira` and the Trash tab.
- The missing CoreProtect functions, each with a switch: fluids in marked sections, creature life, items gone from the ground, movement, sign text, `#contar`, `#somar`, `#silencioso`, `#detalhado`, area (`/registro area`, `#area`) and manual purge with double confirmation.
- Vigia: `/vigia conectar` explains how to connect an external program; the port only opens on the internal network and only for listed IPs.

## 1.1.1 — Português
- Desfazer/refazer e devolução de inventário com as garantias contra duplicação (continuam nascendo desligados: `rollbackAtivo` e
  `devolucaoAtiva`).
- A prévia é refeita e comparada antes de executar e vale `rollback.validadePrevia` minutos (padrão 10).
- Rollback seguro por padrão: só mudanças de bloco que não criam item; roubo de baú e bloco quebrado vão para a equipe com a lista
  exata. Novas opções `rollback.moverItens`, `rollback.quebraDeJogador` e `rollback.quebraSemDono`.
- Linhagem de backups: depois de devolver um, os anteriores do mesmo jogador ficam bloqueados; passar por cima só com
  `forcar ignorar-linhagem <motivo>`.
- Backup de morte e de jogador vivo só são devolvidos forçando (`imperiumregistro.inventario.redevolver` + motivo);
  `devolucao.morteSemForcar` para servidores sem o ImperiumTumulo.
- Decisão da equipe nunca durante a execução; estado danificado bloqueia as ações sensíveis sem desfazer nada sozinho.
- Todas as opções do config editáveis dentro do jogo com o ImperiumCore 1.4+.
- **1.1.1:** recarregar e alertas do banco no `/registroadm estado` nos dois idiomas; `servidor` = `principal` de fábrica.

## 1.1.1 — English
- Undo/redo and inventory returns with the anti-duplication guarantees (still shipped turned off: `rollbackAtivo` and
  `devolucaoAtiva`).
- The preview is rebuilt and compared before running and is valid for `rollback.validadePrevia` minutes (default 10).
- Safe rollback by default: only block changes that don't create items; chest theft and broken blocks go to staff with the exact list.
  New options `rollback.moverItens`, `rollback.quebraDeJogador` and `rollback.quebraSemDono`.
- Backup lineage: after one is returned, the player's earlier backups are blocked; override only with
  `forcar ignorar-linhagem <reason>`.
- Death and live-player backups are only returned by forcing (`imperiumregistro.inventario.redevolver` + reason);
  `devolucao.morteSemForcar` for servers without ImperiumTumulo.
- Staff decisions never during execution; a damaged state blocks sensitive actions without undoing anything on its own.
- Every config option editable in game with ImperiumCore 1.4+.
- **1.1.1:** reload and database alerts in `/registroadm estado` in both languages; `servidor` = `principal` by default.

### Versões anteriores / Previous versions
- 1.0.1 — registro, inspetor, pesquisa e estatísticas; diário mais resistente / logging, inspector, lookup and statistics; sturdier journal.
- 1.0.0 — primeira versão / first version.
