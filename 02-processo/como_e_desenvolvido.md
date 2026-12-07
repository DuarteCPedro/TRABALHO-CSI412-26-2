# Como o Software é Desenvolvido

## Quem mantém o projeto
O histórico sem merges lista `194` nomes de autores, mas o desenvolvimento é concentrado em dois mantenedores principais: **Oliver Walters** (`11.138` commits, somando `Oliver` e `Oliver Walters`) e **Matthias Mair** (`3.057` commits, somando `Matthias` e `Matthias Mair`). Juntos, eles somam cerca de **88%** dos commits sem merge, enquanto a comunidade contribui com correções, melhorias pontuais e traduções.

## Práticas observadas
- **Mudanças via Pull Requests:** os commits costumam trazer o número do PR na mensagem (como `#5011`, `#5582` e `#13262`), facilitando rastrear cada alteração.
- **Releases frequentes e registradas:** a partir da `1.0.0`, novas versões saem com regularidade e têm suas novidades e mudanças registradas no `CHANGELOG.md`.
- **Automação com bots:** o `dependabot[bot]` (`494` commits) mantém dependências atualizadas e o `github-actions[bot]` (`450` commits) apoia testes e checagens automáticas via `.github/workflows`.
- **Traduções contínuas:** os arquivos em `locale/` recebem atualizações frequentes da comunidade para manter o sistema em vários idiomas.
