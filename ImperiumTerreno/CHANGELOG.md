# Changelog — ImperiumTerreno

## 1.5.1 — Português
- Com o ImperiumClas como fonte e o núcleo dele desligado, o vencimento não apaga mais o acesso vendido sem revogar: a resposta é "não
  sei" (o núcleo é conferido antes e depois da consulta) e o registro espera. Exige ImperiumClas 1.6.1+ quando usado como fonte.

## 1.5.1 — English
- With ImperiumClas as the source and its core turned off, expiry no longer erases sold access without revoking it: the answer is
  "unknown" (the core is checked before and after the query) and the record waits. Requires ImperiumClas 1.6.1+ as the source.

## 1.5.0 — Português
- Acesso vendido antes da troca do SimpleClaims pelo ImperiumClas continua vencendo de verdade: o clã migrado (`sc-<id>`) é achado pelo id
  antigo; o registro só é limpo quando a fonte CONFIRMA que o clã não existe.
- Cobrança pela economia segura do ImperiumCore (inteiro, a favor do servidor); oferta antiga com centavo é arredondada para cima ao
  carregar — o preço mostrado é o cobrado.
- Permissões registradas no LuckPerms desde o boot; tabela de permissões com a coluna Pacote.
- Exige ImperiumCore 1.5.5+ (e ImperiumClas 1.6.0+ quando usado como fonte).

## 1.5.0 — English
- Access sold before the SimpleClaims → ImperiumClas switch still expires: the migrated clan (`sc-<id>`) is found by the old id; records
  are cleared only when the source CONFIRMS the clan is gone.
- Charges go through ImperiumCore safe economy (whole numbers, rounded in the server's favour); old offers with cents are rounded up on
  load — the shown price is the charged price.
- Permissions registered with LuckPerms at boot; permission table with the Package column.
- Requires ImperiumCore 1.5.5+ (and ImperiumClas 1.6.0+ when used as the source).

## 1.4.0 — Português
- Vira módulo do sistema ImperiumClas: o SimpleClaims passa a ser OPCIONAL. Sem ele, terreno, clãs e o acesso vendido vêm do núcleo
  próprio do ImperiumClas 1.4.0 (aliança entre clãs só com os dois lados); com ele instalado, nada muda. Sem nenhum dos dois, nada é
  liberado e a venda de acesso fica recusada.

## 1.4.0 — English
- Becomes a module of the ImperiumClas system: SimpleClaims is now OPTIONAL. Without it, land, clans and sold access come from
  ImperiumClas 1.4.0's own core (clan alliances only when both sides agree); with it installed, nothing changes. With neither, nothing
  is opened and access sales are refused.

## 1.3.0 — Português
- Venda de acesso ao terreno: o preço da oferta é sempre inteiro (arredondado para cima) e o valor mostrado é o mesmo que será cobrado;
  o líquido do vendedor também é inteiro (arredondado para baixo). Antes a oferta gravava o preço cortado e mostrava o digitado.

## 1.3.0 — English
- Land access sale: the offer price is always a whole number (rounded up) and the amount shown is the amount charged; the seller's net is
  also whole (rounded down). Before, the offer stored a truncated price and displayed the typed one.

## 1.2.4 — Português
- Primeira versão pública.
- Opções avançadas no terreno do clã do SimpleClaims: voo, mensagens e título de entrada/saída, aviso ao dono, terreno fechado, bloquear e expulsar, sem monstros, monstro sem dano, sem queda, vida e vigor, hora e clima próprios.
- Subdivisões com acesso separado e venda/aluguel de acesso com taxa, teto diário e estorno — sem cobrança nem pagamento em dobro.
- Tela em abas (`/terreno`) e painel de ADM; entrada opcional no Menu do Reino do ImperiumEssentials.
- Todas as opções do config editáveis dentro do jogo com o ImperiumCore 1.4+; permissões no catálogo `/permissoes` e no LuckPerms.
- Auditoria central do ImperiumCore em todo efeito, modo seguro e log técnico.
- Textos em pt-BR e en-US, idioma por jogador; banco de dados opcional (espelho MariaDB/MySQL).
- `status`, `recarregar` e `/terrenoadm ver` da equipe no idioma de quem pede.
- **1.2.4:** moeda do servidor pelo ImperiumCore 1.4.4+ (antes "R$" fixo, também no preço da venda de acesso); textos de requisito sem as classes do servidor de origem.

## 1.2.4 — English
- First public release.
- Advanced options for SimpleClaims clan claims: flight, entry/exit messages and title, owner alert, closed claim, block and kick, no mobs, no mob damage, no fall damage, health and stamina, own time and weather.
- Subdivisions with separate access and access sale/rent with fee, daily cap and refund — never charges or pays twice.
- Tabbed screen (`/terreno`) and admin panel; optional ImperiumEssentials Realm Menu entry.
- Every config option editable in game with ImperiumCore 1.4+; permissions in the `/permissoes` catalogue and in LuckPerms.
- ImperiumCore central audit for every effect, safe mode and technical log.
- pt-BR and en-US texts, per-player language; optional database (MariaDB/MySQL mirror).
- Staff `status`, `recarregar` and `/terrenoadm ver` in the language of whoever asks.
- **1.2.4:** server currency through ImperiumCore 1.4.4+ (previously a fixed "R$", also in the access sale price); requirement texts without the origin server's classes.

### Versões anteriores / Previous versions
- 1.2.2 — respostas da equipe no idioma de quem pede / staff replies in the asker's language.
- 1.2.1 — painel de configurações do ImperiumCore 1.4+ / ImperiumCore 1.4+ settings panel.
- 1.2.0 — auditoria central, compra por operação única, modo seguro / central audit, single-use purchase, safe mode.
- 1.1.0 — telas em abas, painel de ADM, Menu do Reino / tabbed screens, admin panel, Realm Menu.
- 1.0.x — correções de segurança e espelho opcional no banco / security fixes and optional database mirror.
- 1.0.0 — primeira versão / first version.
