# Changelog — ImperiumClas

## 1.6.2 — Português
- Guerra: quem fica parado no terreno de um TERCEIRO clã (PvP desligado lá) não acerta inimigo nem é acertado — o terreno vale onde está a
  vítima E onde está o atacante, como a região.
- Proteção fechada (arquivo com erro): o dano é cancelado só nos terrenos e regiões da cópia de leitura (o arquivo ou o `.bak`); fora
  deles masmorra, chefe, Invasão, arenas e minijogos seguem normais. Sem nenhuma cópia legível, continua fechado em todo lugar.
- Soltar e agarrar itens também obedecem às Regiões no estado fechado (pela cópia de leitura).
- Túmulo com nome em camelCase (ex.: `OldGraveChest`) reconhecido também na hora de classificar baú/porta.
- O modelo "fechado" do menu do terreno não reabre mais a entrada; a regra por jogador agora vale para o dano em criatura domada.

## 1.6.2 — English
- War: someone standing in a THIRD clan's land (PvP off there) can neither hit an enemy nor be hit — land counts at the victim AND at
  the attacker, like regions.
- Closed protection (file in error): damage is cancelled only inside the land and regions of the read-only copy (the file or `.bak`);
  outside them dungeons, bosses, Invasion, arenas and minigames work normally. With no readable copy at all it stays closed everywhere.
- Dropping and grabbing items also follow Regions in the closed state (from the read-only copy).
- Graves with camelCase names (e.g. `OldGraveChest`) are also recognised when classifying chests/doors.
- The "closed" land preset no longer reopens entry; per-player rules now apply to tamed-creature damage.

## 1.6.1 — Português
- Guerra: o golpe barrado por região com PvP proibido continua barrado — a região vale onde está a vítima E onde está o atacante (quem
  fica no spawn não acerta ninguém nem é acertado). Proteção fechada nunca é desfeita pela guerra.
- Falha fechada completa: com o terreno ou as Regiões com erro (arquivo ilegível ou `ligado: "nao"` sem o mod antigo), PvP, queda,
  dano de monstro e dano em domado ficam cancelados em todo lugar, e a guarda de entrada segue por uma cópia só de leitura dos dados
  (estranho em terreno que consta do arquivo é barrado).
- Abandono: `nucleo.json` gravado antes da 1.6.0 (sem a última passada) recomeça o relógio de TODOS os clãs — nenhum clã apagado por
  dado antigo.
- Menu do terreno: PvP, fogo amigo, entrada e `tamed_damage` agora aparecem e mudam pelo menu e por `/clas bandeira`, com cadeado
  `imperiumclas.terreno.bandeira.<id>`; a entrada vale ligada quando nunca foi gravada, e um modelo pronto não a fecha.
- Membro temporário vencido não conta para aliança (terreno, dano em domado e API do Terreno).
- Túmulo reconhecido também por camelCase, dígitos e prefixo/sufixo (tombstone, graves, gravestone); cascalho e "engraved" não.
- Chat de clã/grupo fechado sem o filtro do Core; teto de 6 tentativas de senha de grupo a cada 6 s por jogador; a região global com
  proteção conta no fechamento com `ligado: "nao"`; a sobrecarga interna de `ApiTerreno.tirarAcesso` deixou de ser pública.

## 1.6.1 — English
- War: a hit blocked by a region with PvP denied stays blocked — the region counts at the victim AND at the attacker (someone standing in
  spawn can neither hit nor be hit). Closed protection is never undone by the war.
- Full fail-closed: with land or Regions in error (unreadable file or `ligado: "nao"` without the old mod), PvP, fall, mob and tamed
  damage are cancelled everywhere, and the entry guard uses a read-only copy of the data (strangers in land listed in the file are kept out).
- Abandonment: a `nucleo.json` written before 1.6.0 (no last pass) restarts EVERY clan clock — no clan is removed because of old data.
- Land menu: PvP, friendly fire, entry and `tamed_damage` now show up and can be changed in the menu and with `/clas bandeira`, locked by
  `imperiumclas.terreno.bandeira.<id>`; entry counts as on when never saved, and presets never close it.
- Expired temporary members no longer count for alliances (land, tamed damage and the Terreno API).
- Graves also recognised by camelCase, digits and prefix/suffix (tombstone, graves, gravestone); gravel and "engraved" are not.
- Clan/party chat closed without the Core filter; party password capped at 6 attempts per 6 s per player; the global region with
  protection counts for the `ligado: "nao"` fail-closed check; the internal `ApiTerreno.tirarAcesso` overload is no longer public.

## 1.6.0 — Português
- Proteção das bandeiras com EFEITO de verdade (antes eram só migradas): PvP (conferido onde está a vítima e onde está o atacante; flecha
  conta pelo atirador), dano de queda e dano de monstro nas Regiões; PvP, fogo amigo, criatura domada (`tamed_damage`, pelo papel
  `Tamed_`) e entrada (ex-`allow_entry`, com volta ao último ponto seguro e chegada por teleporte barrada) no terreno; soltar e agarrar
  item nas Regiões. Padrão do terreno igual ao SimpleClaims: PvP e fogo amigo desligados, entrada livre. O "pvp = negar" de região a
  guerra nunca libera.
- Bandeiras que o Hytale não deixa controlar (pegar item andando, estamina, grama, cogumelo, partículas) não são mais oferecidas nem
  aceitas, e o migrador do WorldProtect avisa no relatório em vez de importar como se valessem.
- Abandono: conta só o tempo com o servidor ligado (servidor parado ou relógio que salta não apagam clã), nunca desfaz na primeira passada
  depois de ligar e no máximo 3 clãs por passada.
- Túmulo nunca é baú: estranho não abre (nem com "Abrir baús"); membro só com "túmulo aberto pelo clã"; aliado só com a opção do líder.
- Senha do grupo calculada fora da trava do núcleo e `/grupo senha` com espera de 5 s.
- Limite de chunks pela permissão do DONO do clã (`imperiumclas.terreno.<n>` até 100 000 — ImperiumCore 1.5.6; acima de 1000 só números
  redondos, ex.: 12000) e `.ilimitado` lido; limites de região pela tabela.
- `ligado: "nao"` sem o mod antigo e com terreno/região gravados = proteção fechada com erro alto (nunca sem proteção).
- Membro temporário vencido perde o acesso na hora; dono temporário ou por grupo de região não muda a região; migração do SimpleClaims
  repetível sem devolver aliança/chunk desfeitos; migração do PartyPro nunca pela metade; API do terreno só para o ImperiumTerreno.
- Tela do grupo não mostra invisível como online; fechar o mapa não burla a espera de 2,5 s; guerra ilegível bloqueia só a guerra.
- Exige ImperiumCore 1.5.6+.

## 1.6.0 — English
- Flags now really APPLY (before they were only imported): PvP (checked where the victim and the attacker stand; arrows count for the
  shooter), fall damage and mob damage in Regions; PvP, friendly fire, tamed creatures (`tamed_damage`, by the `Tamed_` role) and entry
  (former `allow_entry`, pushed back to the last safe spot, teleport arrival refused) on land claims; item drop and grab in Regions. Land
  defaults match SimpleClaims: PvP and friendly fire off, entry open. A region's "pvp = deny" is never lifted by a war.
- Flags Hytale does not let us control (walking item pickup, stamina, grass, mushroom, particles) are no longer offered or accepted;
  the WorldProtect importer reports them instead of importing them as if they worked.
- Abandonment counts only server-up time (downtime or clock jumps never delete clans), never disbands on the first pass after start and at
  most 3 clans per pass.
- Graves are never chests: strangers cannot open them (not even with "Open chests"); members only with the leader option; allies only with
  the ally option.
- Party password hashing runs outside the core lock and `/grupo senha` has a 5 s cooldown.
- Chunk limit from the clan OWNER's permission (`imperiumclas.terreno.<n>` up to 100,000 — ImperiumCore 1.5.6; above 1000 only round
  numbers, e.g. 12000) and `.ilimitado` honoured; region limits from the permission table.
- `ligado: "nao"` without the old mod and with stored land/regions = fail-closed protection with a loud error.
- Expired temporary members lose access immediately; temporary or group region owners cannot change the region; SimpleClaims import is
  repeatable without restoring undone alliances/chunks; PartyPro import never half-applies; land API only for ImperiumTerreno.
- Party screen hides vanished members; closing the map does not bypass the 2.5 s wait; a broken war file blocks only the war.
- Requires ImperiumCore 1.5.6+.

## 1.5.0 — Português
- Telas no jogo: `/clas` (ou `/clas menu`) abre "Meu terreno" com 7 abas — Visitantes, Membros/Cargos, Jogador, Baús, Itens, Criaturas,
  Ambiente — com cadeado e motivo, modelos prontos, copiar (equipe) e desfazer; `/clas mapa` abre o mapa de quadradinhos clicável
  (esquerdo protege, direito libera; cada clique conferido no servidor contra a grade mostrada).
- `/grupo` abre a tela do grupo: convidar, navegador de grupos abertos, expulsar/passar liderança/desfazer com confirmação, tamanho,
  público, PvP do grupo (o líder liga/desliga; flecha conta pelo atirador), HUD (vida e distância, estilos normal/compacto/campo, lado,
  só online — envia só quando muda), ping no mapa e na bússola (30 s, 1.000 blocos, espera 5 s), estatísticas, 10 marcos e ranking.
- Mapa e bússola: membros do grupo e do clã (nunca estranho; invisível só para quem pode ver), pings e regiões marcadas "visível no mapa".
- `/regiao` abre a tela das Regiões (bandeiras com permitir/negar/herdar); `/rg varinha`: bater = ponto 1, usar = ponto 2 (sem item).
- Clã desfeito quando o dono fica 90 dias sem entrar (aviso 7 dias antes; desligável); membro temporário (`/clas temporario`, `/clas efetivar`).
- XP do grupo com o RPGLeveling: XP de abate dividido igual × bônus pelo tamanho (até +100%), só para quem está perto; nunca mais do que sozinho.
- Chat de clã/grupo passa pelo `Texto.filtrarChat(UUID, String)` do ImperiumCore 1.5.5 (antispam por conta); assinatura incompatível = não entrega.
- Migrador do JSON antigo do SimpleClaims (`/clas migrar simpleclaimsjson simular|aplicar`); mensagens dos comandos em en-US.

## 1.5.0 — English
- In-game screens: `/clas` opens "My land" with 7 tabs (Visitors, Members/Roles, Player, Chests, Items, Creatures, Environment) with
  locks and reasons, presets, copy (staff) and undo; `/clas mapa` opens the clickable chunk map (left claims, right releases).
- `/grupo` opens the party screen: invite, browser, kick/transfer/disband with confirmation, size, public, party PvP, HUD (health and
  distance, sent only on change), ping on map and compass (30 s), stats, 10 milestones and ranking.
- Map and compass show party and clan members, pings and regions flagged "shown on map".
- `/regiao` opens the Regions screen; `/rg varinha`: hit = point 1, use = point 2 (no item).
- Clan disbanded after 90 days without the owner logging in (warning 7 days before); temporary clan members.
- Party XP through RPGLeveling: kill XP split evenly × size bonus (up to +100%), nearby members only.
- Clan/party chat goes through ImperiumCore 1.5.5 `Texto.filtrarChat(UUID, String)`; incompatible signature = not delivered.
- Old SimpleClaims JSON importer; command messages in en-US.

## 1.4.0 — Português
- Sistema único de clã, terreno, grupo e **Regiões** (ex-WorldProtect): `/clas`, `/grupo` e `/regiao` (`/rg`, com versão de console).
- Aliança entre clãs só vale com os dois lados (pedido + aceite); o acesso de aliado ao terreno é decidido pelo clã dono.
- Cargos: tirar todos = nenhum (não volta ao padrão); dados da 1.3.0 convertidos pela versão.
- Proteção: colher/mover pedem quebrar, girar pede colocar, ação desconhecida pede construir E quebrar (nunca liberada a visitante);
  mundo protegido vale antes do dono do chunk e não aceita terreno; terreno não entra em região alheia; erro ao carregar = proteção
  FECHADA (nunca aberta); máquina do clã pode no próprio terreno, sem responsável continua negado (ImperiumCore 1.5.3).
- Menu do terreno por abas com cadeado e motivo (`imperiumclas.terreno.bandeira.<id>`), modelos (fechado, loja aberta, fazenda), regra
  por jogador, copiar e desfazer conferido; "sem monstros" impede o nascimento natural.
- Mapa de quadradinhos no servidor: grade por jogador, clique conferido contra a grade, 2,5 s entre aberturas, lado configurável.
- Regiões: 23 bandeiras, herança, prioridade, global por mundo, donos/membros por jogador e grupo, temporários com diário, entrada e
  saída com retorno a ponto seguro (1×/s), comando de entrada só da lista branca e como o jogador, sem internet.
- Migradores: SimpleClaims (10 tabelas; driver do próprio SimpleClaims, só durante a migração; sem driver = recusa clara), WorldProtect
  (`regions.db` texto, formatos 6–9; comando de console nunca vira comando), PartyPro. Prévia antes, nada parcial, originais só lidos.
- Chat privado de clã e de grupo (nunca vai ao Discord). Senha do grupo com contador por jogador e grupo + teto por grupo.
- A guerra lê o núcleo próprio quando ele está ligado. Exige ImperiumCore 1.5.3.

## 1.4.0 — English
- Single clan, land, party and **Regions** (ex-WorldProtect) system: `/clas`, `/grupo` and `/regiao` (`/rg`, with a console version).
- Clan alliances only count when both sides agree (request + accept); ally access to land is decided by the owning clan.
- Roles: removing all = none (no fallback to default); 1.3.0 data converted by version.
- Protection: harvest/move need break, rotate needs place, unknown actions need place AND break (never opened to visitors); protected
  worlds apply before the chunk owner and refuse land; land never inside someone else's region; load error = protection CLOSED (never
  open); the clan's machine works on its own land, unknown source stays denied (ImperiumCore 1.5.3).
- Land menu with tabs, locks with a reason (`imperiumclas.terreno.bandeira.<id>`), presets, per-player rules, copy and checked undo;
  "no monsters" blocks natural spawns.
- Server-side chunk map: per-player grid, clicks checked against it, 2.5 s between openings, configurable size.
- Regions: 23 flags, inheritance, priority, per-world global, owners/members by player and group, temporary members with a journal,
  entry/exit with return to a safe spot (1×/s), entry command only from the allow list and run as the player, no internet calls.
- Importers: SimpleClaims (10 tables; SimpleClaims' own driver, only during the import; no driver = clear refusal), WorldProtect (text
  `regions.db`, formats 6–9; console commands never become commands), PartyPro. Preview first, nothing partial, originals only read.
- Private clan and party chat (never sent to Discord). Party password attempts counted per player and party + a per-party cap.
- Wars read the own core when it is on. Requires ImperiumCore 1.5.3.

## 1.3.0 — Português
- Núcleo próprio de clã, terreno e grupo (início da fusão do SimpleClaims e do PartyPro): clãs com os 13 cargos por membro, aliados,
  convite (vale o mais recente), saída com posse ao 1º membro, terreno por chunk com limite por permissão e faixa obrigatória entre
  terrenos de clãs diferentes, grupo temporário com tamanho por permissão, convite de 60 s e senha guardada só como resumo (5 erradas →
  espera). Proteção e vínculo próprios para o ImperiumCore.
- Liga sozinho só quando o SimpleClaims NÃO está instalado (modo `auto` em `nucleo-config.json`); com o SimpleClaims tudo continua igual.
- XP do grupo dividido igual com bônus pelo tamanho (até +100% com 10 ou mais; tabela configurável).
- Migrador do PartyPro (`party_storage.json`): prévia e aplicar; senha nunca importada; grupos "(PP)" ignorados.
- Todas as permissões aparecem no autocompletar do LuckPerms desde o boot (novas: `criar`, `mapa`, `grupo.<1-10>`, `terreno.<n>`).

## 1.3.0 — English
- Own clan, land and party core (start of the SimpleClaims and PartyPro merge): clans with the 13 per-member roles, allies, invites (the
  latest one counts), leaving passes ownership to the 1st member, chunk land with a permission-based limit and a mandatory gap between
  different clans' land, temporary party with permission-based size, 60 s invites and a password stored only as a hash (5 wrong →
  wait). Own protection and link providers for ImperiumCore.
- Turns on by itself only when SimpleClaims is NOT installed (`auto` mode in `nucleo-config.json`); with SimpleClaims nothing changes.
- Party XP split evenly with a size bonus (up to +100% with 10 or more; configurable table).
- PartyPro importer (`party_storage.json`): preview and apply; passwords never imported; "(PP)" parties skipped.
- All permissions show in LuckPerms autocomplete from boot (new: `criar`, `mapa`, `grupo.<1-10>`, `terreno.<n>`).

## 1.2.4 — Português
- Primeira versão pública.
- Guerra de Clãs sobre os clãs do SimpleClaims: declarar (com custo), aceitar, cancelar, trégua, paz e rendição, com regras de
  equilíbrio entre os clãs.
- Janelas de horário: PvP liberado só entre os clãs em guerra, inclusive nos terrenos deles, sem quebra de blocos; zonas sem guerra.
- Pontos por abate, primeiro sangue, sequência e captura do estandarte, com anti-farm.
- Prêmios com teto, devolução do custo ao vencedor, prestígio, 10 níveis de clã, ranking e tag no chat.
- Nada pago em dobro: prêmios e devolução por operação única, com auditoria central do ImperiumCore e modo seguro.
- Painel do clã e painel da equipe; entrada opcional no Menu do Reino do ImperiumEssentials.
- Todas as opções do config editáveis dentro do jogo com o ImperiumCore 1.4+; textos em pt-BR e en-US; banco de dados opcional
  (`banco.ligado`, desligado de fábrica).
- **1.2.4:** moeda do servidor pelo ImperiumCore 1.4.4 (sem "R$" fixo); `zonasSemGuerra` vazia de fábrica; `/guerraadm status` e `recarregar` no idioma de quem lê.

## 1.2.4 — English
- First public release.
- Clan Wars on top of SimpleClaims clans: declare (with a cost), accept, cancel, truce, peace and surrender, with balance rules between
  clans.
- Time windows: PvP enabled only between clans at war, including in their claims, without block breaking; war-free zones.
- Points for kills, first blood, streaks and banner capture, with anti-farm.
- Capped rewards, cost refund to the winner, prestige, 10 clan levels, ranking and chat tag.
- Nothing paid twice: rewards and refund as single-use operations, with ImperiumCore central audit and safe mode.
- Clan panel and staff panel; optional ImperiumEssentials Realm Menu entry.
- Every config option editable in game with ImperiumCore 1.4+; pt-BR and en-US texts; optional database (`banco.ligado`, off by default).
- **1.2.4:** server currency through ImperiumCore 1.4.4 (no fixed "R$"); `zonasSemGuerra` empty by default; `/guerraadm status` and `recarregar` in the reader's language.

### Versões anteriores / Previous versions
- 1.2.1 — painel de configurações do ImperiumCore 1.4+ / ImperiumCore 1.4+ settings panel.
- 1.2.0 — auditoria central e prêmios por operação única / central audit and single-use reward operations.
- 1.1.0 — telas e Menu do Reino / screens and Realm Menu.
- 1.0.2 — cópia opcional no banco / optional database copy.
- 1.0.1 — revisão de segurança / security review.
- 1.0.0 — primeira versão / first version.
