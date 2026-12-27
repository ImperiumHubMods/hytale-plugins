# Novidades — ImperiumTerreno

## 1.5.1 — Português
O ImperiumTerreno 1.5.1 passa a funcionar com o ImperiumClas, deixa o SimpleClaims opcional e torna a venda de acesso ao terreno mais segura e transparente.

### O que tem de novo
- Funciona como módulo do sistema ImperiumClas: o SimpleClaims passa a ser opcional. Sem ele, terreno, clãs e o acesso vendido vêm do núcleo próprio do ImperiumClas.
- Com o SimpleClaims instalado, nada muda: tudo continua funcionando como antes.
- A cobrança passa pela economia segura do ImperiumCore (valor inteiro, arredondado a favor do servidor).
- Permissões registradas no LuckPerms desde o boot, e a tabela de permissões ganhou a coluna Pacote.

### Melhorias
- O preço da oferta é sempre inteiro (arredondado para cima) e o valor líquido do vendedor também (arredondado para baixo).
- Acesso vendido antes da troca do SimpleClaims pelo ImperiumClas continua vencendo de verdade: o clã migrado (`sc-<id>`) é achado pelo id antigo.
- O registro de acesso vendido só é limpo quando a fonte confirma que o clã não existe mais.
- Aliança entre clãs só vale quando os dois lados aceitam.
- Sem SimpleClaims e sem ImperiumClas, nada é liberado e a venda de acesso fica recusada, em vez de funcionar sem proteção.

### Correções
- A oferta gravava o preço cortado mas mostrava o valor digitado — agora o preço mostrado é exatamente o que será cobrado.
- Oferta antiga com centavo podia cobrar diferente do que aparecia — agora ela é arredondada para cima ao carregar.
- Com o ImperiumClas como fonte e o núcleo dele desligado, o vencimento podia apagar um acesso vendido sem revogá-lo de verdade — agora o plugin responde "não sei" e o registro espera.

### Por que mudou
- Com o ImperiumClas assumindo clã e terreno, o ImperiumTerreno precisava funcionar sem o SimpleClaims.
- Preço inteiro e cobrança pela economia segura garantem que o jogador paga exatamente o que vê.
- O acesso vendido precisa vencer na data certa, sem sumir antes nem ficar para sempre.

### Ao atualizar
- Exige ImperiumCore 1.5.5 ou mais novo.
- Se usar o ImperiumClas como fonte de terreno e clãs, ele precisa estar na versão 1.6.1 ou mais nova.
- Ofertas antigas com centavo são arredondadas para cima automaticamente; confira os preços das suas ofertas depois de atualizar.

## 1.5.1 — English
ImperiumTerreno 1.5.1 now works with ImperiumClas, makes SimpleClaims optional and makes selling land access safer and more transparent.

### What's new
- Works as a module of the ImperiumClas system: SimpleClaims becomes optional. Without it, land, clans and sold access come from ImperiumClas's own core.
- With SimpleClaims installed, nothing changes: everything keeps working as before.
- Charges go through ImperiumCore's safe economy (whole values, rounded in the server's favor).
- Permissions registered in LuckPerms from boot, and the permissions table gained a Package column.

### Improvements
- The offer price is always a whole number (rounded up) and the seller's net amount too (rounded down).
- Access sold before switching from SimpleClaims to ImperiumClas still really expires: the migrated clan (`sc-<id>`) is found by its old id.
- The sold-access record is only cleared when the source confirms the clan no longer exists.
- Alliances between clans only count when both sides accept.
- Without SimpleClaims and without ImperiumClas, nothing is granted and access sales are refused, instead of working without protection.

### Fixes
- The offer saved a truncated price but showed the typed value — now the price shown is exactly what will be charged.
- Old offers with cents could charge differently from what was displayed — now they are rounded up when loaded.
- With ImperiumClas as the source and its core turned off, expiry could erase sold access without truly revoking it — now the plugin answers "don't know" and the record waits.

### Why it changed
- With ImperiumClas taking over clans and land, ImperiumTerreno needed to work without SimpleClaims.
- Whole prices and charging through the safe economy make sure players pay exactly what they see.
- Sold access must expire on the right date, without disappearing early or lasting forever.

### When updating
- Requires ImperiumCore 1.5.5 or newer.
- If you use ImperiumClas as the source of land and clans, it must be version 1.6.1 or newer.
- Old offers with cents are rounded up automatically; check your offer prices after updating.
