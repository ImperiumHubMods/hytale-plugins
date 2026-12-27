# Novidades — ImperiumEssentials

## 1.9.1 — Português
O ImperiumEssentials 1.9.1 é a maior atualização do plugin até agora: ele virou um conjunto de módulos e passa a cuidar também de teleporte, spawn, moderação, ferramentas da equipe e da vida do servidor, com uma hierarquia de equipe mais segura.

### O que tem de novo
- **Módulos isolados:** moderação, conversa, teleporte, comandos, kits, chat, lista, equipe, mapa e menu sobem cada um sozinho; se um der erro, só ele desliga e o resto segue. Interruptor por módulo em `modulos.<chave>` e estado em `/essadm status`.
- **Spawn do Essentials:** spawn em camadas (do seu grupo → do mundo → principal) e spawn de primeira entrada, com `/setspawn`, `/delspawn`, `/spawns` e `/spawn <nick>`.
- **Teleporte da equipe:** `/tp <nick>`, `/tp <nick> <nick>`, `/tp x y z`, `/tphere` e `/tpall` (com confirmação), sempre registrados.
- **`/back <tipo>`:** volta ao último lugar de cada tipo (morte, casa, spawn, teleporte, tpa, warp, mundo). Voltar à morte exige `imperiumessentials.voltar.morte` (ideal para VIP).
- **Cobrança de teleporte (desligada de fábrica):** liga pela chave `teleporte.cobrar` do ImperiumCore; cobra só quando o teleporte acontece; a equipe e quem tem `imperiumessentials.teleporte.gratis` não pagam.
- **Migrador do EssentialsPlus e do AdminUI:** `/essmigrar detectar|simular|aplicar|forcar` traz casas, warps, spawns, kits, saldos, silêncios, bans temporários, apelidos, ignorados, regras, anúncios, comandos personalizados e as escolhas do bastão. Simular não grava nada.
- **Vida do servidor:** mensagem de boas-vindas, `/regras`, `/discord`, `/motd`, mensagens de entrada e saída, boas-vindas na primeira entrada e anúncios agendados por público (ex.: só VIP).
- **AFK automático:** o jogador aparece como "ausente" na lista e ninguém é expulso por AFK. A noite pode passar ignorando quem está AFK (vem desligado).
- **Mods do servidor:** `/modlist` (`/mods`) para todos, com busca sem acento, filtro nossos/terceiros/bibliotecas e ícone por mod; o ADM esconde itens com `/modlist esconder <nome>`.
- **Índice da equipe:** `/admin` e `/admin <apelido>` (os apelidos do AdminUI continuam valendo); outros mods podem registrar telas pela API.
- **Ferramentas da equipe (`/equipe`):** ban e whitelist pelo nome, inclusive de quem nunca entrou; `/equipe tps` com CPU, memória e TPS/MSPT de cada mundo; backups do jogo; matar, modo de jogo, modelo e voltar à skin, ver inventário, invisível e botões do ADM.
- **Bastão do ADM (`/bastao`):** cada clique (esquerdo, direito, meio, habilidades) abre a tela que o ADM escolheu.
- **Hierarquia de três níveis: DONO > ADM > moderação.** Ninguém pune o DONO, e a moderação só age sobre quem não é da equipe. Grupos definidos em `gruposDono` e `gruposAdmin`.
- **Saldo no placar sem PlaceholderAPI:** `%imperiumessentials_saldo%` e variações funcionam pelo ImperiumCore e pelo BetterScoreBoard; os nomes antigos do EssentialsPlus chegam ao mesmo saldo.
- **Para outros plugins:** `ApiEssentials.canalDoChat(evento)` diz se a mensagem é GERAL, COMERCIO, LOCAL ou EQUIPE.

### Melhorias
- A economia nunca cai por erro de outro módulo.
- Só valores inteiros: o dinheiro aparece sempre com `,00`, e o valor mostrado é sempre o valor debitado, inclusive em cobranças vindas de outros plugins.
- Um antispam só para todos os canais do chat, sempre pela conta do jogador, nunca pelo IP. O texto que vai ao chat e ao Discord passa pelo filtro do ImperiumCore (sem cor, link ou IP).
- Todas as permissões aparecem no autocompletar do LuckPerms desde o início, incluindo as de cada kit, warp e rank.
- O teleporte da equipe respeita mundo fechado, saída só pelo portal e combate de quem é levado; `/tp x y z` procura chão seguro e nunca deixa ninguém dentro de bloco.
- **Modo seguro:** se o registro de auditoria parar de gravar, ações sensíveis (modo de jogo, invisível, backup, whitelist, inventário, botões do ADM) ficam travadas para jogadores; o console continua funcionando.
- Se a moderação ou o chat caírem por erro, os bans e silêncios continuam valendo.
- Migração mais segura: saldo só conta como pago depois do crédito confirmado, cópia dos kits antes de sobrescrever e relatório do que foi trocado.
- Um backup por vez, e o estorno do teleporte cobrado é conferido e registrado.

### Correções
- Sem PlaceholderAPI, o placar mostrava `%imperiumessentials_saldo%` em vez do saldo; agora o saldo aparece.
- Trocar um ban por outro mais longo podia deixar o jogador sem ban se o novo falhasse; agora o ban anterior volta.
- Se nem o ban novo nem o anterior entrarem, a conta fica barrada na entrada até a equipe resolver, e a equipe é avisada.
- Um curinga (`*` ou `imperiumessentials.*`) transformava todo ADM em DONO; agora o DONO vem só dos grupos de `gruposDono`.
- `/tphere`, `/spawn <nick>` e `/tp a b` revelavam que um ADM invisível era da equipe; agora respondem "não está on-line".
- Se a consulta do silêncio falhasse, a mensagem passava; agora ela é barrada.
- Um moderador conseguia mexer em quem é da equipe, desfazer ban de ADM ou rebaixar um ban mais rígido; isso não acontece mais.
- O modo seguro deixava desligar a whitelist; agora barra ligar e desligar (o console passa).

### Por que mudou
Juntar teleporte, spawn, moderação e ferramentas da equipe no Essentials significa menos plugins para o dono instalar e manter.
Os módulos isolados evitam que um erro derrube o servidor inteiro, e a economia fica sempre de pé.
A hierarquia DONO > ADM > moderação e o modo seguro fecham brechas em que alguém da equipe podia punir ou desfazer punições de quem está acima.

### Ao atualizar
- Coloque os grupos do dono em `gruposDono` e os da administração em `gruposAdmin`. Com `gruposDono` vazio (padrão), ninguém fica acima dos ADMs.
- A permissão `imperiumessentials.dono` saiu: dê à equipe as permissões explícitas, sem curinga.
- Exige ImperiumCore 1.5.2 ou mais novo.
- Vindo do EssentialsPlus ou do AdminUI, rode `/essmigrar simular` antes de `/essmigrar aplicar`.
- Valores digitados com centavos (ex.: `10,50`) passam a ser recusados; `10` e `10,00` valem 10.

## 1.9.1 — English
ImperiumEssentials 1.9.1 is the plugin's biggest update so far: it is now a set of modules and also handles teleport, spawn, moderation, staff tools and server life, with a safer staff hierarchy.

### What's new
- **Isolated modules:** moderation, chat, teleport, commands, kits, chat channels, list, staff, map and menu each start on their own; if one fails, only that one turns off and the rest keeps going. One switch per module in `modulos.<chave>` and status in `/essadm status`.
- **Essentials spawn:** layered spawn (your group → the world → main) and first-join spawn, with `/setspawn`, `/delspawn`, `/spawns` and `/spawn <nick>`.
- **Staff teleport:** `/tp <nick>`, `/tp <nick> <nick>`, `/tp x y z`, `/tphere` and `/tpall` (with confirmation), always logged.
- **`/back <type>`:** returns to the last place of each type (death, home, spawn, teleport, tpa, warp, world). Returning to your death point requires `imperiumessentials.voltar.morte` (great for VIP).
- **Teleport fees (off by default):** turned on with the ImperiumCore `teleporte.cobrar` key; charges only when the teleport actually happens; staff and anyone with `imperiumessentials.teleporte.gratis` pay nothing.
- **EssentialsPlus and AdminUI migrator:** `/essmigrar detectar|simular|aplicar|forcar` brings homes, warps, spawns, kits, balances, mutes, temporary bans, nicknames, ignore lists, rules, announcements, custom commands and the staff wand choices. Simulate writes nothing.
- **Server life:** welcome message, `/regras`, `/discord`, `/motd`, join and leave messages, first-join welcome and scheduled announcements by audience (e.g. VIP only).
- **Automatic AFK:** the player shows as "away" in the list and nobody is kicked for being AFK. The night can be skipped ignoring AFK players (off by default).
- **Server mods:** `/modlist` (`/mods`) for everyone, with accent-insensitive search, ours/third-party/libraries filter and an icon per mod; admins hide entries with `/modlist esconder <name>`.
- **Staff index:** `/admin` and `/admin <alias>` (AdminUI aliases still work); other mods can register screens through the API.
- **Staff tools (`/equipe`):** ban and whitelist by name, even for players who never joined; `/equipe tps` with CPU, memory and TPS/MSPT for each world; game backups; kill, game mode, model and back to skin, inventory view, vanish and admin buttons.
- **Admin wand (`/bastao`):** each click (left, right, middle, abilities) opens the screen the admin picked.
- **Three-level hierarchy: OWNER > ADMIN > moderation.** Nobody can punish the OWNER, and moderators only act on non-staff players. Groups set in `gruposDono` and `gruposAdmin`.
- **Balance on the scoreboard without PlaceholderAPI:** `%imperiumessentials_saldo%` and its variants work through ImperiumCore and BetterScoreBoard; the old EssentialsPlus names reach the same balance.
- **For other plugins:** `ApiEssentials.canalDoChat(event)` tells whether a message is GERAL, COMERCIO, LOCAL or EQUIPE.

### Improvements
- The economy never goes down because of another module's error.
- Whole numbers only: money always shows with `,00`, and the amount shown is always the amount charged, including charges coming from other plugins.
- A single anti-spam for every chat channel, always by player account, never by IP. Text sent to chat and Discord goes through the ImperiumCore filter (no colors, links or IPs).
- Every permission shows in the LuckPerms autocomplete from startup, including those for each kit, warp and rank.
- Staff teleport respects closed worlds, portal-only exits and the combat state of the player being moved; `/tp x y z` looks for safe ground and never leaves anyone inside a block.
- **Safe mode:** if the audit log stops recording, sensitive actions (game mode, vanish, backup, whitelist, inventory, admin buttons) are locked for players; the console keeps working.
- If moderation or chat crash, bans and mutes stay in force.
- Safer migration: a balance only counts as paid after the credit is confirmed, kits are backed up before being overwritten and the report lists what was replaced.
- One backup at a time, and teleport fee refunds are checked and logged.

### Fixes
- Without PlaceholderAPI, the scoreboard showed `%imperiumessentials_saldo%` instead of the balance; now the balance shows.
- Replacing a ban with a longer one could leave the player unbanned if the new ban failed; now the previous ban comes back.
- If neither the new nor the old ban can be applied, the account is blocked at login until staff sort it out, and staff are notified.
- A wildcard (`*` or `imperiumessentials.*`) turned every admin into an OWNER; now OWNER comes only from the groups in `gruposDono`.
- `/tphere`, `/spawn <nick>` and `/tp a b` revealed that a vanished admin was staff; now they answer "not online".
- If the mute check failed, the message went through; now it is blocked.
- A moderator could act on staff members, undo an admin's ban or downgrade a stricter ban; this no longer happens.
- Safe mode allowed turning the whitelist off; now it blocks turning it on and off (the console still can).

### Why it changed
Bringing teleport, spawn, moderation and staff tools into Essentials means fewer plugins for server owners to install and maintain.
Isolated modules keep one error from taking the whole server down, and the economy always stays up.
The OWNER > ADMIN > moderation hierarchy and safe mode close gaps where a staff member could punish, or undo punishments of, someone above them.

### When updating
- Put the owner groups in `gruposDono` and the admin groups in `gruposAdmin`. With `gruposDono` empty (default), nobody is above the admins.
- The `imperiumessentials.dono` permission was removed: give staff explicit permissions, without wildcards.
- Requires ImperiumCore 1.5.2 or newer.
- Coming from EssentialsPlus or AdminUI, run `/essmigrar simular` before `/essmigrar aplicar`.
- Amounts typed with cents (e.g. `10,50`) are now refused; `10` and `10,00` count as 10.
