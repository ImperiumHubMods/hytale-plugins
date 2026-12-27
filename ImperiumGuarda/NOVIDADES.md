# Novidades — ImperiumGuarda

## 1.6.2 — Português
O ImperiumGuarda 1.6.2 traz um anticheat próprio e completo, escrito do zero, e deixa a punição sempre nas mãos da equipe: nada bane sozinho.

### O que tem de novo
- **Anticheat próprio** (substitui o HyAntiCheat): detecta velocidade, voo, pulo alto, deslocamento por pacote, ritmo de pacotes e pacote de inventário impossível (que é descartado). Vem desligado (`anticheat.ligado`).
- **Mais detecções:** cabeça em ângulo impossível, mira de robô, voar sem permissão, cliques rápidos demais, alcance de golpe e de bloco, correr sem fôlego e subir no ar sem pular.
- Robô parado e conexão muito lenta só avisam a equipe.
- **Comandos da equipe:** `/guarda anticheat` mostra o estado; `/guarda anticheat jogador|pps|replay|registro <nick>` e `/guarda anticheat modo silencioso|normal|detalhado`.
- Violações guardadas por 30 dias, sem IP.
- Recuo, HUD vazia e travar ações na tela de morte existem como opção e vêm desligados.
- **Alerta em vez de punição:** quando o anticheat (ou o console) pede expulsão ou ban, a equipe recebe um alerta no jogo e no canal da equipe do Discord (pelo ImperiumCore), com a sugestão do degrau da escada. Chave `punicao.automaticoSoAlerta`.
- **Servidor atrás de proxy:** chaves `rede.atrasDePonte` e `rede.ipsDaPonte`; punições e limites são sempre pela conta do jogador.
- **Para outros mods:** `Anticheat.isentar(uuid, ms, motivo)` para mods de dash ou recuo.
- Permissões novas: `imperiumguarda.anticheat.isento` e `imperiumguarda.anticheat.alertas`.

### Melhorias
- Isenções só pelo que o servidor sabe (montaria, voo liberado, planando, na água, escalando, teleporte e impulso do jogo): nada de falso alarme de voo montado ou de planador.
- "Na água" e "na escada" são lidos pelo servidor no bloco onde o jogador está, e o planador só conta com um planador de verdade na mão e descendo.
- Nada por IP, nenhuma conexão para fora e nada roda na entrada do jogador.
- O pedido do anticheat sempre vira alerta à equipe, seja qual for o config.
- Fora do jogo, o nick é conferido no serviço oficial de perfis; nick usado por duas contas é recusado e a confirmação mostra a conta.
- O ban da escada aplicado pela equipe guarda quem aplicou; o perdão exige a mesma autoridade (DONO > ADM > moderação do ImperiumEssentials).
- Se o ImperiumEssentials carregar depois, a regra de autoridade volta a valer sozinha em até 60 s, sem reiniciar.
- Todas as permissões aparecem no autocompletar do LuckPerms desde o início, inclusive as configuráveis.

### Correções
- Uma expulsão ou ban aplicado pela equipe logo depois de um alerta automático era engolido pelo agrupamento de 60 s; agora é aplicado.
- O ban da escada podia trocar o ban de um ADM, ou um ban mais rígido, por um mais curto; agora o ban existente fica.
- `/guarda perdoarban` (e o botão da tela) podia tirar ban aplicado por outra pessoa da equipe; agora exige a mesma autoridade, e perdoar a si mesmo ou alguém acima é recusado.
- Uma troca de ban que falhava no meio podia deixar o jogador sem ban; agora o ban anterior volta e, se nem isso der, a conta fica barrada na entrada e a equipe é avisada.
- O recuo do anticheat podia levar o jogador para antes de um teleporte ou para outro mundo; não acontece mais.
- Perdoar pela tela podia travar o mundo; não trava mais.
- Quem fingia planar subindo passava sem alerta; agora é apontado.
- A lista `rede.ipsDaPonte` vinha com um endereço de servidor preenchido; agora vem só com `127.0.0.1`.

### Por que mudou
Um anticheat escrito do zero, sem IP e sem conexão para fora, protege o servidor sem expor os jogadores e sem depender de outro mod.
Deixar a decisão de punir sempre com a equipe evita banir inocente por falso alarme.
As travas de autoridade impedem que alguém da equipe derrube o ban de quem está acima dele.

### Ao atualizar
- O anticheat vem desligado: ligue com `anticheat.ligado` no config.
- Se o servidor roda atrás de proxy, coloque os IPs do seu repasse em `rede.ipsDaPonte` (quem já tinha a lista salva não precisa fazer nada).
- Dê `imperiumguarda.anticheat.alertas` a quem deve receber os alertas e `imperiumguarda.anticheat.isento` a quem não deve ser verificado.

## 1.6.2 — English
ImperiumGuarda 1.6.2 brings its own complete anticheat, written from scratch, and always leaves punishment in staff hands: nothing bans on its own.

### What's new
- **Own anticheat** (replaces HyAntiCheat): detects speed, flight, high jump, packet movement, packet rate and impossible inventory packets (which are dropped). Off by default (`anticheat.ligado`).
- **More checks:** impossible head angle, bot aim, flying without permission, clicking too fast, hit and block reach, sprinting without stamina and rising in the air without jumping.
- An idle bot and a very slow connection only warn staff.
- **Staff commands:** `/guarda anticheat` shows the status; `/guarda anticheat jogador|pps|replay|registro <nick>` and `/guarda anticheat modo silencioso|normal|detalhado`.
- Violations kept for 30 days, without IP.
- Setback, empty HUD and locking actions on the death screen are available as options and come turned off.
- **Alert instead of punishment:** when the anticheat (or the console) asks for a kick or ban, staff get an alert in game and in the Discord staff channel (through ImperiumCore), with the suggested ladder step. Key `punicao.automaticoSoAlerta`.
- **Servers behind a proxy:** keys `rede.atrasDePonte` and `rede.ipsDaPonte`; punishments and limits are always by player account.
- **For other mods:** `Anticheat.isentar(uuid, ms, reason)` for dash or knockback mods.
- New permissions: `imperiumguarda.anticheat.isento` and `imperiumguarda.anticheat.alertas`.

### Improvements
- Exemptions come only from what the server knows (mount, allowed flight, gliding, in water, climbing, game teleport and boost): no false alarms for mounted flight or gliders.
- "In water" and "on a ladder" are read by the server from the block the player is in, and the glider only counts with a real glider in hand and going down.
- Nothing by IP, no outside connections and nothing runs when a player joins.
- An anticheat request always becomes a staff alert, whatever the config says.
- Outside the game, the nick is checked against the official profile service; a nick used by two accounts is refused and the confirmation shows the account.
- A ladder ban applied by staff remembers who applied it; pardoning it requires the same authority (ImperiumEssentials OWNER > ADMIN > moderation).
- If ImperiumEssentials loads later, the authority rule takes effect again on its own within 60 s, no restart needed.
- Every permission shows in the LuckPerms autocomplete from startup, including the configurable ones.

### Fixes
- A kick or ban applied by staff right after an automatic alert was swallowed by the 60 s grouping; now it is applied.
- A ladder ban could replace an admin's ban, or a stricter ban, with a shorter one; now the existing ban stays.
- `/guarda perdoarban` (and the screen button) could lift a ban applied by another staff member; now it requires the same authority, and pardoning yourself or someone above you is refused.
- A ban swap that failed halfway could leave the player unbanned; now the previous ban comes back and, if even that fails, the account is blocked at login and staff are notified.
- The anticheat setback could send a player back to before a teleport or to another world; this no longer happens.
- Pardoning from the screen could freeze the world; it no longer does.
- Players faking a glide while going up went unnoticed; now they are flagged.
- The `rede.ipsDaPonte` list shipped with a server address filled in; now it ships with only `127.0.0.1`.

### Why it changed
An anticheat written from scratch, with no IPs and no outside connections, protects the server without exposing players and without depending on another mod.
Always leaving the decision to punish with staff avoids banning innocent players over false alarms.
The authority locks stop a staff member from lifting the ban of someone above them.

### When updating
- The anticheat comes turned off: turn it on with `anticheat.ligado` in the config.
- If your server runs behind a proxy, put your relay's IPs in `rede.ipsDaPonte` (if you already had the list saved, nothing to do).
- Give `imperiumguarda.anticheat.alertas` to whoever should get alerts and `imperiumguarda.anticheat.isento` to whoever should not be checked.
