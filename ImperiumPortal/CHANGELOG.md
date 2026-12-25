# Changelog — ImperiumPortal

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
