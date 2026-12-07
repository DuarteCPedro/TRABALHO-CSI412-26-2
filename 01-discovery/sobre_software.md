# 3.1. O que é o software?

**Versão analisada:** InvenTree `1.7.2` (commit `7a137c894`, tag `1.7.2`).  
As referências de código, modelos e dependências abaixo foram verificadas diretamente nesse commit. Fontes externas (documentação oficial e discussões no GitHub) estão indicadas quando usadas.

## 1. Problema que o software resolve
O **InvenTree** é um sistema open source de gerenciamento de estoque e peças (*Inventory Management System*). Ele existe para resolver um problema comum em pequenas empresas, startups de hardware e laboratórios: o controle de estoque feito em planilhas manuais acaba gerando erros de saldo, peças perdidas e falta de histórico, enquanto ERPs comerciais costumam ser caros e difíceis de adaptar.

O InvenTree entrega uma alternativa gratuita, leve e extensível por plugins, permitindo adaptar relatórios, etiquetas e integrações sem precisar alterar o código principal do sistema.
- **Evidências:** `README.md` (linhas 39–59) no commit `7a137c894` e documentação oficial ([docs.inventree.org](https://docs.inventree.org/en/latest/)).

## 2. Público-alvo
- **Startups de hardware e empresas de eletrônica:** precisam controlar componentes, revisões de placas, listas de materiais (BOM) e compras de distribuidores.
- **Pequenas e médias empresas (PMEs) e distribuidoras:** gerenciam estoques físicos, pedidos de compra/venda e leitura de códigos de barras.
- **Laboratórios de pesquisa e equipes acadêmicas:** grupos como equipes de Formula SAE ou laboratórios universitários que compartilham peças e controlam custos de projetos.
- **Evidências:** plugins nativos para distribuidores de eletrônica em `src/backend/InvenTree/plugin/builtin/suppliers/` (`digikey.py`, `lcsc.py`, `mouser.py`, `tme.py`), documentação oficial e relatos em [GitHub Discussions](https://github.com/inventree/InvenTree/discussions).

## 3. Principais usuários e controle de acesso (RBAC)
O controle de acesso do InvenTree funciona com **RBAC** (*Role-Based Access Control*): os usuários (`User`) são colocados em grupos (`Group`) e cada grupo recebe regras (`RuleSet`, em `src/backend/InvenTree/users/models.py`) para **12 papéis**, definidos em `RuleSetEnum` (`src/backend/InvenTree/users/ruleset.py`, linhas 9–56):

`admin`, `part_category`, `part`, `pricing`, `bom`, `stock_location`, `stock`, `build`, `purchase_order`, `sales_order`, `return_order` e `transfer_order`.

- **Permissões por papel:** `view`, `add`, `change` e `delete` (`can_view`, `can_add`, `can_change`, `can_delete`). Ao salvar uma regra (`RuleSet.save()`), dar permissão de adicionar ou excluir ativa automaticamente `change` e `view`.
- **Flags administrativas:** além dos 12 papéis, existem `is_staff` (acesso a funções administrativas, como gerenciar usuários junto com `admin`) e `is_superuser` (acesso total sem restrição de papéis, verificado em `users/permissions.py`).

Na prática, os principais perfis que usam o sistema são:
- **Projetistas / Engenheiros:** cadastram peças, categorias e BOM (`part_category`, `part`, `bom`).
- **Produção:** executam ordens de fabricação e consomem insumos (`build`, `bom`, `stock`).
- **Estoquistas:** organizam prateleiras, dão entrada/saída e transferem itens (`stock_location`, `stock`, `transfer_order`).
- **Comercial e compras:** cuidam de fornecedores, clientes, preços e pedidos (`purchase_order`, `sales_order`, `return_order`, `pricing`).
- **TI / Administradores:** configuram acessos, plugins, auditoria e integrações (`admin`, `is_staff`, `is_superuser`).

## 4. Principais funcionalidades
Verificadas nos módulos de `src/backend/InvenTree/`:
- **Peças e BOM (`part`):** cadastro hierárquico de categorias (`PartCategory`), revisões de peças (`revision`, `revision_of`), unidades físicas (`pint`), testes (`PartTestTemplate`) e listas de materiais (`BomItem` e substitutos `BomItemSubstitute`).
- **Estoque e rastreabilidade (`stock`, `audit`):** localizações em árvore (`StockLocation`), rastreio por lote (`batch`), número de série (`serial`), validade (`expiry_date`) e histórico de movimentações gravado na auditoria (`StockItem.add_tracking_entry` e `AuditLogEntry`).
- **Produção (`build`):** ordens de fabricação internas ou terceirizadas (`Build`, `BuildLine`, `BuildItem`), com alocação de estoque e registro de resultados de teste.
- **Compras, vendas, devoluções e transferências (`company`, `order`, `pricing`):** cadastro de fornecedores, fabricantes e clientes (`Company`), pedidos (`PurchaseOrder`, `SalesOrder`, `ReturnOrder`, `TransferOrder`) e faixas de preço (`PartPricing`, `SupplierPriceBreak`).
- **Códigos de barras e app móvel (`plugin/builtin/barcodes`, `plugin/builtin/suppliers`, `README.md`):** leitura de etiquetas internas e de distribuidores, com aplicativo oficial para Android e iOS.
- **Relatórios e etiquetas (`report`):** geração de PDFs e etiquetas a partir de templates HTML/CSS com WeasyPrint.
- **API REST e plugins (`InvenTree`, `plugin`, `users`):** API versionada (`v570`), tokens de API (`ApiToken`), autenticação SSO/MFA/LDAP/SCIM e sistema de plugins (`PluginConfig`).

## 5. Tecnologias utilizadas
Verificadas em `README.md`, `src/backend/InvenTree/InvenTree/version.py`, `pyproject.toml`, `src/backend/requirements.txt`, `src/frontend/package.json` e `contrib/container/`:
- **Backend:** Python (mínimo `3.12`), Django (`5.2.17`), Django REST Framework (`3.18.3`), Gunicorn (`26.2.0`), `django-allauth` (`65.19.6`), `django-q2` (`1.11.1`), `django-auditlog` (`3.4.1`) e WeasyPrint (`70.0`).
- **Frontend:** React (`^19.2.7`), TypeScript (`^6`), Vite (`^7.0.0`), Mantine (`^9.7.1`), TanStack Query (`^5.101.0`), Zustand (`^5.0.14`) e Lingui (`^5.9.2`).
- **Banco de dados e cache:** PostgreSQL, MySQL, MariaDB ou SQLite, com Redis (`django-redis 7.0.0`) para cache e filas.
- **Implantação:** Docker e Docker Compose, com suporte a Caddy ou Nginx como proxy reverso (`contrib/container/`).

## 6. Licença
- **MIT License** (`LICENSE`, `Copyright (c) 2017 - InvenTree Developers`).
- Permite usar, modificar e distribuir o software gratuitamente, inclusive para fins comerciais, mantendo o aviso de copyright e o texto da licença.

## 7. Versão / release analisada
- **Release:** `1.7.2` (`INVENTREE_SW_VERSION = '1.7.2'` em `src/backend/InvenTree/InvenTree/version.py`).
- **API:** `v570` (`src/backend/InvenTree/InvenTree/api_version.py`).
- **Commit congelado:** `7a137c894` (`7a137c8947e5c781d2f4a28b2ae55acbc2af054e`), mantido fixo como linha de base para garantir que todas as análises do trabalho permaneçam consistentes.
