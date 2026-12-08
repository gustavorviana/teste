# Research: Fundo azul claro na dashboard

Não há pontos em aberto (nenhum NEEDS CLARIFICATION) no contexto técnico. As decisões abaixo vêm da leitura de `index.html` e da spec.

## Onde trocar a cor

- **Decision**: Trocar `#e5e5e5` por `#dbeafe` nas duas declarações de `background` de `index.html`: a da regra `html` (linha 9) e a da regra `body` (linha 20).
- **Rationale**: Hoje o fundo é definido nos dois lugares. Trocar os dois mantém a estrutura atual e garante que a janela inteira fique azul claro, inclusive a área sem conteúdo (FR-002).
- **Alternatives considered**: Trocar só uma das regras, descartado porque deixa a outra em cinza e pode aparecer área de outra cor. Extrair a cor para uma variável CSS ou para um arquivo `.css` separado, descartado porque o dono pediu o plano mínimo e isso muda mais do que a cor.

## Cor do texto

- **Decision**: Manter o texto em `#1a1a1a`.
- **Rationale**: A spec fixa que a cor do texto não muda (FR-003, FR-004). O texto escuro `#1a1a1a` sobre `#dbeafe` tem contraste alto, bem acima do mínimo de 4,5:1 das WCAG para texto normal.
- **Alternatives considered**: Nenhuma; alterar a cor do texto está fora do escopo.

## Verificação

- **Decision**: Verificação manual no navegador, descrita em `quickstart.md`.
- **Rationale**: O projeto não tem testes automatizados nem ferramenta de build, e a mudança é visual.
- **Alternatives considered**: Adicionar uma ferramenta de teste automatizado, descartado por estar fora do plano mínimo.
