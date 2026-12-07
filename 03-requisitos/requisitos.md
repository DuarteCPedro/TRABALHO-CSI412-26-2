# 4. Requisitos do Software

**Base usada:** InvenTree `1.7.2` (commit `7a137c894`, tag `1.7.2`).

## Requisitos Funcionais
- **RF-1 — Cadastro de peças, revisões e listas de materiais (BOM):** O sistema deve permitir cadastrar peças em categorias, controlar revisões de um mesmo produto e montar listas de materiais (BOM) com itens opcionais e peças substitutas.
  - *Evidências:* `src/backend/InvenTree/part/models.py`, `src/frontend/src/tables/bom/BomTable.tsx`, `part/test_bom_item.py` e `docs/docs/part/`.
- **RF-2 — Controle de estoque, transferências e inventário:** O sistema deve permitir organizar itens físicos por localização, lote, número de série e validade, além de transferir estoque entre locais e registrar contagens de inventário.
  - *Evidências:* `src/backend/InvenTree/stock/models.py`, `order/models.py` (`TransferOrder`), `src/frontend/src/tables/stock/StockItemTable.tsx`, `stock/test_api.py` e `docs/docs/stock/`.
- **RF-3 — Leitura e geração de códigos de barras:** O sistema deve permitir gerar etiquetas próprias e ler códigos de barras internos ou de fornecedores (como DigiKey, LCSC e Mouser) pela câmera ou leitor, mantendo o histórico das leituras.
  - *Evidências:* `src/backend/InvenTree/plugin/builtin/barcodes/`, `plugin/builtin/suppliers/`, `src/frontend/src/components/barcodes/`, `test_inventree_barcode.py` e `docs/docs/barcodes/`.
- **RF-4 — Controle de acesso por papéis (RBAC):** O sistema deve permitir agrupar usuários e definir o que cada grupo pode visualizar, criar, editar ou excluir nos 12 papéis do sistema, além de diferenciar acessos administrativos.
  - *Evidências:* `src/backend/InvenTree/users/ruleset.py`, `users/permissions.py`, `users/tests.py` e `docs/docs/settings/`.

## Requisitos Não Funcionais
- **RNF-1 — Segurança e proteção de acesso:** O sistema deve proteger o acesso e evitar uso abusivo, limitando excesso de requisições na API, permitindo expiração de tokens e bloqueando links externos por padrão na geração de PDFs.
  - *Evidências:* `src/backend/InvenTree/InvenTree/settings.py`, `report/fetcher.py`, `SECURITY.md` e versão `1.4.0` no `CHANGELOG.md`.
- **RNF-2 — Histórico e auditoria de alterações:** O sistema deve registrar automaticamente as movimentações de estoque e alterações importantes feitas nos dados, permitindo consulta posterior em um histórico de auditoria.
  - *Evidências:* `src/backend/InvenTree/audit/models.py`, `audit/api.py`, `audit/tests.py` e versão `1.7.0` no `CHANGELOG.md`.
- **RNF-3 — Extensibilidade por plugins e testes automatizados:** O sistema deve permitir adicionar recursos extras por meio de plugins sem precisar modificar o código principal, mantendo testes e verificações automáticas no repositório.
  - *Evidências:* `src/backend/InvenTree/plugin/`, `.github/workflows/` (`qc_checks.yaml`, `frontend.yaml`) e `docs/docs/plugins/`.
- **RNF-4 — Suporte a múltiplos idiomas:** O sistema deve permitir usar tanto a interface quanto as mensagens do servidor em vários idiomas diferentes, com atualização e checagem das traduções.
  - *Evidências:* `src/backend/InvenTree/locale/` (40 idiomas), `src/frontend/src/locales/` (41 idiomas), `crowdin.yml` e `.github/workflows/check_translations.yaml`.
