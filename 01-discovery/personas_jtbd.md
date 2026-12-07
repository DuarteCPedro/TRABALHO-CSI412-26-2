# Personas e Jobs to be Done (JTBD)

**Versão analisada:** InvenTree `1.7.2` (commit `7a137c894`, tag `1.7.2`).  
Esta análise parte da **demanda** (o problema real no dia a dia, o que a pessoa usava antes e o resultado que ela espera) para mostrar como o InvenTree atende essa necessidade na prática. Foram selecionadas as duas personas mais centrais na rotina de uso do sistema.

## Persona 1 — Estoquista / Operador de Almoxarifado
- **Perfil e papéis no sistema:**
  - **Quem é:** Profissional responsável por receber mercadorias, guardar peças nas prateleiras, separar materiais para produção ou envio e fazer contagens de estoque em uma PME, oficina técnica ou laboratório.
  - **Rotina:** Trabalha em movimento entre bancadas e estantes, geralmente usando leitor de código de barras ou celular.
  - **Papéis RBAC no InvenTree (`users/ruleset.py`):** `stock_location`, `stock` e `transfer_order`.
- **Evidências reais:**
  - **Código (`7a137c894`):** `src/backend/InvenTree/stock/models.py` (`StockLocation`, `StockItem`, `add_tracking_entry()`), `order/models.py` (`TransferOrder`, `TransferOrderLineItem`), `part/models.py` (`PartStocktake`), `plugin/builtin/barcodes/inventree_barcode.py` e `plugin/builtin/suppliers/` (`digikey.py`, `lcsc.py`, `mouser.py`, `tme.py`).
  - **Comunidade / documentação:** [Stock](https://docs.inventree.org/en/latest/stock/), [Barcodes](https://docs.inventree.org/en/latest/barcodes/) e [Mobile App](https://docs.inventree.org/en/latest/app/).
- **Análise JTBD:**
  - **Problema / gatilho:** Chegam caixas com dezenas de peças diferentes ou várias pessoas pegam itens das gavetas ao longo do dia, fazendo o saldo anotado ficar diferente do estoque real.
  - **O que usava antes:** Planilhas de Excel atualizadas só no fim do dia, anotações em papel na prateleira e digitação manual de códigos longos de peças.
  - **Resultado esperado:** Dar entrada, localizar e transferir peças em poucos segundos, sem erro de digitação e com histórico confiável de onde cada item está.
- **Job Stories:**
  1. **Quando** chega uma caixa com vários componentes eletrônicos de fornecedores como DigiKey ou Mouser, **eu quero** bipar o código de barras direto da embalagem para identificar a peça e informar a prateleira, **para que** o estoque seja atualizado na hora sem erro de digitação manual.
  2. **Quando** preciso levar peças do almoxarifado principal para uma bancada de montagem, **eu quero** registrar essa movimentação como uma transferência com confirmação de chegada, **para que** o saldo não se perca no caminho e fique claro quem movimentou cada item.
- **Como o InvenTree resolve isso na prática:** Organiza o espaço físico em localizações hierárquicas (`StockLocation`) e controla cada lote ou unidade (`StockItem`) com rastreio de movimentação (`AuditLogEntry`). Com os plugins nativos de código de barras, etiquetas em PDF (`LabelTemplate`), ordens de transferência (`TransferOrder`) e o aplicativo móvel oficial, o estoquista registra entradas, saídas e contagens (`PartStocktake`) direto no chão de fábrica.

## Persona 2 — Projetista / Engenheiro de Hardware
- **Perfil e papéis no sistema:**
  - **Quem é:** Engenheiro ou projetista que desenvolve placas eletrônicas, protótipos ou produtos montados em uma startup de hardware, indústria eletrônica ou equipe acadêmica.
  - **Rotina:** Trabalha com ferramentas CAD/EDA (como KiCad ou Altium) e precisa manter a documentação de peças e listas de materiais alinhada com quem compra e quem monta.
  - **Papéis RBAC no InvenTree (`users/ruleset.py`):** `part_category`, `part` e `bom` (herança `RULESET_CHANGE_INHERIT = [('part', 'bomitem')]`).
- **Evidências reais:**
  - **Código (`7a137c894`):** `src/backend/InvenTree/part/models.py` (`Part`, `PartCategory`, `BomItem`, `BomItemSubstitute`, `PartTestTemplate`), `plugin/builtin/exporter/bom_exporter.py` e módulo `importer`.
  - **Comunidade / documentação:** [Parts](https://docs.inventree.org/en/latest/part/) e [GitHub Discussions](https://github.com/inventree/InvenTree/discussions).
- **Análise JTBD:**
  - **Problema / gatilho:** Um projeto ganha uma nova revisão ou um componente da placa entra em falta no mercado, exigindo trocar por um equivalente sem quebrar a produção.
  - **O que usava antes:** Planilhas de BOM exportadas do CAD e enviadas por e-mail (`BOM_v2_final.xlsx`), gerando versões diferentes circulando entre engenharia, compras e produção.
  - **Resultado esperado:** Ter um único lugar atualizado com todas as peças, revisões e substitutos aprovados, evitando que comprem ou montem o componente errado.
- **Job Stories:**
  1. **Quando** um componente da placa fica sem estoque no fornecedor, **eu quero** cadastrar substitutos equivalentes aprovados direto na linha da BOM, **para que** compras e produção possam usar a alternativa correta sem precisar refazer o projeto inteiro.
  2. **Quando** lanço uma nova revisão (`Rev B`) de um produto que ainda tem peças em estoque da versão anterior (`Rev A`), **eu quero** criar a nova revisão ligada à peça original e validar sua BOM, **para que** o histórico fique preservado e ninguém misture componentes de revisões incompatíveis.
- **Como o InvenTree resolve isso na prática:** O modelo `Part` controla código interno (`IPN`), revisões ligadas (`revision` e `revision_of`) e unidades físicas com conversão (`pint`). Já a BOM (`BomItem`) permite marcar itens opcionais, consumíveis ou variantes, exigir validação (`validated`) e listar substitutos oficiais (`BomItemSubstitute`), além de importar/exportar BOMs em lote (`importer` e `bom_exporter.py`).
