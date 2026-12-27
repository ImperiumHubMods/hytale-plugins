# Novidades — ImperiumClas

## 1.6.2 — Português
O ImperiumClas 1.6.2 vira um sistema único de clã, terreno, grupo e Regiões, com telas no jogo, mapa clicável e proteções que agora valem de verdade.

### O que tem de novo
- Módulo Regiões (no lugar do WorldProtect): `/regiao` (ou `/rg`, com versão de console), 23 bandeiras com permitir/negar/herdar, herança, prioridade, região global por mundo, donos e membros por jogador e por grupo, e temporários com diário.
- Nas Regiões, entrada e saída com volta a um ponto seguro, comando de entrada só da lista branca e `/rg varinha` para marcar a área (bater = ponto 1, usar = ponto 2).
- Núcleo próprio de clã, terreno e grupo: 13 cargos por membro, aliados, convites, terreno por chunk com faixa obrigatória entre clãs diferentes e grupo temporário. Ele liga sozinho quando o SimpleClaims não está instalado.
- `/clas` abre a tela "Meu terreno" com 7 abas (Visitantes, Membros/Cargos, Jogador, Baús, Itens, Criaturas, Ambiente), cadeado com motivo, modelos prontos (fechado, loja aberta, fazenda), regra por jogador, copiar e desfazer.
- `/clas mapa` abre o mapa de quadradinhos clicável: botão esquerdo protege, direito libera, e cada clique é conferido no servidor.
- `/grupo` abre a tela do grupo: convidar, navegar por grupos abertos, expulsar e passar liderança com confirmação, PvP do grupo, HUD de vida e distância (estilos normal, compacto e campo), estatísticas, 10 marcos e ranking.
- Ping no mapa e na bússola (30 segundos, até 1.000 blocos); mapa e bússola mostram membros do grupo e do clã e regiões marcadas "visível no mapa" — nunca um estranho.
- XP do grupo com o RPGLeveling: XP de abate dividido igual, com bônus pelo tamanho (até +100%), só para quem está perto e nunca mais do que sozinho.
- Chat privado de clã e de grupo, que nunca vai ao Discord e passa pelo filtro do ImperiumCore.
- Membro temporário (`/clas temporario`, `/clas efetivar`) e clã desfeito quando o dono fica 90 dias sem entrar (aviso 7 dias antes; dá para desligar).
- Bandeiras com efeito de verdade: PvP, dano de queda e dano de monstro nas Regiões; PvP, fogo amigo, criatura domada (`tamed_damage`) e entrada no terreno; soltar e agarrar item nas Regiões.
- Migradores do SimpleClaims (banco e JSON antigo, com `/clas migrar simpleclaimsjson simular|aplicar`), do WorldProtect e do PartyPro: prévia antes, nada pela metade e os arquivos originais só são lidos.
- Limite de chunks pela permissão do dono do clã (`imperiumclas.terreno.<n>`, até 100 000) e opção `.ilimitado`.

### Melhorias
- Aliança entre clãs só vale com os dois lados (pedido + aceite), e o acesso do aliado ao terreno é decidido pelo clã dono.
- Padrão do terreno igual ao SimpleClaims: PvP e fogo amigo desligados, entrada livre. Um "pvp = negar" de região a guerra nunca libera.
- PvP, fogo amigo, entrada e `tamed_damage` mudam pelo menu e por `/clas bandeira`, com cadeado `imperiumclas.terreno.bandeira.<id>`.
- Proteção mais justa: colher e mover pedem permissão de quebrar, girar pede a de colocar e ação desconhecida pede construir e quebrar (nunca liberada a visitante). "Sem monstros" impede o nascimento natural.
- A máquina do clã funciona no próprio terreno; sem responsável, continua negada.
- O abandono conta só o tempo com o servidor ligado, nunca age na primeira passada depois de ligar e desfaz no máximo 3 clãs por passada.
- Bandeiras que o Hytale não deixa controlar (pegar item andando, estamina, grama, cogumelo, partículas) não são mais oferecidas, e o migrador avisa no relatório em vez de importá-las.
- Senha do grupo mais protegida: no máximo 6 tentativas a cada 6 segundos por jogador e espera de 5 segundos no `/grupo senha`; a senha nunca é importada do PartyPro.
- Todas as permissões aparecem no autocompletar do LuckPerms desde o boot.

### Correções
- Túmulo era tratado como baú — agora estranho não abre (nem com "Abrir baús"), membro só abre com "túmulo aberto pelo clã" e aliado só com a opção do líder. Túmulos com nomes como `OldGraveChest`, tombstone ou gravestone também são reconhecidos.
- Na guerra, quem ficava no spawn ou numa região com PvP proibido podia acertar ou ser acertado — agora a regra vale onde está a vítima e onde está o atacante.
- Na guerra, quem ficava parado no terreno de um terceiro clã (com PvP desligado) podia lutar dali — agora ninguém acerta nem é acertado nesse terreno.
- Com o arquivo de proteção com erro, o dano era cancelado no servidor inteiro, atrapalhando masmorra, chefe, Invasão, arenas e minijogos — agora só nos terrenos e regiões que constam da cópia de leitura. A proteção nunca fica aberta por causa de erro.
- Membro temporário vencido continuava com acesso e contando como aliado — agora perde tudo na hora.
- Dados antigos de abandono (gravados antes da 1.6.0) podiam apagar clãs — agora o relógio de todos os clãs recomeça.
- O modelo "fechado" do menu reabria a entrada do terreno — não reabre mais; e a regra por jogador agora vale também para o dano em criatura domada.
- Tirar todos os cargos de um membro fazia voltar ao padrão — agora fica sem nenhum.
- Fechar o mapa burlava a espera de 2,5 segundos, e a tela do grupo mostrava jogador invisível como online — os dois problemas acabaram.
- Um arquivo de guerra ilegível atrapalhava além da guerra — agora bloqueia só a guerra.

### Por que mudou
- Clã, terreno, grupo e Regiões num plugin só significam menos mods para o dono instalar e nenhum conflito entre eles.
- As bandeiras antes eram só copiadas; agora PvP, entrada e dano realmente obedecem ao que o clã e a equipe escolheram.
- As correções de túmulo, guerra e abandono protegem os itens e o progresso dos jogadores.

### Ao atualizar
- Exige ImperiumCore 1.5.6 ou mais novo.
- Quem vem do SimpleClaims, do WorldProtect ou do PartyPro: rode o migrador primeiro no modo de prévia e depois aplique. Com o SimpleClaims ainda instalado, tudo continua como estava.
- Com `ligado: "nao"`, sem o mod antigo e com terreno ou região gravados, a proteção fica fechada e um erro aparece no log: reative o módulo ou reinstale o mod antigo.

## 1.6.2 — English
ImperiumClas 1.6.2 becomes a single system for clans, land, parties and Regions, with in-game screens, a clickable map and protections that now really work.

### What's new
- Regions module (replacing WorldProtect): `/regiao` (or `/rg`, with a console version), 23 flags with allow/deny/inherit, inheritance, priority, a global region per world, owners and members per player and per party, and temporary members with a log.
- In Regions, entry and exit with a return to a safe spot, entry commands only from the whitelist and `/rg varinha` to mark the area (hit = point 1, use = point 2).
- Own clan, land and party core: 13 roles per member, allies, invites, land per chunk with a mandatory gap between different clans and temporary parties. It turns on by itself when SimpleClaims is not installed.
- `/clas` opens the "My land" screen with 7 tabs (Visitors, Members/Roles, Player, Chests, Items, Creatures, Environment), lock with a reason, ready-made presets (closed, open shop, farm), per-player rules, copy and undo.
- `/clas mapa` opens the clickable square map: left click protects, right click releases, and every click is checked on the server.
- `/grupo` opens the party screen: invite, browse open parties, kick and pass leadership with confirmation, party PvP, health and distance HUD (normal, compact and field styles), statistics, 10 waypoints and ranking.
- Pings on the map and compass (30 seconds, up to 1,000 blocks); map and compass show party and clan members and regions marked "visible on map" — never a stranger.
- Party XP with RPGLeveling: kill XP split evenly, with a size bonus (up to +100%), only for those nearby and never more than solo.
- Private clan and party chat, which never goes to Discord and goes through the ImperiumCore filter.
- Temporary members (`/clas temporario`, `/clas efetivar`) and clans disbanded when the owner stays away for 90 days (warning 7 days before; can be turned off).
- Flags with real effect: PvP, fall damage and monster damage in Regions; PvP, friendly fire, tamed creatures (`tamed_damage`) and entry on land; dropping and picking up items in Regions.
- Migrators from SimpleClaims (database and old JSON, with `/clas migrar simpleclaimsjson simular|aplicar`), WorldProtect and PartyPro: preview first, nothing half-done and the original files are only read.
- Chunk limit by the clan owner's permission (`imperiumclas.terreno.<n>`, up to 100,000) and the `.ilimitado` option.

### Improvements
- Alliances between clans only count when both sides agree (request + accept), and the ally's access to the land is decided by the owning clan.
- Land defaults match SimpleClaims: PvP and friendly fire off, free entry. A region's "pvp = deny" is never lifted by war.
- PvP, friendly fire, entry and `tamed_damage` change through the menu and `/clas bandeira`, with the `imperiumclas.terreno.bandeira.<id>` lock.
- Fairer protection: harvesting and moving need break permission, rotating needs place permission and unknown actions need build and break (never granted to visitors). "No monsters" stops natural spawning.
- The clan's machines work on its own land; with no one responsible, they stay denied.
- Abandonment counts only time with the server on, never acts on the first pass after startup and disbands at most 3 clans per pass.
- Flags Hytale does not let us control (picking up items while walking, stamina, grass, mushrooms, particles) are no longer offered, and the migrator warns in the report instead of importing them.
- Better protected party password: at most 6 attempts every 6 seconds per player and a 5-second wait on `/grupo senha`; the password is never imported from PartyPro.
- Every permission shows up in LuckPerms autocomplete from boot.

### Fixes
- Graves were treated as chests — now strangers cannot open them (not even with "Open chests"), members only with "grave opened by the clan" and allies only with the leader's option. Graves with names like `OldGraveChest`, tombstone or gravestone are also recognized.
- In war, someone standing at spawn or in a region with PvP denied could hit or be hit — now the rule applies where the victim is and where the attacker is.
- In war, someone standing still on a third clan's land (with PvP off) could fight from there — now nobody hits or gets hit on that land.
- With an errored protection file, damage was cancelled across the whole server, getting in the way of dungeons, bosses, Invasion, arenas and minigames — now only on the lands and regions listed in the read-only copy. Protection never stays open because of an error.
- Expired temporary members kept access and still counted as allies — now they lose everything immediately.
- Old abandonment data (saved before 1.6.0) could delete clans — now every clan's clock restarts.
- The "closed" menu preset reopened land entry — it no longer does; and per-player rules now also apply to damage to tamed creatures.
- Removing all of a member's roles made them go back to the default — now they stay with none.
- Closing the map skipped the 2.5-second wait, and the party screen showed invisible players as online — both problems are gone.
- An unreadable war file affected more than the war — now it only blocks the war.

### Why it changed
- Clans, land, parties and Regions in a single plugin mean fewer mods for the owner to install and no conflicts between them.
- Flags used to be only copied; now PvP, entry and damage really obey what the clan and staff chose.
- The grave, war and abandonment fixes protect players' items and progress.

### When updating
- Requires ImperiumCore 1.5.6 or newer.
- Coming from SimpleClaims, WorldProtect or PartyPro: run the migrator in preview mode first, then apply. With SimpleClaims still installed, everything stays as it was.
- With `ligado: "nao"`, without the old mod and with saved land or regions, protection stays closed and an error shows up in the log: turn the module back on or reinstall the old mod.
