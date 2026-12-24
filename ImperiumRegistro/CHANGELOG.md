# Changelog — ImperiumRegistro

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
