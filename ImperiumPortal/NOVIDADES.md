# Novidades — ImperiumPortal

## 2.4.2 — Português
O ImperiumPortal 2.4.2 junta tudo num só plugin: além dos portais, ele agora traz o Espaço Privado e o novo Multiversos, ganha elevador e Fenda do Reino e deixa os portais de jogador muito mais protegidos.

### O que tem de novo
- **Espaço Privado dentro do Portal:** agora o ImperiumPortal traz dentro dele o que antes era o ImperiumEspaco; quem usava o ImperiumEspaco separado pode removê-lo. Dados, pasta, permissões e textos continuam os mesmos; interruptor `modulos.espaco.ligado`.
- **Módulo Multiversos:** regras por mundo (nome exato ou padrão), borda redonda ou quadrada, pré-geração sem travar e `trim` das regiões fora da borda; comando `/mundos`; interruptor `modulos.multiversos.ligado`.
- **Warps do HiddenTeleporters não se perdem:** o Portal devolve esses warps ao arquivo do jogo, com `/portaladm warps`, `/portaladm warps previa` e `/portaladm warps aplicar`.
- **Limite de portais por pessoa:** padrão 4 (2 pares); mais com `imperiumportal.limite.<n>` e sem limite com `imperiumportal.limite.ilimitado`. `/portaladm portais` mostra quem tem quantos.
- **Portal só do dono, do grupo e do clã:** quem viaja é conferido na hora do uso (sair do grupo corta o acesso na mesma hora), e só o dono abre a tela do portal.
- **Uso único:** `/portais usounico <n> sim` faz o portal esquecer o destino depois de usado, mesmo depois de reiniciar.
- **`/portais`:** lista seus portais com posição, destino, uso único e se está quebrado.
- **Escolha do destino:** `/portais destinos` e `/portais destino <seu portal> <destino>`, só com os seus portais e os de quem tem vínculo com você.
- **Mapa:** cada um vê só os próprios portais; os do grupo e do clã aparecem com outro ícone, e os warps da equipe continuam visíveis.
- **Elevador:** marque andares numa coluna com `/elevador criar`; em cima de um andar, agache para descer e pule para subir.
- **Fenda do Reino:** portal temporário com aviso no Discord (se o ImperiumDiscord estiver instalado). Vem desligada.
- **Cobrança opcional:** com a cobrança de teleporte do ImperiumCore ligada, a viagem cobra o valor configurado; sem saldo, não viaja e nada é cobrado.
- **Portais de outros mods:** o portal de teleporte de outro mod entra no limite (o que leva a outro mundo não); a equipe corrige com `/classificarportal`.
- Cinemática na primeira chegada à Capital, quando o caminho for configurado.

### Melhorias
- **Viagem aleatória mais segura:** a chegada é recusada com água ou lava por perto, sem espaço para a cabeça, abaixo da altura mínima ou em pedaço ainda não carregado.
- A viagem aleatória respeita os terrenos protegidos no ponto exato de chegada; `exigirTerrenos` só aceita SimpleClaims ou o terreno do ImperiumClas.
- As faixas das zonas vão até o nível 175, acompanhando o nível máximo do servidor.
- Quem viaja montado para outro mundo desmonta antes, e nenhuma montaria fica presa.
- Elevador, volta da borda e Fenda só levam a lugar com chão firme e sem água ou lava, e não funcionam em combate.
- **Espaço mais protegido:** visitante não usa balde, não colhe, não gira bloco, não monta, não empurra, e explosão não estraga a ilha.
- Depois de chegar, nenhum portal dispara de novo até você sair do lugar (sem ricochete).
- A cobrança acontece antes de desmontar; se a viagem não acontecer, o valor volta sozinho, uma vez só.
- O `trim` do Multiversos pede confirmação dupla, só roda com o mundo fechado, confere o espaço em disco, copia cada região antes de apagar e para se alguém abrir o mundo.
- Os warps migrados têm cópia antes e conferência da contagem depois; se faltar algum, a migração é refeita a partir da cópia.
- Se o Espaço ou o Multiversos der erro, só ele desliga; com o Espaço desligado, as ilhas ficam travadas e ninguém mexe nelas.

### Correções
- A tela do teleportador do jogo mostrava os portais de todo mundo; agora só aparecem os seus e os de quem tem vínculo com você (`portalJogador.telaDoJogo = true` volta a tela antiga).
- Se o jogo não dizia em que bloco você entrou, a viagem passava sem conferência; agora ela é cancelada.
- Um teleportador na altura da cabeça passava sem a sua permissão; agora a altura inteira do corpo é conferida.
- O portal de outro mod sob os pés podia abrir o portão de um portal de jogador; agora só o teleportador do jogo abre.
- Um portal de outro mod com "teleporter" no nome era cancelado por engano; isso não acontece mais.
- Depois de um uso único, não dava para escolher o mesmo destino de novo; agora dá.
- Ser aliado escondia o grupo na conferência de vínculo; não esconde mais.
- Um erro passageiro podia quebrar portal dentro das ilhas do Espaço; não quebra mais.
- Placas e tábuas eram confundidas com portais de outros mods; agora a classificação usa palavra inteira.
- A cinemática não devolvia a câmera ao trocar de mundo; agora devolve.
- Era possível enganar o limite de portais (portal aceso que não contava, posição ou nome reaproveitado); agora não.

### Por que mudou
Juntar Portal, Espaço Privado e Multiversos num só plugin deixa o dono com menos coisa para instalar e atualizar.
Os portais de jogador passaram a ser sempre conferidos para que ninguém use, veja ou desvie o portal de outra pessoa.
As viagens mais seguras evitam chegada em lava, água ou dentro de bloco, e devolvem o dinheiro quando algo falha.

### Ao atualizar
- Tire o jar antigo do ImperiumEspaco: enquanto ele estiver instalado, o módulo Espaço fica desligado.
- A permissão para ignorar a borda do Multiversos é `imperiummultiversos.ignorar.borda`.
- Exige ImperiumCore 1.5.5 ou mais novo.
- Se quiser a tela antiga do teleportador do jogo, ligue `portalJogador.telaDoJogo = true`.

## 2.4.2 — English
ImperiumPortal 2.4.2 brings everything into one plugin: besides portals, it now includes Private Space and the new Multiverses, adds an elevator and the Realm Rift, and makes player portals much better protected.

### What's new
- **Private Space inside Portal:** ImperiumPortal now includes what used to be ImperiumEspaco; if you used ImperiumEspaco separately, you can remove it. Data, folder, permissions and texts stay the same; switch `modulos.espaco.ligado`.
- **Multiverses module:** per-world rules (exact name or pattern), round or square border, pre-generation without lag and `trim` of regions outside the border; `/mundos` command; switch `modulos.multiversos.ligado`.
- **HiddenTeleporters warps are not lost:** Portal returns those warps to the game file, with `/portaladm warps`, `/portaladm warps previa` and `/portaladm warps aplicar`.
- **Per-player portal limit:** 4 by default (2 pairs); more with `imperiumportal.limite.<n>` and unlimited with `imperiumportal.limite.ilimitado`. `/portaladm portais` shows who has how many.
- **Portals for owner, party and clan only:** travelers are checked at the moment of use (leaving the party cuts access right away), and only the owner opens the portal screen.
- **Single use:** `/portais usounico <n> sim` makes the portal forget its destination after use, even after a restart.
- **`/portais`:** lists your portals with position, destination, single use and whether it is broken.
- **Choosing the destination:** `/portais destinos` and `/portais destino <your portal> <destination>`, showing only your portals and those of players linked to you.
- **Map:** everyone sees only their own portals; party and clan portals show with a different icon, and staff warps stay visible.
- **Elevator:** mark floors in a column with `/elevador criar`; standing on a floor, crouch to go down and jump to go up.
- **Realm Rift:** a temporary portal with a Discord announcement (if ImperiumDiscord is installed). Off by default.
- **Optional fee:** with the ImperiumCore teleport fee turned on, travel charges the configured amount; without balance, you don't travel and nothing is charged.
- **Other mods' portals:** another mod's teleport portal counts toward the limit (one leading to another world does not); staff can fix it with `/classificarportal`.
- Cutscene on the first arrival at the Capital, when the path is configured.

### Improvements
- **Safer random travel:** the landing spot is refused with water or lava nearby, without headroom, below the minimum height or in a chunk not yet loaded.
- Random travel respects protected land at the exact landing spot; `exigirTerrenos` only accepts SimpleClaims or ImperiumClas land.
- Zone bands go up to level 175, following the server's max level.
- Players traveling mounted to another world dismount first, and no mount gets stuck.
- Elevator, border return and Rift only take you to solid ground without water or lava, and don't work in combat.
- **Better protected Space:** visitors can't use buckets, harvest, rotate blocks, mount, push, and explosions don't damage the island.
- After arriving, no portal fires again until you step away (no bouncing).
- The fee is charged before dismounting; if the trip doesn't happen, the amount is refunded automatically, only once.
- The Multiverses `trim` asks for double confirmation, only runs with the world closed, checks disk space, backs up each region before deleting and stops if someone opens the world.
- Migrated warps are backed up first and the count is checked afterwards; if any are missing, the migration is redone from the backup.
- If Space or Multiverses fails, only that module turns off; with Space off, the islands are locked and nobody can change them.

### Fixes
- The game teleporter screen showed everyone's portals; now it only shows yours and those of players linked to you (`portalJogador.telaDoJogo = true` brings back the old screen).
- If the game did not report which block you stepped into, the trip went through unchecked; now it is cancelled.
- A teleporter at head height worked without your permission; now your body's full height is checked.
- Another mod's portal under your feet could open a player portal's gate; now only the game teleporter opens it.
- Another mod's portal with "teleporter" in its interaction name was cancelled by mistake; this no longer happens.
- After a single use, you couldn't pick the same destination again; now you can.
- Being an ally hid the party in the link check; it no longer does.
- A temporary error could break portals inside Space islands; it no longer does.
- Signs and planks were mistaken for other mods' portals; classification now uses whole words.
- The cutscene did not give the camera back when changing worlds; now it does.
- The portal limit could be tricked (lit portals not counted, reused positions or names); not anymore.

### Why it changed
Putting Portal, Private Space and Multiverses into one plugin gives server owners less to install and update.
Player portals are now always checked so nobody can use, see or redirect someone else's portal.
Safer travel avoids landing in lava, water or inside blocks, and refunds money when something fails.

### When updating
- Remove the old ImperiumEspaco jar: while it is installed, the Space module stays off.
- The permission to bypass the Multiverses border is `imperiummultiversos.ignorar.borda`.
- Requires ImperiumCore 1.5.5 or newer.
- If you want the old game teleporter screen, set `portalJogador.telaDoJogo = true`.
