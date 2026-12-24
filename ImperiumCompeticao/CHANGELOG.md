# Changelog — ImperiumCompeticao

## 1.2.5 — Português
- Banco opcional com `banco.ligado`: instalação nova nasce sem banco (só arquivos); config antigo mantém o que já usava.
- Exige ImperiumCore 1.4.3+.
- Inclui a 1.2.4: apostas em dinheiro reescritas sem dinheiro perdido nem duplicado (cobrança gravada antes do saque, acerto duplo
  bloqueado, desligar no meio não cobra; continuam nascendo desligadas em `apostasAtivas`), prêmios pagos pelo UUID
  (`money add {uuid} {valor}`), telas `/duelo`, `/temporada` e `/gincana` no molde novo (desafiar escolhendo o jogador na lista,
  categorias em botões, páginas), gincanas em lista no painel de ADM e en-US completo.

## 1.2.5 — English
- Optional database with `banco.ligado`: new installs start without a database (files only); an old config keeps what it used.
- Requires ImperiumCore 1.4.3+.
- Includes 1.2.4: money wagers rewritten with no money lost or duplicated (charge recorded before withdrawal, double settlement blocked,
  turning off midway charges nothing; still shipped turned off in `apostasAtivas`), prizes paid by UUID (`money add {uuid} {valor}`),
  `/duelo`, `/temporada` and `/gincana` screens in the new layout (challenge by picking the player from a list, categories as buttons,
  pages), gymkhanas in a list on the admin panel and full en-US.

### Versões anteriores / Previous versions
- 1.2.3 — painel de configurações do ImperiumCore 1.4+ / ImperiumCore 1.4+ settings panel.
- 1.2.1 — revisão de segurança / security review.
- 1.2.0 — auditoria central, operação única, modo seguro / central audit, single-use operations, safe mode.
- 1.1.0 — telas e Menu do Reino / screens and Realm Menu.
- 1.0.0–1.0.1 — primeira versão e revisão de segurança / first version and security review.
