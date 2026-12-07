# Diagramas Estruturais

## 1. Diagrama de Contexto

```mermaid
flowchart LR
    subgraph Clientes["Clientes"]
        WebUser["Usuário Web"]
        MobileApp["App Mobile"]
        ApiIntegr["Integrações API"]
    end

    subgraph InvenTree["Sistema InvenTree"]
        Proxy["Proxy"]
        Frontend["Frontend React"]
        Backend["Backend Django"]
        Worker["Worker"]
        DB[("Banco de Dados")]
        Cache[("Cache")]
    end

    subgraph External["Sistemas Externos"]
        SSO["SSO / LDAP"]
        Plugins["Fornecedores / Plugins"]
        Services["Email / Armazenamento / Impressoras"]
    end

    WebUser -->|"HTTP/HTTPS"| Proxy
    MobileApp -->|"HTTP/HTTPS"| Proxy
    ApiIntegr -->|"REST API"| Proxy

    Proxy --> Frontend
    Proxy --> Backend

    Frontend -->|"Requisições"| Backend
    Backend --> DB
    Backend --> Cache
    Backend --> Worker

    Backend -->|"Autentica"| SSO
    Backend -->|"Consulta"| Plugins
    Backend -->|"Envia"| Services

    Worker --> DB
    Worker --> Services
```

## 2. Diagrama de Pacotes

```mermaid
flowchart TB
    subgraph Front["Frontend (src/frontend/src)"]
        UI["pages, views, tables, forms e components"]
        ApiFront["states, hooks e api.ts"]
    end

    subgraph Back["Backend (src/backend/InvenTree)"]
        Core["InvenTree e common"]
        Dominio["part, stock, build, order e company"]
        Acesso["users e audit"]
        Ext["plugin, report, machine e importer"]
    end

    UI --> ApiFront
    ApiFront -->|"HTTP / JSON"| Core
    Core --> Dominio
    Core --> Acesso
    Core --> Ext
    Dominio --> Acesso
    Ext --> Dominio
```

## 3. Diagrama de Classes

```mermaid
classDiagram
    direction TB

    class PartCategory {
        +String name
        +TreeForeignKey parent
    }

    class Part {
        +String name
        +String IPN
        +String revision
        +Decimal minimum_stock
    }

    class BomItem {
        +Decimal quantity
        +Boolean optional
        +Boolean validated
    }

    class BomItemSubstitute {
        +ForeignKey bom_item
        +ForeignKey part
    }

    class StockLocation {
        +String name
        +Boolean structural
        +TreeForeignKey parent
    }

    class StockItem {
        +Decimal quantity
        +String batch
        +String serial
        +move()
        +splitStock()
        +merge_stock_items()
    }

    class Order {
        <<abstract>>
        +String reference
        +Int status
    }

    class TransferOrder {
        +ForeignKey take_from
        +ForeignKey destination
    }

    class Group {
        +String name
    }

    class RuleSet {
        +String name
        +Boolean can_view
        +Boolean can_add
        +Boolean can_change
        +Boolean can_delete
        +save()
    }

    class AuditLogEntry {
        +Int action
        +DateTime timestamp
    }

    PartCategory "1" --> "*" Part : classifica
    Part "1" --> "*" BomItem : compõe BOM
    BomItem "1" --> "*" BomItemSubstitute : aceita substituto
    Part "1" --> "*" BomItemSubstitute : alternativa

    Part "1" --> "*" StockItem : estocado em
    StockLocation "1" --> "*" StockItem : armazena
    Order <|-- TransferOrder
    StockLocation "1" --> "*" TransferOrder : origem e destino

    Group "1" --> "*" RuleSet : define papéis
    StockItem "1" ..> "*" AuditLogEntry : gera histórico
```
