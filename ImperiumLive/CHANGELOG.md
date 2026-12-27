# Changelog — ImperiumLive

## 1.1.1 — Português
- Com o módulo desligado ou com erro, o `/live` responde "módulo desligado" em vez de rodar pela metade. O jar antigo é conferido antes
  do setup (nunca dois /live). Vem no ImperiumDiscord 1.3.1.

## 1.1.1 — English
- With the module off or broken, `/live` answers "module off" instead of half-running. The old jar is checked before setup (never two
  /live). Ships in ImperiumDiscord 1.3.1.

## 1.1.0 — Português
- Agora é um módulo do ImperiumDiscord 1.3.0 (não é mais um jar separado). Mesma pasta, config, `/live`, permissões e textos; liga e
  desliga em `modulos.live.ligado` no config do ImperiumDiscord. Com o jar antigo instalado, o módulo fica desligado até ele sair.

## 1.1.0 — English
- Now a module of ImperiumDiscord 1.3.0 (no longer a separate jar). Same folder, config, `/live`, permissions and texts; turn it on and
  off with `modulos.live.ligado` in the ImperiumDiscord config. With the old jar installed, the module stays off until it is removed.

## 1.0.4 — Português
- Primeira versão pública.
- Câmera de transmissão com o espectador nativo do Hytale: segue jogadores sorteados em terceira pessoa e troca sozinha a cada intervalo.
- Passeio cinematográfico quando não há ninguém para filmar (círculo configurável ou até 40 pontos marcados em jogo).
- Privacidade por jogador (`/live privacidade`), equipe oculta por permissão e mundos bloqueados por prefixo.
- A conta volta ao ponto de origem ao desligar; a sessão é retomada sozinha se a conta cair ou o servidor reiniciar.
- Opções editáveis pelo painel de configurações do ImperiumCore 1.4+.
- Espelho opcional dos dados em MariaDB/MySQL (desligado de fábrica).
- Subtítulo da câmera neutro de fábrica ("Transmissão ao vivo"); o nome do seu servidor vai em `idiomas/`.
- **1.0.4:** centro do passeio vazio de fábrica (`passeio.x/y/z` = `null` → spawn do mundo do passeio); textos de status, recarregar e pontos no idioma de quem vê; `en-US.lang` traduzido de verdade.

## 1.0.4 — English
- First public release.
- Streaming camera using Hytale's native spectator: follows random players in third person and switches on its own every interval.
- Cinematic tour when there is nobody to film (configurable circle or up to 40 points marked in game).
- Per-player privacy (`/live privacidade`), staff hidden by permission and blocked worlds by prefix.
- The account returns to its starting point when turned off; the session resumes on its own if the account disconnects or the server restarts.
- Options editable from the ImperiumCore 1.4+ settings panel.
- Optional data mirror to MariaDB/MySQL (off by default).
- Neutral camera subtitle by default ("Live broadcast"); your server's name goes in `idiomas/`.
- **1.0.4:** tour center empty by default (`passeio.x/y/z` = `null` → spawn of the tour world); status, reload and point texts in the viewer's language; `en-US.lang` truly translated.

### Versões anteriores / Previous versions
- 1.0.2 — painel de configurações do ImperiumCore 1.4+ / ImperiumCore 1.4+ settings panel.
- 1.0.1 — espelho opcional em banco / optional database mirror.
- 1.0.0 — primeira versão / first version.
