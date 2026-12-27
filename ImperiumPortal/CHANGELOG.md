# Changelog — ImperiumPortal

## 2.4.2 — Português
- **Portal de jogador:** a conferência do portão olha a altura inteira do seu corpo, do bloco de baixo até a cabeça — um teleportador na
  altura da cabeça também precisa da sua permissão. Se o corpo for grande demais para conferir tudo, a viagem é cancelada (nunca passa
  sem conferência).
- **Portais de outros mods:** um portal de outro mod com "teleporter" no nome da interação não é mais cancelado por engano; só o
  teleportador do jogo, reconhecido pelo id exato, passa pelo portão.

## 2.4.2 — English
- **Player portal:** the gate check covers your whole body height, from the block below up to your head — a teleporter at head height
  also needs your permission. If the body is too large to check everything, the trip is cancelled (it never goes through unchecked).
- **Other mods' portals:** another mod's portal with "teleporter" in its interaction name is no longer cancelled by mistake; only the
  game teleporter, recognised by its exact id, goes through the gate.

## 2.4.1 — Português
- **Portal de jogador:** só o teleportador do jogo abre o portão. Se o jogo mandar a viagem do teleportador mas não houver um teleportador
  do jogo sob seus pés (só o portal de outro mod, ou nada), a viagem é cancelada. Com dois teleportadores sob os pés, você precisa poder
  usar os dois.
- **RTP:** a exigência de terrenos (`exigirTerrenos`) só é atendida pelo SimpleClaims ou pelo terreno do ImperiumClas — nome de proteção
  desconhecido não conta mais como terreno.
- **Espaço com o jar antigo:** o mundo dos espaços só fica aberto se o plugin antigo estiver carregado e ligado naquele momento; senão
  continua travado.
- **Cobrança:** se o mundo falhar antes de começar a viagem (não só demorar), o valor cobrado volta sozinho, uma vez só.

## 2.4.0 — Português
- **Portal de jogador sempre conferido:** se o jogo não disser em que bloco você entrou, o Portal procura o teleportador nos seus pés; se não
  achar, a viagem é cancelada (antes ela passava). Só o dono, o grupo e o clã viajam, sempre.
- **Uso único:** depois de usar e o destino ser limpo, você pode escolher o MESMO destino de novo.
- **Escolha do destino sem vazar nada:** a tela do teleportador do jogo mostrava os portais de todo mundo. Agora o destino é escolhido por
  `/portais destinos` e `/portais destino <seu portal> <destino>`, só com os seus portais e os de quem tem vínculo com você
  (`portalJogador.telaDoJogo = true` volta a tela do jogo).
- **Vínculo:** aliado não esconde mais o grupo (exige ImperiumCore 1.5.5).
- **Warps migrados:** depois de o jogo reler o `warps.json`, a quantidade é conferida; se faltar, a migração é refeita a partir da cópia.
- **Destino seguro:** elevador, volta da borda e Fenda só levam a lugar com chão, espaço e sem água/lava; andar de elevador precisa de bloco
  sólido. Elevador e Fenda não funcionam em combate. Tirar andar alheio só o dono do elevador, a equipe ou quem controla o terreno com dono.
- **Cobrança:** o débito acontece fora do mundo do jogo e antes de desmontar; se a viagem não acontecer, o valor volta sozinho.
- **RTP:** respeita os terrenos da proteção única (Clas, Terreno), no ponto exato de chegada.
- **Espaço:** com o módulo desligado ou com erro, o mundo dos espaços fica travado (ninguém mexe nas ilhas) e os comandos dizem
  "desligado". Teleporte do Espaço desmonta antes de trocar de mundo. Erro passageiro não quebra mais portal dentro das ilhas.
- **Multiversos:** o `trim` para se alguém abrir o mundo no meio e confere o espaço em disco antes; a permissão da borda passou a ser
  `imperiummultiversos.ignorar.borda`.
- **Pequenos:** classificador de portais de outros mods por palavra inteira (placa/tábua não contam); cinemática devolve a câmera ao trocar de mundo.

## 2.4.1 — English
- **Player portal:** only the game's teleporter opens the gate. If the game runs the teleporter trip but there is no game teleporter under
  your feet (only another mod's portal, or nothing), the trip is cancelled. With two teleporters under your feet you must be allowed to
  use both.
- **RTP:** the claims requirement (`exigirTerrenos`) is met only by SimpleClaims or ImperiumClas land — an unknown protection name no
  longer counts as claims.
- **Space with the old jar:** the spaces world stays open only if the old plugin is loaded and enabled at that moment; otherwise it stays locked.
- **Charges:** if the world fails before the trip starts (not only when slow), the amount charged is refunded automatically, exactly once.

## 2.4.0 — English
- **Player portal always checked:** if the game does not say which block you walked into, the Portal looks for the teleporter at your feet;
  if none is found, the trip is cancelled (it used to go through). Only the owner, party and clan travel.
- **Single use:** after use, once the destination is cleared you can pick the SAME destination again.
- **Destination choice without leaks:** the game's teleporter screen listed everyone's portals. Now pick the destination with
  `/portais destinos` and `/portais destino <your portal> <destination>`, only your portals and those of linked players
  (`portalJogador.telaDoJogo = true` brings the game screen back).
- **Link:** an ally no longer hides a party link (requires ImperiumCore 1.5.5).
- **Migrated warps:** after the game reloads `warps.json`, the count is checked; if any are missing, the migration is redone from the copy.
- **Safe destination:** elevator, border return and Rift only take you to a spot with ground, room and no water/lava; elevator floors need a
  solid block. Elevator and Rift do not work in combat. Only the elevator owner, staff or whoever controls an owned claim may remove a floor.
- **Charge:** the debit happens outside the game world and before dismounting; if the trip does not happen, the amount is refunded.
- **RTP:** respects unified-protection claims (Clans, Terrain) at the exact landing spot.
- **Space:** with the module off or failed, the spaces world is locked (nobody touches the islands) and commands say "off". Space
  teleports dismount before changing worlds. A transient error no longer breaks portals inside islands.
- **Multiverses:** `trim` stops if someone opens the world midway and checks disk space first; the border permission is now
  `imperiummultiversos.ignorar.borda`.
- **Small:** other mods' portal classifier by whole word (signs/planks do not count); the cinematic returns the camera when changing worlds.

## 2.3.0 — Português
- **Espaço e Multiversos dentro do Portal:** o Espaço Privado (1.3.0) e o novo Multiversos (1.0.0) agora vêm neste mesmo jar, cada um
  com seu interruptor (`modulos.espaco.ligado`, `modulos.multiversos.ligado`). Se um falhar, só ele desliga. Com o jar antigo do Espaço
  instalado, o módulo fica desligado até você tirar o antigo. Dados, pasta, permissões e textos do Espaço continuam os mesmos.
- **Espaço mais protegido:** visitante não usa balde, não colhe, não gira bloco, não monta, não empurra e explosão não estraga a ilha.
- **Multiversos:** regras por mundo (nome exato ou padrão), borda redonda ou quadrada, pré-geração sem travar e `trim` das regiões
  fora da borda. O `trim` pede confirmação dupla, só roda com o mundo fechado e copia cada região antes de apagar. `/mundos`.
- **Elevador:** marque andares numa coluna com `/elevador criar`; em cima de um andar, agache para descer e pule para subir.
- **Portais de outros mods:** o portal de teleporte de outro mod entra no limite de portais; o que leva a outro mundo não entra. A equipe
  corrige com `/classificarportal`. A fabricação desses portais nunca é travada.
- **Fenda do Reino:** portal temporal nosso, com aviso no Discord (se o ImperiumDiscord estiver instalado). Vem desligada.
- **Chegada:** a conferência de criaturas conta a partir da chegada de verdade; depois de chegar, nenhum portal dispara de novo até
  você sair do lugar (sem ricochete). Cinemática da 1ª chegada à Capital (quando o caminho for configurado).

## 2.3.0 — English
- **Space and Multiverses inside the Portal:** Private Space (1.3.0) and the new Multiverses (1.0.0) now ship in this jar, each with its
  own switch (`modulos.espaco.ligado`, `modulos.multiversos.ligado`). If one fails, only that one turns off. With the old Space jar
  installed, the module stays off until you remove it. Space data, folder, permissions and texts are unchanged.
- **Better protected Space:** visitors can't use buckets, harvest, rotate blocks, mount or push, and explosions don't damage islands.
- **Multiverses:** per-world rules (exact name or pattern), round or square border, lag-free pre-generation and `trim` of regions outside
  the border. `trim` needs a double confirmation, only runs with the world closed and copies every region before deleting it. `/mundos`.
- **Elevator:** mark floors on a column with `/elevador criar`; standing on a floor, crouch to go down and jump to go up.
- **Other mods' portals:** another mod's teleport portal counts toward the portal limit; one that leads to another world does not. Staff
  fix it with `/classificarportal`. Crafting those portals is never blocked.
- **Kingdom Rift:** our own temporal portal, announced on Discord (if ImperiumDiscord is installed). Off by default.
- **Arrival:** the creature check counts from the real arrival; after arriving, no portal fires again until you step away (no bouncing).
  First-arrival cinematic at the Capital (once the camera path is configured).

## 2.2.0 — Português
- **Viagem aleatória mais segura:** o lugar de chegada é recusado se houver água ou lava na coluna (2 abaixo a 3 acima) ou nos 4 vizinhos,
  se faltar espaço para a cabeça, se ficar abaixo da altura mínima ou se qualquer pedaço ainda não estiver carregado.
- **Zonas até o nível 175:** as faixas das zonas acompanham o nível máximo do servidor.
- **Montado entre mundos:** quem viaja montado para outro mundo desmonta antes (nenhuma montaria fica presa); se não der, a viagem é cancelada.
- **Cobrança opcional:** com a cobrança de teleporte do ImperiumCore ligada, a viagem cobra o valor configurado — o valor mostrado é o
  mesmo valor cobrado; sem saldo, não viaja e nada é cobrado. Desligada por padrão.

## 2.2.0 — English
- **Safer random travel:** the arrival spot is refused if there is water or lava in the column (2 below to 3 above) or in the 4 neighbours,
  if there is no head room, if it is below the minimum height or if any piece is not loaded yet.
- **Zones up to level 175:** zone ranges follow the server's maximum level.
- **Mounted across worlds:** whoever travels mounted to another world is dismounted first (no mount left stuck); if that fails, the trip is cancelled.
- **Optional charge:** with ImperiumCore's teleport charge on, the trip charges the configured amount — the amount shown is the amount
  charged; without balance, no trip and nothing charged. Off by default.

## 2.1.0 — Português
- **Portal só do dono, do grupo e do clã:** quem viaja é conferido na hora do uso (sair do grupo corta o acesso na mesma hora). Só o dono
  abre a tela do portal (ninguém mais renomeia nem troca o destino). O destino precisa ser outro portal de jogador de alguém com vínculo —
  nunca um warp da equipe. Clã aliado conta só se o servidor ligar.
- **Uso único que não se perde:** `/portais usounico <n> sim` — o portal esquece o destino depois de usado, mesmo depois de reiniciar.
- **Portal quebrado pela regra:** se o dono perder o direito no lugar (saiu do clã do terreno), o portal quebra, a vaga volta e ele só
  funciona de novo se for quebrado e colocado outra vez.
- **Mapa:** cada um vê só os próprios portais; os do grupo/clã aparecem com outro ícone; os warps da equipe continuam visíveis.
- **`/portais`:** lista seus portais (posição, destino, uso único, quebrado).
- Correções de segurança: portal aceso conta no limite; conferência que não consegue ler o mundo nunca devolve vaga; posição reaproveitada
  não engana o limite; dono do warp conferido pela posição (nome reaproveitado não engana).

## 2.1.0 — English
- **Portal only for the owner, party and clan:** who travels is checked at use time (leaving the party cuts access at once). Only the owner
  opens the portal screen (nobody else renames or redirects it). The destination must be another player portal of someone linked — never a
  staff warp. Allied clans count only if the server turns it on.
- **Single use that is not lost:** `/portais usounico <n> sim` — the portal forgets its destination after use, even after a restart.
- **Portal broken by the rule:** if the owner loses rights where it stands (left the clan owning the land), the portal breaks, the slot comes
  back and it only works again if broken and placed again.
- **Map:** everyone sees only their own portals; party/clan ones show with another icon; staff warps stay visible.
- **`/portais`:** lists your portals (position, destination, single use, broken).
- Security fixes: a lit portal counts toward the limit; a check that cannot read the world never returns a slot; reusing a position does
  not fool the limit; warp owner checked by position (a reused name does not fool it).

## 2.0.0 — Português
- **Warps do HiddenTeleporters não se perdem:** o Portal lê o `warps_hidden.json` que esse mod cria e devolve os warps ao arquivo do jogo
  (`warps.json`). Com o mod instalado, o `warps.json` vira um espelho; sem ele, os dois são juntados e o arquivo antigo fica guardado como
  `.migrado`. Sempre com cópia antes e conferência da contagem depois. `/portaladm warps` (conferir), `warps previa` e `warps aplicar`.
- **Portal de jogador com limite próprio:** o teleportador do jogo passa a ter limite por pessoa, contado por unidade (4 = 2 pares).
  Padrão 4 sem permissão; mais por `imperiumportal.limite.<n>` (vale o maior); `imperiumportal.limite.ilimitado` para a equipe.
  O dono só é gravado quando o bloco aparece mesmo no mundo (outra proteção pode cancelar antes) e a vaga volta quando o portal é quebrado.
  `/portaladm portais` mostra quem tem quantos.
- Todas as permissões do Portal aparecem no autocompletar do LuckPerms desde o boot.

## 2.0.0 — English
- **HiddenTeleporters warps are not lost:** the Portal reads the `warps_hidden.json` that mod creates and returns the warps to the game file
  (`warps.json`). With the mod installed, `warps.json` becomes a mirror; without it, both are merged and the old file is kept as `.migrado`.
  Always with a copy before and a count check after. `/portaladm warps` (check), `warps previa` and `warps aplicar`.
- **Player portal with its own limit:** the game teleporter now has a per-player limit, counted per unit (4 = 2 pairs). Default 4 without
  permission; more via `imperiumportal.limite.<n>` (highest wins); `imperiumportal.limite.ilimitado` for staff. The owner is only recorded
  once the block really appears in the world (another protection may cancel first) and the slot comes back when the portal is broken.
  `/portaladm portais` shows who has how many.
- All Portal permissions show up in LuckPerms autocomplete from boot.

## 1.2.6 — Português
- Revisão de segurança da chegada protegida: a realocação (criatura perto na chegada) não teleporta se o jogador entrou em combate, atacou (perdeu a proteção) ou a chegada mudou, e uma realocação que estourou o tempo nunca roda depois.
- Ninguém fica invulnerável nem fora da mira das criaturas por engano: sair do jogo, sair do mundo de destino ou a chegada não se confirmar encerra ou encurta a proteção, e a mira é devolvida a todo jogador que não está mais protegido.
- Chegada reconhecida também quando o jogador já andou para longe do ponto (a contagem curta da proteção começa na hora).
- O sorteio dentro da zona respeita o raio mínimo e o máximo depois do ajuste ao chunk; o mapa das zonas nunca passa do `raioMaximo`.
- `/portaladm blocos mover`: movimento com reivindicação atômica (um movimento dado como falho não roda depois) e auditoria/`blocos.log` com o resultado real (parcial = erro).

## 1.2.6 — English
- Safe-arrival security review: relocation (creature near on arrival) does not teleport if the player entered combat, attacked (lost protection) or the arrival changed, and a relocation that timed out never runs later.
- Nobody stays invulnerable or out of creatures' sight by mistake: leaving the game, leaving the destination world or an unconfirmed arrival ends or shortens protection, and sight is restored to every player no longer protected.
- Arrival is also recognized when the player already walked away from the spot (the short protection countdown starts right away).
- The in-zone draw honors the minimum and maximum radius after the chunk adjustment; the zone map never goes beyond `raioMaximo`.
- `/portaladm blocos mover`: atomic claim (a move reported as failed never runs later) and audit/`blocos.log` with the real result (partial = error).

## 1.2.5 — Português
- **Viagem dentro da zona do nível:** um mapa das zonas (mesma conta do nível das criaturas do RPGLeveling) é feito uma vez por mundo e o sorteio escolhe pontos DENTRO da zona do jogador — acabou a busca num anel enorme que caía em outra zona e desistia. O anel antigo fica só como reserva (`rtp.sortearNaZona`, `passoMapaZonas`, `raioMapaZonas`).
- **Chegada segura de verdade:** a proteção vale desde o teleporte e só começa a contar quando o jogador se mexe no destino (tela de carregamento longa não gasta a proteção), até `segundosProtecaoMaxima`; durante a proteção o jogador fica **fora da mira das criaturas** (`invisivelNaProtecao`) além de não levar dano.
- **Segunda conferência de criaturas na chegada:** 2 s depois de chegar (as criaturas do lugar já carregaram) confere de novo e, se houver criatura perto, leva o jogador a outro lugar seguro sem cobrar espera (`reconferirChegada`, `realocacoesMaximas`). A conferência da busca também espera mais as criaturas do chunk recém-carregado.
- **Cuidado de noite:** de noite (luz do sol abaixo de `luzMinimaDia`) o raio de criaturas é maior (`raioMonstrosNoite`) e a proteção mais longa (`segundosProtecaoNoite`), com aviso ao jogador.
- **Portal:** dispara na primeira passada e, se a busca falhar com o jogador ainda dentro, tenta de novo sozinho (sem precisar sair e entrar); partícula visível de fábrica (`MagicPortal_ForgottenTemple`).
- **Equipe:** `/portaladm espera limpar <nick>`; `/portaladm blocos achar|livres|mover` (mundo da capital, funciona pelo console; mover leva blocos grandes com rotação e anota o comando de desfazer em `blocos.log`); status mostra o mapa das zonas e as realocações.

## 1.2.5 — English
- **Travel inside the level zone:** a zone map (same math as RPGLeveling creature levels) is built once per world and the draw picks points INSIDE the player's zone — no more huge ring search that landed in other zones and gave up. The old ring stays only as a fallback (`rtp.sortearNaZona`, `passoMapaZonas`, `raioMapaZonas`).
- **Truly safe arrival:** protection starts at the teleport and only starts counting down once the player moves at the destination (a long loading screen no longer burns it), up to `segundosProtecaoMaxima`; while protected the player is **out of creatures' sight** (`invisivelNaProtecao`) besides taking no damage.
- **Second creature check on arrival:** 2 s after arriving (the spot's creatures are loaded) it checks again and, if a creature is near, moves the player to another safe spot with no cooldown (`reconferirChegada`, `realocacoesMaximas`). The search check also waits longer for creatures of freshly loaded chunks.
- **Night care:** at night (sunlight below `luzMinimaDia`) the creature radius is larger (`raioMonstrosNoite`) and protection longer (`segundosProtecaoNoite`), with a message to the player.
- **Portal:** triggers on the first pass and, if the search fails while the player is still inside, retries on its own (no need to step out and back in); visible particle by default (`MagicPortal_ForgottenTemple`).
- **Staff:** `/portaladm espera limpar <nick>`; `/portaladm blocos achar|livres|mover` (capital world, works from the console; move carries big blocks with rotation and logs the undo command in `blocos.log`); status shows the zone map and relocations.

## 1.2.4 — Português
- Primeira versão pública.
- `/rtp` para um lugar seguro na zona do nível do jogador (RPGLeveling), fora de terrenos e áreas proibidas.
- Aquecimento parado, proteção na chegada, sem fuga de combate e espera por rank/VIP com piso mínimo.
- Capital protegida por permissão, portal configurável e vigia que recarrega o mundo da capital.
- Telas de viagem e painel da equipe no Menu do Reino; todas as opções editáveis no painel do ADM do ImperiumCore 1.4+.
- Auditoria central de todo teleporte (origem e destino) e das recusas; pt-BR e en-US.
- Guia para adaptar centro, áreas proibidas, capital e portal ao seu mapa.
- Aviso da capital protegida e respostas de `/portaladm testar`, `simular` e `zonas` no idioma de quem lê.
- **1.2.4:** padrões neutros de fábrica: `rtp.centroX/centroZ` vazios (= spawn do mundo de destino), `areasProibidas` e `portais` vazios; o teste do templo volta ao spawn do mundo.

## 1.2.4 — English
- First public release.
- `/rtp` to a safe spot in the player's level zone (RPGLeveling), outside claims and forbidden areas.
- Still warm-up, arrival protection, no combat escape and rank/VIP cooldowns with a minimum floor.
- Permission-protected capital, configurable portal and a watchdog that reloads the capital world.
- Travel screens and staff panel in the Realm Menu; every option editable in the ImperiumCore 1.4+ admin panel.
- Central audit of every teleport (origin and destination) and refusal; pt-BR and en-US.
- Guide to adapt center, forbidden areas, capital and portal to your map.
- Protected-capital message and replies from `/portaladm testar`, `simular` and `zonas` in the reader's language.
- **1.2.4:** neutral factory defaults: `rtp.centroX/centroZ` empty (= spawn of the destination world), `areasProibidas` and `portais` empty; the temple test returns to the world spawn.

### Versões anteriores / Previous versions
- 1.2.2 — idioma de quem lê nas respostas da equipe / reader's language in staff replies.
- 1.2.1 — painel de configurações do ImperiumCore 1.4+ / ImperiumCore 1.4+ settings panel.
- 1.2.0 — auditoria central e idioma por jogador / central audit and per-player language.
- 1.1.0 — telas e Menu do Reino / screens and Realm Menu.
- 1.0.2 — espelho opcional no banco / optional database mirror.
- 1.0.1 — vigia da capital / capital watchdog.
- 1.0.0 — primeira versão interna / first internal version.
