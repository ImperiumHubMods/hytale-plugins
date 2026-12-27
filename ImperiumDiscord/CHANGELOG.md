# Changelog — ImperiumDiscord

## 1.3.3 — Português
- Voto pelo site de um jogador desconhecido sai **sem o nome** enquanto houver algum jogador invisível que o robô ainda não conhece pelo
  nick (um administrador invisível que não entra desde antes da atualização). Na partida, os invisíveis com conta vinculada já ficam
  conhecidos. Erro ao conferir quem votou = nenhum aviso.
- Alertas da equipe: limite também por alerta (3 por minuto do mesmo alerta, além dos 20 no total). Um jogador disparando o anticheat em
  laço não cala mais o alerta de outro jogador.
- Com o chat do Reino desligado no ImperiumEssentials, o log avisa que o chat do jogo não está indo ao Discord.
- Nada de disco na thread do jogo: o registro de invisíveis grava a cada 30 s, e o config do ImperiumCore é relido a cada minuto
  pelo agendador.
- Erro de classe do Live ao criar o módulo não derruba mais o Discord em nenhum caso.

## 1.3.3 — English
- A website vote from an unknown player is announced **without the name** while any vanished player is still unknown to the bot by
  nick (an admin who has been vanished since before the update and has not joined). On start, vanished players with a linked account
  are already known. An error while checking the voter = no notice.
- Staff alerts: a per-alert limit too (3 per minute of the same alert, on top of 20 in total). A player triggering the anticheat in a
  loop no longer silences another player's alert.
- With the Kingdom chat turned off in ImperiumEssentials, the log says game chat is not going to Discord.
- No disk work on the game thread: the vanished-player list is saved every 30 s, and the ImperiumCore config is re-read every minute
  by the scheduler.
- A Live class error while creating the module no longer brings Discord down in any case.

## 1.3.2 — Português
- Jogador invisível também fica fora dos avisos de morte, subida de rank e voto: quem morre invisível não gera aviso; quem mata
  invisível não aparece (o aviso sai como morte comum); a subida de rank de um invisível não é anunciada, mas os cargos do Discord
  continuam sincronizando; o voto de um invisível (online ou offline) não é anunciado.
- Mensagem cancelada nunca vai ao Discord: o chat de clã e de grupo, o /mute e qualquer plugin que barre a mensagem. A opção
  `chat.aceitarCanceladoPeloEssentials` ficou sem efeito.
- Exige ImperiumCore 1.5.5+.

## 1.3.2 — English
- Vanished players are also left out of death, rank-up and vote notices: a vanished player's death has no notice; a vanished killer is
  not named (the notice is a plain death); a vanished player's rank-up is not announced, but Discord roles keep syncing; a vanished
  player's vote (online or offline) is not announced.
- A cancelled message never goes to Discord: clan and party chat, /mute and any plugin that blocks the message. The
  `chat.aceitarCanceladoPeloEssentials` option no longer has any effect.
- Requires ImperiumCore 1.5.5+.

## 1.3.1 — Português
- Só o chat GERAL vai ao Discord, decidido pelo canal que o ImperiumEssentials marca em cada mensagem (Geral, Comércio, Local, Equipe).
  O Comércio não vaza mais, e o /ignore de um jogador não cala mais o outro no Discord. Sem o ImperiumEssentials 1.6.0+, o chat do jogo
  não vai ao Discord (falha fechada).
- Jogador invisível não aparece nos avisos de chefe, masmorra e conquista. Masmorra concluída em grupo vira um aviso só, com os nomes.
- IP nunca vai ao Discord: as cores saem antes de procurar ("&c189.12.34.56" vazava) e o IP digitado no chat Geral também é escondido.
- Limite de frequência: no máximo 5 avisos públicos (API) e 20 alertas por minuto; o excesso é contado e anunciado no próximo.
  Um plugin com defeito não enche mais a fila e não cala o chat.
- O canal de alertas acompanha o webhook do ImperiumCore sem `/discordadm recarregar` (vale em até 1 minuto).
- Live 1.1.1: com o módulo desligado ou com erro, o `/live` responde "módulo desligado" em vez de rodar pela metade; o jar antigo é
  conferido antes do setup (nunca dois /live); erro ao criar o módulo não derruba o Discord.

## 1.3.1 — English
- Only GENERAL chat goes to Discord, decided by the channel ImperiumEssentials marks on each message (General, Trade, Local, Staff).
  Trade chat no longer leaks, and one player's /ignore no longer silences another on Discord. Without ImperiumEssentials 1.6.0+, game
  chat does not go to Discord (fails closed).
- Vanished players are left out of boss, dungeon and achievement notices. A dungeon cleared by a group becomes a single notice with the names.
- No IP ever reaches Discord: colors are removed before searching ("&c189.12.34.56" leaked) and an IP typed in General chat is hidden too.
- Rate limit: at most 5 public notices (API) and 20 alerts per minute; the excess is counted and announced with the next one.
- The alert channel follows the ImperiumCore webhook without `/discordadm recarregar` (takes effect within 1 minute).
- Live 1.1.1: with the module off or broken, `/live` answers "module off" instead of half-running; the old jar is checked before setup
  (never two /live); an error creating the module does not take Discord down.

## 1.3.0 — Português
- O Live virou módulo deste jar (um jar a menos). Pasta, comandos, permissões e textos do Live não mudam; `modulos.live.ligado` liga ou
  desliga. Com o jar antigo do Live instalado, o módulo fica desligado até você tirar o jar antigo (nunca dois /live).
- Só o chat geral vai ao Discord: chat de grupo, clã, equipe ou comércio nunca sai do jogo.
- Canal de alertas da equipe (`canais.alertas`): Moderação, anticheat, sentinela de permissões e tradução desligada. Só aviso, nunca ban,
  sem IP. Se o ImperiumCore já manda os alertas pelo webhook, este canal fica quieto (sem alerta em dobro).
- Avisos de chefe e masmorra pelos eventos do ImperiumCore, com o mundo onde foi; o mesmo evento repetido em 10 s vira um aviso só.
- Rede caindo: depois de 6 falhas seguidas a espera vai de 60 s até 15 min, e o log só avisa na 1ª, na 7ª e a cada 10.
- Invisível lido do ImperiumCore. Todas as permissões aparecem no autocompletar do LuckPerms desde o boot.
- API pública `AvisosDiscord.publico(tipo, texto)` para outros plugins mandarem um aviso público (ex.: Fenda do Reino).
- Exige ImperiumCore 1.5.2+.

## 1.3.0 — English
- Live is now a module of this jar (one jar less). Live folder, commands, permissions and texts unchanged; `modulos.live.ligado` turns it
  on or off. With the old Live jar installed, the module stays off until you remove the old jar (never two /live).
- Only the general chat goes to Discord: party, clan, staff or trade chat never leaves the game.
- Staff alert channel (`canais.alertas`): moderation, anticheat, permission watcher and translation turned off. Notice only, never a ban,
  no IP. If ImperiumCore already sends alerts through its webhook, this channel stays quiet (no double alert).
- Boss and dungeon announcements from ImperiumCore events, with the world; the same event repeated within 10 s becomes one notice.
- Network down: after 6 failures in a row the wait goes from 60 s up to 15 min, and the log only warns on the 1st, the 7th and every 10.
- Vanish read from ImperiumCore. All permissions show in the LuckPerms autocomplete from boot.
- Public API `AvisosDiscord.publico(type, text)` for other plugins to send a public notice (e.g. Realm Rift).
- Requires ImperiumCore 1.5.2+.

## 1.2.3 — Português
- Primeira versão pública.
- Chat jogo ↔ Discord por robô próprio, com bloqueio de silenciados/banidos e menções neutralizadas.
- Avisos de entrada, saída, morte, servidor ligado/desligado e conquistas (rank, votos, chefes, masmorras); contador de online.
- Canal de console com log filtrado (senhas e IPs escondidos) e comandos só para cargos/usuários permitidos.
- Vínculo de conta por código de uso único com confirmação no jogo; cargos do rank e apelido = nick.
- Telas Minha conta e Admin; entrada opcional no Menu do Reino do ImperiumEssentials.
- Auditoria central (sem gravar textos nem códigos); presente de vínculo nunca em dobro; modo seguro e log técnico.
- Todas as opções do config editáveis dentro do jogo com o ImperiumCore 1.4+; textos e valores padrão neutros; pt-BR e en-US; banco de
  dados opcional.
- **1.2.3:** status do ADM (motivo do robô desligado) e exemplos do `/discordadm testar` nos dois idiomas.

## 1.2.3 — English
- First public release.
- Game ↔ Discord chat through your own bot, with muted/banned blocking and neutralized mentions.
- Join, leave, death, server start/stop and achievement notices (rank, votes, bosses, dungeons); online counter.
- Console channel with filtered log (passwords and IPs hidden) and commands only for allowed roles/users.
- Single-use code account linking with in-game confirmation; rank roles and nickname = in-game name.
- My account and Admin screens; optional ImperiumEssentials Realm Menu entry.
- Central audit (never storing texts or codes); link gift never given twice; safe mode and technical log.
- Every config option editable in game with ImperiumCore 1.4+; neutral default texts and values; pt-BR and en-US; optional database.
- **1.2.3:** admin status (reason the bot is off) and `/discordadm testar` samples in both languages.

### Versões anteriores / Previous versions
- 1.2.1 — painel de configurações do ImperiumCore 1.4+ / ImperiumCore 1.4+ settings panel.
- 1.2.0 — auditoria central e presente por operação única / central audit and single-use gift operation.
- 1.1.0 — telas e Menu do Reino / screens and Realm Menu.
- 1.0.2–1.0.6 — revisão de segurança e espelho opcional no banco / security review and optional database mirror.
- 1.0.1 — vínculo seguro por código / secure code linking.
- 1.0.0 — primeira versão / first version.
