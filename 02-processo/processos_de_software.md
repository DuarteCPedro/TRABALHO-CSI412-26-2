# Processos de Software

## 1. Desenvolvimento Incremental
O projeto evolui aos poucos, entregando melhorias e correções em versões frequentes (da `1.0.0` até a `1.7.2`, quase a cada dois meses), em vez de esperar tudo ficar pronto de uma vez como no modelo em Cascata. O ponto negativo aparece em mudanças muito grandes, como a troca da interface antiga para React, que levou de 2023 (`#5011`) até 2025 (`1.0.0`) e exigiu manter duas interfaces ao mesmo tempo durante a transição.

## 2. Reuso
O InvenTree reaproveita bastante software pronto — Django e Django REST Framework no backend, React e Mantine no frontend, além de um sistema de plugins para adicionar recursos sem mexer no núcleo. Como contrapartida, depender de muitas bibliotecas exige manutenção constante (`494` commits do `dependabot[bot]`), cortes de versões antigas do Python e atenção a correções de segurança em ferramentas externas.

## 3. Manifesto Ágil e XP (e diferença para Scrum e Modelo Spotify)
Na prática, o projeto lembra o Manifesto Ágil e o XP pelas entregas frequentes de software funcionando, melhorias contínuas na organização do código (`#5582`, módulo `pricing`, auditoria global) e checagens automáticas (`github-actions[bot]`). Por outro lado, ele não segue Scrum nem Modelo Spotify à risca: não há *squads*, papéis formais de empresa ou sprints fixas, e sim um modelo *open source* conduzido principalmente por dois mantenedores.
