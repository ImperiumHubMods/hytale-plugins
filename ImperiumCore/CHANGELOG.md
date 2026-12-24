# Changelog — ImperiumCore

## 1.4.4 — Português
- Moeda única para todos os plugins Imperium: `moeda.simbolo` (vazio = automático pelo ImperiumEssentials/VaultUnlocked, senão `$`) e separadores; os plugins deixam de ter "R$" fixo.
- Tela de Configurações mostra o interruptor `banco.ligado` de cada plugin (só ele: host, usuário e senha nunca aparecem).
- `/imperiumcore status`, `recarregar` e `grupos` em pt-BR e en-US.

## 1.4.4 — English
- Single currency for every Imperium plugin: `moeda.simbolo` (empty = automatic from ImperiumEssentials/VaultUnlocked, else `$`) and separators; plugins no longer have a fixed "R$".
- The Settings screen shows each plugin's `banco.ligado` switch (only that: host, user and password never show up).
- `/imperiumcore status`, `recarregar` and `grupos` in pt-BR and en-US.

## 1.4.3 — Português
- Primeira versão pública.
- Painel do ADM: Configurações de todos os plugins Imperium pela tela (`/imperiumconfig`), com revisão, gravação segura e volta automática em caso de erro.
- Permissões pela tela (`/permissoes`): catálogo de todos os plugins com busca, dar/tirar pelo LuckPerms e registro no `/lp tree` e `/lp editor`.
- Opções que rodam comando ou dão acesso exigem `imperiumcore.config.comandos`; marcas [C] e [R]; segredos nunca aparecem.
- Auditoria central (`/auditoria`): diário encadeado por hash, pesquisa, exportação, saúde, operações pendentes e conferência.
- Operação única: entregas dos plugins nunca acontecem em dobro.
- Banco de dados opcional: `banco.ligado` em cada plugin (padrão desligado); sem banco tudo funciona pelos arquivos locais.
- Idiomas da comunidade para todos os plugins (`/imperiumcore idioma`), log técnico por plugin e comandos pós-boot.
- Aviso de licença (`LICENSE.txt`) dentro do jar.

## 1.4.3 — English
- First public release.
- Admin panel: on-screen Settings for every Imperium plugin (`/imperiumconfig`), with review, safe saving and automatic rollback on error.
- On-screen Permissions (`/permissoes`): catalog of every plugin with search, grant/remove through LuckPerms and registration in `/lp tree` and `/lp editor`.
- Options that run commands or grant access need `imperiumcore.config.comandos`; [C] and [R] marks; secrets never shown.
- Central audit log (`/auditoria`): hash-chained journal, search, export, health, pending operations and verification.
- Single-use operations: plugin deliveries never happen twice.
- Optional database: `banco.ligado` in each plugin (off by default); without a database everything works with local files.
- Community languages for every plugin (`/imperiumcore idioma`), per-plugin technical log and post-boot commands.
- License notice (`LICENSE.txt`) inside the jar.

### Versões anteriores / Previous versions
- 1.4.0–1.4.2 — painel do ADM / admin panel.
- 1.3.0–1.3.4 — auditoria central e operação única / central audit log and single-use operations.
- 1.2.0–1.2.2 — espelho opcional no banco / optional database mirror.
- 1.1.x — comandos pós-boot / post-boot commands.
- 1.0.0 — primeira versão / first version.
