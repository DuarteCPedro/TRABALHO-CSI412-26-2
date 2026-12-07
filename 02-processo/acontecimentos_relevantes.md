# Acontecimentos Relevantes

## 1. Troca da interface antiga para React/TypeScript e versão `1.0.0`
Nos primeiros anos (2017 a 2022), as telas do InvenTree eram feitas com templates HTML do Django. Em `18/07/2023` (commit `3e3746935`, `#5011`), entrou o novo frontend em React/TypeScript na pasta `src/frontend/`. Em `03/04/2024` (commit `0bace3f3a`, `#5582`), as pastas foram reorganizadas separando backend (`src/backend/InvenTree/`) e frontend (`src/frontend/`). Essa mudança terminou na versão `1.0.0` (`15/09/2025`), quando a interface antiga foi removida e a nova interface em React passou a ser a única, ligada ao backend pela API.

## 2. Crescimento do projeto de 2017 até a `1.7.2`
Do primeiro commit em `23/03/2017` (`dba120ed4`) até `12/11/2026` (`7a137c894`), o repositório chegou a `18.508` commits no total (`16.124` sem contar merges) e `36` tags na linha até a `1.7.2`. O projeto cresceu rápido até 2021 — ano que teve um pico de `6.136` commits, muito puxado por atualizações de tradução (`2.523` commits citam tradução/locale) — e a partir de 2023 manteve um ritmo estável entre `953` e `1.348` commits por ano. Tirando traduções, a maior parte das mudanças ficou nos arquivos principais do sistema: `part/models.py`, `stock/models.py`, `order/models.py`, `settings.py` e `api_version.py`.

## 3. Principais mudanças entre a `1.0.0` e a `1.7.2`
Pelo `CHANGELOG.md`, depois da `1.0.0` o projeto passou a lançar versões novas quase a cada dois meses, trazendo:
- **Novas funções:** desmontagem de itens montados (`1.5.0`, `#12310`), integração de contas via SCIM 2.0 (`1.6.0`, `#12713`), login WebAuthn (`1.1.0`) e comparação/troca em lote de listas de materiais (`1.4.0`).
- **Segurança:** limite de requisições na API (`1.4.0`, `#11951`), bloqueio de links externos na geração de PDFs (`1.4.0`, `#12160`), tokens v2 (`1.6.0`, `#12850`) e permissão separada para BOM (`1.4.0`, `#11825`).
- **Organização interna:** parâmetros unificados (`1.2.0`, `#10699`), notas em tabela própria (`1.6.0`, `#11971`), módulo separado de preços (`pricing`, `1.7.0`, `#13034`) e log geral de auditoria no lugar do antigo `StockTracking` (`1.7.0`, `#13069` e `#13101`), seguido de correções até a `1.7.2`.
