# Novidades — ImperiumRegistro

## 1.2.3 — Português
O ImperiumRegistro 1.2.3 chega com o Vigia embutido, uma Lixeira para recuperar itens, um sentinela de permissões e as funções do CoreProtect que ainda faltavam.

### O que tem de novo
- Agora o ImperiumRegistro traz dentro dele o que antes era o ImperiumVigia (mesma pasta, config e chaves); quem usava o ImperiumVigia separado pode removê-lo. Cada parte tem seu interruptor: `modulos.registro.ligado` e `modulos.vigia.ligado`.
- Lixeira: o jogador desfaz os últimos 10 itens por 10 minutos e a equipe recupera por 30 dias, cada item uma vez só. Use `/registro lixeira` ou a aba Lixeira.
- Sentinela de permissões: registra cada mudança com a origem, compara de tempos em tempos para pegar mudança feita por fora do jogo e avisa a equipe nas mudanças críticas (`/registroadm sentinela [conferir]`).
- Funções que faltavam do CoreProtect, cada uma com interruptor: fluidos em seções marcadas, vida de criaturas, item que sumiu do chão, movimento, texto de placa, `#contar`, `#somar`, `#silencioso` e `#detalhado`.
- Pesquisa por área (`/registro area`, `#area`) e expurgo manual com confirmação dupla.
- Com o ImperiumCore instalado, o diário também guarda chefe derrotado, masmorra concluída, onda vencida, missão concluída, compra feita e alerta da equipe (tipo `core.evento`; na pesquisa, `tipo:core`). Sem o Core, nada muda.
- API para outros plugins registrarem o que mudam (blocos, túmulos, ações de ADM).
- `/vigia conectar` explica como ligar um programa externo ao Vigia.

### Melhorias
- Desfazer em lotes, carregando uma seção por vez: 10.000 blocos em 53 segundos sem atrasar o mundo.
- Permissão conferida a cada uso em todos os subcomandos.
- Todas as permissões do Registro e do Vigia aparecem no autocompletar do LuckPerms (e no `/lp tree`) desde o boot, com ou sem o ImperiumCore.
- Tabela de permissões completa, agora com `imperiumregistro.lixeira.ver` e `imperiumregistro.lixeira.recuperar`.
- A porta do Vigia só abre na rede interna e só para os IPs da lista.
- Todo texto que chega pelo ImperiumCore (chefe, masmorra, invasão, missão, alerta) entra no diário cortado em 200 caracteres.

### Correções
- Um mesmo backup de inventário podia ser devolvido de novo com `/registroadm reabrir` ou `forcar ignorar-linhagem` — agora cada slot devolvido nunca volta a ficar livre, e "forçar" vale só para escolher qual backup usar (jogador vivo, morte, túmulo), uma vez por slot.
- Se a ligação com o ImperiumCore falhasse no meio (por exemplo, com um Core mais antigo), partes ficavam ligadas pela metade e eventos eram gravados em dobro depois de recarregar — não acontece mais.
- Um nó de alertas inválido no `config.json` do Vigia era ignorado sem aviso — agora aparece um aviso no log, uma vez por valor.

### Por que mudou
- Juntar o Vigia ao Registro deixa o dono do servidor com um plugin a menos para instalar e atualizar.
- A devolução única, a permissão conferida a cada uso e a porta só na rede interna fecham caminhos para duplicar itens ou abusar de comandos.
- A Lixeira e o sentinela dão à equipe como resolver erros de jogadores e pegar mudanças de permissão suspeitas sem precisar de outro plugin.

### Ao atualizar
- Remova o `ImperiumVigia-*.jar` da pasta `mods/`: se ele ficar, o módulo Vigia não sobe (para nunca haver duas portas abertas).
- Os comandos `/registroadm reabrir` e `forcar ignorar-linhagem` não existem mais; ajuste atalhos ou rotinas da equipe que os usavam.

## 1.2.3 — English
ImperiumRegistro 1.2.3 arrives with Vigia built in, a Trash to recover items, a permission sentinel and the CoreProtect features that were still missing.

### What's new
- ImperiumRegistro now carries inside it what used to be ImperiumVigia (same folder, config and keys); if you used ImperiumVigia separately, you can remove it. Each part has its own switch: `modulos.registro.ligado` and `modulos.vigia.ligado`.
- Trash: players can undo their last 10 items for 10 minutes and staff can recover them for 30 days, each item only once. Use `/registro lixeira` or the Trash tab.
- Permission sentinel: logs every change with its source, compares from time to time to catch changes made outside the game and warns staff about critical changes (`/registroadm sentinela [conferir]`).
- CoreProtect features that were missing, each with a switch: fluids in marked sections, creature health, items that vanished from the ground, movement, sign text, `#contar`, `#somar`, `#silencioso` and `#detalhado`.
- Area search (`/registro area`, `#area`) and manual purge with double confirmation.
- With ImperiumCore installed, the log also keeps boss defeated, dungeon completed, wave won, quest completed, purchase made and staff alert (type `core.evento`; in search, `tipo:core`). Without the Core, nothing changes.
- API for other plugins to log what they change (blocks, graves, admin actions).
- `/vigia conectar` explains how to connect an external program to Vigia.

### Improvements
- Undo in batches, loading one section at a time: 10,000 blocks in 53 seconds without lagging the world.
- Permission checked on every use in all subcommands.
- Every Registro and Vigia permission shows up in LuckPerms autocomplete (and in `/lp tree`) from boot, with or without ImperiumCore.
- Complete permissions table, now with `imperiumregistro.lixeira.ver` and `imperiumregistro.lixeira.recuperar`.
- The Vigia port only opens on the internal network and only for the listed IPs.
- Every text coming from ImperiumCore (boss, dungeon, invasion, quest, alert) enters the log cut at 200 characters.

### Fixes
- The same inventory backup could be returned again with `/registroadm reabrir` or `forcar ignorar-linhagem` — now a returned slot never becomes free again, and "force" only applies to choosing which backup to use (alive player, death, grave), once per slot.
- If the connection to ImperiumCore failed midway (for example, with an older Core), parts stayed half-connected and events were logged twice after a reload — this no longer happens.
- An invalid alerts node in Vigia's `config.json` was silently ignored — now a warning shows up in the log, once per value.

### Why it changed
- Merging Vigia into Registro leaves server owners with one less plugin to install and update.
- Single return, permission checked on every use and the port limited to the internal network close paths to duplicate items or abuse commands.
- The Trash and the sentinel give staff a way to fix player mistakes and catch suspicious permission changes without another plugin.

### When updating
- Remove `ImperiumVigia-*.jar` from the `mods/` folder: if it stays, the Vigia module does not start (so there are never two open ports).
- The `/registroadm reabrir` and `forcar ignorar-linhagem` commands no longer exist; adjust any staff shortcuts or routines that used them.
