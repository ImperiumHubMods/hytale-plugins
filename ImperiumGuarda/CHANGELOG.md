# Changelog — ImperiumGuarda

## 1.6.2 — Português
- **Sem endereço de servidor no código:** a lista `rede.ipsDaPonte` agora vem só com `127.0.0.1`. Quem roda atrás de ponte/proxy põe os
  IPs do próprio repasse no `config.json` (quem já tinha a lista salva não precisa fazer nada).

## 1.6.1 — Português
- **Perdão com dono:** o ban da escada aplicado por alguém da equipe guarda quem aplicou (conta e nível); o perdão desse ban exige a
  mesma autoridade sobre quem aplicou — só o ban realmente automático sai livre. Perdoar a si mesmo ou alguém acima de você é recusado
  antes de mexer no histórico.
- **Essentials que carrega depois:** a regra de autoridade do Essentials volta a valer sozinha (reconfere a cada 60 s), sem reiniciar.
- **Ban que falhou na troca:** se o ban novo não entra e o anterior não volta, a conta fica barrada na entrada até a equipe resolver,
  e a equipe é avisada.

## 1.6.0 — Português
- **A Guarda não derruba mais ban de ADM:** o ban da escada nunca troca o ban de outra pessoa da equipe (o existente fica), e
  `/guarda perdoarban` (e o botão da tela) só tira ban de outro autor com a mesma autoridade do Essentials (DONO > ADM > moderação).
- **Nick certo:** fora do jogo, o nick é conferido no serviço oficial de perfis; nick usado por duas contas é recusado; a confirmação
  mostra a conta.
- **Nada bane sozinho, travado no código:** pedido do anticheat sempre vira alerta à equipe, seja qual for o config.
- **Mais seguro:** troca de ban que falha no meio devolve o ban anterior; o recuo do anticheat nunca volta para antes de um teleporte
  ou de outro mundo; o perdão pela tela não trava o mundo.

## 1.5.0 — Português
- **Anticheat completo (o resto do HyAntiCheat, escrito do zero):** cabeça em ângulo impossível, mira de robô, "voando" sem
  permissão, cliques rápidos demais, alcance de golpe e de bloco, correr sem fôlego, subir no ar sem pular; robô parado e
  conexão muito lenta só AVISAM a equipe. Nunca bane sozinho, nada por IP, isenções só pelo que o servidor sabe.
- **Para a equipe:** `/guarda anticheat jogador|pps|replay|registro <nick>` e `modo silencioso|normal|detalhado`; violações
  guardadas por 30 dias (sem IP). Recuo, HUD vazia e travar ações na tela de morte existem e vêm desligados.
- **Ban da escada:** nunca troca um ban mais rígido (ex.: o de um ADM) por um mais curto.

## 1.4.1 — Português
- **Anticheat mais rígido contra trapaça disfarçada:** "na água" e "na escada" agora vêm do bloco onde o jogador está (lido pelo
  servidor), e o planador só conta com um planador de verdade na mão e descendo — quem finge planar subindo é apontado. Quem plana de
  verdade continua sem nenhum alerta (teto de planeio `planadorVelocidadeMaxima`).

## 1.6.2 — English
- **No server address in the code:** `rede.ipsDaPonte` now ships with `127.0.0.1` only. Servers behind a bridge/proxy add their own
  relay IPs in `config.json` (an existing saved list keeps working as is).

## 1.6.1 — English
- **Pardon with an owner:** a ladder ban applied by a staff member records who applied it (account and level); pardoning it needs the
  same authority over that person — only a truly automatic ban is pardoned freely. Pardoning yourself or someone above you is refused
  before the history is touched.
- **Essentials loading later:** the Essentials authority rule comes back on its own (rechecked every 60 s), no restart needed.
- **Failed ban swap:** if the new ban does not apply and the old one does not come back, the account is blocked from joining until staff
  sorts it out, and staff is warned.

## 1.6.0 — English
- **The Guard no longer removes an admin's ban:** the ladder ban never replaces another staff member's ban (the existing one stays),
  and `/guarda perdoarban` (and the screen button) only lifts another author's ban with the same authority as Essentials (OWNER >
  ADMIN > moderation).
- **Right nick:** outside the game, the nick is checked against the official profile service; a nick used by two accounts is refused;
  the confirmation shows the account.
- **Nothing bans on its own, locked in code:** anticheat requests always become a staff alert, whatever the config says.
- **Safer:** a ban swap that fails halfway restores the previous ban; the anticheat setback never goes back to before a teleport or to
  another world; forgiving from the screen no longer stalls the world.

## 1.5.0 — English
- **Full anticheat (the rest of HyAntiCheat, written from scratch):** impossible head angle, bot aim, "flying" without permission,
  clicks too fast, hit and block reach, sprinting without stamina, rising mid-air without a jump; idle bots and very slow
  connections only ALERT staff. Never bans on its own, nothing by IP, exemptions only from what the server knows.
- **For staff:** `/guarda anticheat jogador|pps|replay|registro <nick>` and `modo silencioso|normal|detalhado`; violations kept for
  30 days (no IP). Setback, empty HUD and death-screen lock exist and come off.
- **Ladder ban:** never replaces a stricter ban (e.g. an admin's) with a shorter one.

## 1.4.1 — English
- **Stricter anticheat against disguised cheats:** "in water" and "on a ladder" now come from the block the player is in (read by the
  server), and the glider only counts with a real glider in hand while descending — faking a glide while climbing is flagged. Real gliding
  still raises no alerts (glide cap `planadorVelocidadeMaxima`).

## 1.4.0 — Português
- **Anticheat nosso** (substitui o HyAntiCheat, escrito do zero): velocidade, voo, pulo alto, deslocamento por pacote, ritmo de pacotes
  e pacote de inventário impossível (descartado). Nasce **desligado** (`anticheat.ligado`). Isenções só pelo estado do **servidor**
  (montaria real, voo liberado, planando, na água, escalando, teleporte e impulso nativos) — nenhum falso positivo de voo montado ou
  planador; "no chão" é o bloco sob o jogador lido pelo servidor. Nada por IP e nenhuma chamada para fora. Toda violação vira
  **pedido automático** à escada (= alerta à equipe); ban só por decisão humana. Nada roda na entrada do jogador. `/guarda anticheat`
  mostra o estado; API `Anticheat.isentar(uuid, ms, motivo)` para mods de dash/recuo.
- **Correção:** a expulsão ou o ban que a **equipe** aplica logo depois de um alerta automático não é mais engolido pelo agrupamento
  de 60 s (o agrupamento vale só para pedido automático).
- Permissões novas: `imperiumguarda.anticheat.isento` e `imperiumguarda.anticheat.alertas`.

## 1.4.0 — English
- **Our own anticheat** (replaces HyAntiCheat, written from scratch): speed, flight, high jump, per-packet movement, packet rhythm and
  impossible inventory packets (dropped). Ships **off** (`anticheat.ligado`). Exemptions only from the **server** state (real mount,
  allowed flight, gliding, in water, climbing, native teleport and impulse) — no false positive for mounted flight or gliders; "on the
  ground" is the block under the player read by the server. Nothing by IP and no outbound calls. Every violation becomes an
  **automatic request** to the ladder (= staff alert); bans only by human decision. Nothing runs on player join. `/guarda anticheat`
  shows the state; API `Anticheat.isentar(uuid, ms, reason)` for dash/recoil mods.
- **Fix:** a kick or ban applied by **staff** right after an automatic alert is no longer swallowed by the 60 s grouping (grouping
  only applies to automatic requests).
- New permissions: `imperiumguarda.anticheat.isento` and `imperiumguarda.anticheat.alertas`.

## 1.3.0 — Português
- **Pedido automático nunca pune sozinho:** quando o anticheat (ou o console) pede expulsão ou ban, a Guarda manda um **alerta** à
  equipe — no jogo e no canal da equipe do Discord, pelo ImperiumCore — com a sugestão do degrau da escada. Nada é aplicado; quem
  decide é a equipe. O aviso ao jogador continua automático. Chave `punicao.automaticoSoAlerta` (padrão `true`; `false` = escada
  automática antiga). Pedido feito por alguém da equipe continua aplicando.
- **Nada por IP atrás de ponte/proxy:** chave nova `rede.atrasDePonte` (padrão `true`) e `rede.ipsDaPonte`. Atrás de ponte todo jogador
  chega com o mesmo IP; punição e limite são sempre pela conta.
- Todas as permissões aparecem no autocompletar do LuckPerms desde o boot (inclusive as configuráveis).

## 1.3.0 — English
- **Automatic requests never punish on their own:** when the anticheat (or the console) asks for a kick or ban, Guarda sends an
  **alert** to the staff — in game and in the staff Discord channel, through ImperiumCore — with the suggested ladder step. Nothing is
  applied; the staff decides. The player warning stays automatic. Key `punicao.automaticoSoAlerta` (default `true`; `false` = old
  automatic ladder). Requests made by staff still apply.
- **Nothing by IP behind a bridge/proxy:** new keys `rede.atrasDePonte` (default `true`) and `rede.ipsDaPonte`. Behind a bridge every
  player arrives with the same IP; punishment and limits are always by account.
- Every permission shows in LuckPerms autocomplete from boot (including configurable ones).

## 1.2.2 — Português
- Todas as opções do `config.json` editáveis dentro do jogo pelo painel de configurações do ImperiumCore 1.4+.
- Permissões do plugin no catálogo `/permissoes` e no LuckPerms (`/lp tree imperiumguarda`).
- Nenhuma outra mudança de comportamento.
- **1.2.2:** moeda do ImperiumCore 1.4.4; status do ADM e descrição das áreas sem voo nos dois idiomas; de fábrica só a área `masmorras` e motivo/rodapé de ban neutros.

## 1.2.2 — English
- Every `config.json` option editable in game from the ImperiumCore 1.4+ settings panel.
- Plugin permissions in the `/permissoes` catalogue and in LuckPerms (`/lp tree imperiumguarda`).
- No other behaviour change.
- **1.2.2:** ImperiumCore 1.4.4 currency; admin status and no-fly zone descriptions in both languages; factory default only the `masmorras` zone and neutral ban reason/footer.

### Versões anteriores / Previous versions
- 1.2.0 — auditoria central, modo seguro, log técnico e aba Saúde / central audit, safe mode, technical log and Health tab.
- 1.1.0 — tela da equipe e hierarquia no punir / staff screen and punish hierarchy.
- 1.0.x — escada de punições, áreas sem voo, marca de combate, espelho no banco / punishment ladder, no-fly zones, combat tag, database mirror.
