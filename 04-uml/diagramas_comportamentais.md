# Diagramas Comportamentais

## 1. Diagrama de Atividades — Transferência de Estoque

```mermaid
flowchart TD
    Inicio(["Início: Solicita transferência"]) --> Envia["Envia itens, quantidade e destino"]
    Envia --> ValQtd{"Quantidade > 0?"}

    ValQtd -->|"Não"| ErroQtd["Erro 400: Quantidade inválida"]
    ErroQtd --> FimErro(["Fim: Operação recusada"])

    ValQtd -->|"Sim"| ValLoc{"Destino não estrutural?"}
    ValLoc -->|"Não"| ErroLoc["Erro 400: Local estrutural"]
    ErroLoc --> FimErro

    ValLoc -->|"Sim"| ValDisp{"Item em estoque?"}
    ValDisp -->|"Não"| ErroDisp["Erro 400: Item indisponível"]
    ErroDisp --> FimErro

    ValDisp -->|"Sim"| DecMerge{"Mesclar lote compatível?"}

    DecMerge -->|"Sim"| Mescla["Divide se preciso e mescla lote"]
    DecMerge -->|"Não"| DecParcial{"Quantidade < saldo?"}

    DecParcial -->|"Sim"| Divide["Divide lote (splitStock)"]
    DecParcial -->|"Não"| MoveTotal["Move item inteiro (move)"]

    Mescla --> Salva["Salva no banco e registra auditoria"]
    Divide --> Salva
    MoveTotal --> Salva

    Salva --> FimOk(["Fim: Transferência concluída"])
```

## 2. Diagrama de Sequência — Leitura de Código de Barras

```mermaid
sequenceDiagram
    actor Estoquista
    participant Handler as ScanInputHandler
    participant API as BarcodeScan
    participant Plugins as Plugins de Barcode
    participant DB as Banco de Dados

    Estoquista->>Handler: Lê código (câmera ou leitor)
    Handler->>API: POST /api/barcode/ { barcode }

    loop Consulta plugins ativos
        API->>Plugins: scan(barcode, user)
        Plugins-->>API: Resultado ou vazio
    end

    alt Código não reconhecido
        API->>DB: Salva falha (BarcodeScanResult)
        API-->>Handler: HTTP 400 (Sem correspondência)
        Handler-->>Estoquista: Exibe mensagem de erro
    else Código reconhecido
        API->>DB: Salva sucesso (BarcodeScanResult)
        API-->>Handler: HTTP 200 (Dados do item)
        Handler->>Handler: Verifica permissão de visualização
        Handler-->>Estoquista: Abre tela do item
    end
```
