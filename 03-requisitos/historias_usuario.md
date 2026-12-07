# Histórias de Usuário e Cenários de Teste

## HU01 — Cadastro de peças, revisões, BOM e substitutos
**Como** projetista, **quero** cadastrar peças com revisões e montar listas de materiais (BOM) com itens substitutos, **para** manter a estrutura do produto organizada e ter alternativas quando um componente não puder ser usado.
- **Cenário 1 — Sucesso com permissão:** Dado que estou autenticado com permissão para alterar BOM e cadastrar substitutos / Quando adiciono um item válido na BOM e cadastro uma peça substituta / Então o item e o substituto ficam salvos e disponíveis na lista de materiais.
- **Cenário 2 — Falta de permissão:** Dado que estou autenticado como um usuário sem permissão no papel de BOM / Quando tento listar ou adicionar substitutos na BOM / Então o sistema bloqueia a ação e retorna erro de permissão negada.
- *Evidências:* `src/backend/InvenTree/part/models.py` (`Part`, `BomItem`, `BomItemSubstitute`), `part/api.py`, `src/frontend/src/tables/bom/BomTable.tsx` e `part/test_api.py` (`test_add_bom_item`, `test_substitutes`).

## HU02 — Transferência e movimentação de estoque
**Como** estoquista, **quero** transferir itens de estoque entre localizações e registrar movimentações de estoque com controle de lote, série e validade, **para** manter o saldo físico organizado sem registrar operações inválidas.
- **Cenário 1 — Transferência válida:** Dado que existe um item disponível em estoque em uma localização válida / Quando realizo a transferência para outra localização com quantidade válida / Então o saldo é movimentado para o destino e a transferência fica registrada.
- **Cenário 2 — Bloqueio em operação inválida:** Dado que um item está fora de estoque, a localização de destino é estrutural ou a quantidade informada é inválida / Quando tento realizar a operação de transferência ou movimentação / Então o sistema bloqueia a operação e retorna erro de validação.
- *Evidências:* `src/backend/InvenTree/stock/models.py` (`StockItem.move()`), `stock/api.py` (`StockTransfer`), `stock/serializers.py` e `stock/test_api.py` (`test_transfer`).

## HU03 — Leitura de códigos de barras de peças e fornecedores
**Como** estoquista, **quero** ler códigos de barras internos ou de fornecedores pelo leitor ou câmera, **para** identificar itens rapidamente e manter o registro do que foi lido.
- **Cenário 1 — Código reconhecido:** Dado que o código de barras corresponde a um item, localização ou fornecedor reconhecido pelo sistema / Quando faço a leitura do código / Então o sistema encontra a correspondência e registra a leitura no histórico.
- **Cenário 2 — Código não reconhecido:** Dado que o código lido não corresponde a nenhum registro ou plugin conhecido / Quando realizo a leitura do código / Então o sistema rejeita a leitura com erro de validação e grava a falha no histórico.
- *Evidências:* `src/backend/InvenTree/plugin/base/barcodes/api.py` (`BarcodeScan`), `plugin/builtin/barcodes/`, `plugin/builtin/suppliers/`, `src/frontend/src/components/barcodes/BarcodeInput.tsx` e `plugin/base/barcodes/test_barcode.py`.

## HU04 — Consulta ao histórico de auditoria
**Como** usuário com permissão de visualização, **quero** consultar o histórico de auditoria das alterações e movimentações, **para** acompanhar o que aconteceu nos registros sem que usuários sem permissão acessem dados indevidos.
- **Cenário 1 — Consulta com permissão:** Dado que possuo permissão de visualização no modelo auditado / Quando consulto o histórico de auditoria / Então o sistema exibe os registros permitidos para o meu nível de acesso.
- **Cenário 2 — Acesso sem permissão:** Dado que não possuo permissão de visualização no modelo auditado / Quando consulto a listagem ou o detalhe de um registro de auditoria / Então a listagem não exibe esses itens restritos e a consulta direta ao detalhe não é permitida.
- *Evidências:* `src/backend/InvenTree/audit/models.py` (`AuditLogEntry`), `audit/api.py`, `audit/permissions.py` e `audit/tests.py` (`test_read_only`, `test_permissions`, `test_non_staff`).
