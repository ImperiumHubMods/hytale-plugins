# Novidades — ImperiumDiscord

## 1.3.3 — Português
O ImperiumDiscord 1.3.3 passa a trazer o Live dentro dele, ganha um canal de alertas para a equipe e protege muito mais a privacidade dos jogadores: nada de IP, chat privado ou jogador invisível vazando no Discord.

### O que tem de novo
- **Live dentro do Discord:** agora o ImperiumDiscord traz dentro dele o que antes era o ImperiumLive; quem usava o ImperiumLive separado pode removê-lo. Pasta, comandos, permissões e textos do Live não mudam; `modulos.live.ligado` liga ou desliga.
- **Canal de alertas da equipe (`canais.alertas`):** moderação, anticheat, sentinela de permissões e tradução desligada. Só aviso, nunca ban, sem IP.
- **Avisos de chefe e masmorra** pelos eventos do ImperiumCore, mostrando o mundo onde aconteceu.
- Masmorra concluída em grupo vira um aviso só, com os nomes de todos.
- **Para outros plugins:** `AvisosDiscord.publico(tipo, texto)` manda um aviso público (ex.: Fenda do Reino).

### Melhorias
- Só o chat GERAL vai ao Discord, decidido pelo canal que o ImperiumEssentials marca em cada mensagem; chat de grupo, clã, equipe e comércio nunca sai do jogo.
- Mensagem cancelada nunca vai ao Discord: chat de clã e de grupo, `/mute` e qualquer plugin que barre a mensagem.
- Jogador invisível fica fora dos avisos de chefe, masmorra, conquista, morte, subida de rank e voto; os cargos do Discord continuam sincronizando.
- **Limite de frequência:** no máximo 5 avisos públicos e 20 alertas por minuto, e 3 por minuto do mesmo alerta; o excesso é contado e anunciado no próximo aviso.
- O mesmo evento repetido em 10 s vira um aviso só.
- **Rede caindo:** depois de 6 falhas seguidas, a espera cresce de 60 s até 15 min, e o log só avisa na 1ª, na 7ª e a cada 10.
- O canal de alertas acompanha o webhook do ImperiumCore sem precisar de `/discordadm recarregar` (vale em até 1 minuto), e não manda alerta em dobro.
- Nada de gravação em disco na hora do jogo: a lista de invisíveis grava a cada 30 s e o config do ImperiumCore é relido a cada minuto.
- Com o chat do Reino desligado no ImperiumEssentials, o log avisa que o chat do jogo não está indo ao Discord.
- Todas as permissões aparecem no autocompletar do LuckPerms desde o início.

### Correções
- O chat do Comércio vazava para o Discord; não vaza mais.
- O `/ignore` de um jogador calava outro jogador no Discord; não cala mais.
- Um IP escrito com código de cor na frente passava pelo filtro e chegava ao Discord; agora as cores saem antes da busca, e o IP digitado no chat Geral também é escondido.
- Um plugin com defeito podia encher a fila e calar o chat; o limite de frequência impede isso.
- Um jogador disparando o anticheat sem parar calava os alertas de outros jogadores; agora cada alerta tem seu próprio limite.
- O aviso de voto pelo site podia revelar o nome de um administrador invisível; agora o voto de jogador desconhecido sai sem o nome enquanto houver um invisível que o robô ainda não conhece.
- Com o módulo Live desligado ou com erro, o `/live` rodava pela metade; agora responde "módulo desligado", e nunca existem dois `/live`.
- Um erro do Live ao criar o módulo podia derrubar o Discord inteiro; não derruba mais em nenhum caso.

### Por que mudou
Juntar o Live ao Discord deixa um plugin a menos para instalar e manter.
O Discord é público: as mudanças garantem que IP, conversa privada e jogador invisível nunca apareçam lá.
Os limites de frequência e o canal de alertas mantêm a equipe informada sem deixar um plugin com defeito ou um trapaceiro encher o canal.

### Ao atualizar
- Tire o jar antigo do ImperiumLive: enquanto ele estiver instalado, o módulo Live fica desligado.
- Exige ImperiumCore 1.5.5 ou mais novo; para o chat do jogo ir ao Discord, também o ImperiumEssentials 1.6.0 ou mais novo.
- A opção `chat.aceitarCanceladoPeloEssentials` não tem mais efeito e pode ser apagada do config.
- Para receber os alertas da equipe, configure `canais.alertas`.

## 1.3.3 — English
ImperiumDiscord 1.3.3 now includes Live, adds a staff alert channel and protects player privacy much better: no IPs, private chat or vanished players leaking to Discord.

### What's new
- **Live inside Discord:** ImperiumDiscord now includes what used to be ImperiumLive; if you used ImperiumLive separately, you can remove it. Live's folder, commands, permissions and texts don't change; `modulos.live.ligado` turns it on or off.
- **Staff alert channel (`canais.alertas`):** moderation, anticheat, permission watcher and translation turned off. Notice only, never a ban, no IP.
- **Boss and dungeon announcements** from ImperiumCore events, showing the world where it happened.
- A dungeon cleared by a group becomes a single notice with everyone's names.
- **For other plugins:** `AvisosDiscord.publico(type, text)` sends a public notice (e.g. Realm Rift).

### Improvements
- Only GENERAL chat goes to Discord, decided by the channel ImperiumEssentials marks on each message; party, clan, staff and trade chat never leaves the game.
- A cancelled message never goes to Discord: clan and party chat, `/mute` and any plugin that blocks the message.
- Vanished players are left out of boss, dungeon, achievement, death, rank-up and vote notices; Discord roles keep syncing.
- **Rate limit:** at most 5 public notices and 20 alerts per minute, and 3 per minute of the same alert; the excess is counted and announced with the next notice.
- The same event repeated within 10 s becomes a single notice.
- **Network down:** after 6 failures in a row, the wait grows from 60 s up to 15 min, and the log only warns on the 1st, the 7th and every 10.
- The alert channel follows the ImperiumCore webhook without needing `/discordadm recarregar` (takes effect within 1 minute), and never sends double alerts.
- No disk work during gameplay: the vanished-player list is saved every 30 s and the ImperiumCore config is re-read every minute.
- With the Kingdom chat turned off in ImperiumEssentials, the log says game chat is not going to Discord.
- Every permission shows in the LuckPerms autocomplete from startup.

### Fixes
- Trade chat leaked to Discord; it no longer does.
- One player's `/ignore` silenced another player on Discord; it no longer does.
- An IP written with a color code in front got past the filter and reached Discord; now colors are removed before searching, and an IP typed in General chat is hidden too.
- A faulty plugin could fill the queue and silence the chat; the rate limit prevents this.
- A player triggering the anticheat nonstop silenced other players' alerts; now each alert has its own limit.
- The website vote notice could reveal a vanished admin's name; now a vote from an unknown player is announced without the name while any vanished player is still unknown to the bot.
- With the Live module off or broken, `/live` half-ran; now it answers "module off", and there are never two `/live`.
- A Live error while creating the module could take all of Discord down; it no longer does in any case.

### Why it changed
Merging Live into Discord means one less plugin to install and maintain.
Discord is public: these changes make sure IPs, private conversations and vanished players never show up there.
Rate limits and the alert channel keep staff informed without letting a faulty plugin or a cheater flood the channel.

### When updating
- Remove the old ImperiumLive jar: while it is installed, the Live module stays off.
- Requires ImperiumCore 1.5.5 or newer; for game chat to reach Discord, ImperiumEssentials 1.6.0 or newer too.
- The `chat.aceitarCanceladoPeloEssentials` option no longer has any effect and can be removed from the config.
- To receive staff alerts, set up `canais.alertas`.
