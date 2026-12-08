# Research: Botão "Entrar" e título na dashboard

**Feature**: `002-botao-entrar` | **Date**: 2026-12-08

A stack vem da 001: página estática em um único `index.html`. O dono pediu o plano mais simples possível, com tudo no `index.html` e JavaScript embutido só para o clique (item 1), e delegou as demais escolhas às recomendações do plano (itens 2 a 7). Não resta nenhum item NEEDS CLARIFICATION.

## 1. Onde fica o código

- **Decision**: Tudo no `index.html` da raiz, com um bloco `<script>` embutido no fim do `<body>`, usado só para o clique. Decisão do dono.
- **Rationale**: O comportamento novo é uma única ação. Um arquivo só continua abrindo direto no navegador, sem servidor nem build.
- **Alternatives considered**:
  - Arquivo `.js` separado: mais um arquivo para uma linha de lógica.
  - Atributo `onclick` no botão: funciona, mas mistura lógica na marcação; o bloco `<script>` deixa o comportamento em um lugar só.
  - Sem JavaScript, com `<details>` ou caixa de seleção e CSS: `<details>` esconde o texto no segundo clique, o que fere o FR-006, e a caixa de seleção não é um botão.

## 2. Como o texto aparece

- **Decision**: O texto "O login ainda não está disponível." já está no HTML, com o atributo `hidden`. O clique faz `hidden = false`.
- **Rationale**: A operação é idempotente, então qualquer número de cliques deixa o texto visível exatamente uma vez (FR-006, SC-003). O texto fica escrito no HTML, onde a grafia é fácil de conferir (FR-004). Nada é gravado, então recarregar volta ao estado inicial (FR-008).
- **Alternatives considered**:
  - Criar o elemento por script a cada clique: exigiria uma checagem para não duplicar.
  - Alternar uma classe CSS: equivalente, com mais uma regra de estilo.
  - `alert()`: abre uma janela, o que o FR-007 proíbe, e o texto não fica abaixo do botão.

## 3. Elemento do botão

- **Decision**: `<button type="button">` nativo.
- **Rationale**: Já recebe foco e responde a Enter e Espaço, o que atende ao FR-011 sem código. `type="button"` deixa explícito que ele não envia formulário.
- **Alternatives considered**: `<a>` ou `<div>` com clique, que pediriam código extra para teclado e sugeririam navegação (FR-007).

## 4. Elemento do título

- **Decision**: `<h1>` com o texto "Dashboard".
- **Rationale**: É o título da tela, e a página não tinha nenhum cabeçalho. O `<title>` da aba continua como está; ele não faz parte da spec.
- **Alternatives considered**: `<header>` com um `<p>`, que perde o significado de título sem ganho algum.

## 5. Layout

- **Decision**: O `<body>` vira uma grade de três linhas, `1fr auto 1fr`: título na primeira, mensagem na do meio, botão e texto sobre o login agrupados na terceira.
- **Rationale**: As linhas de cima e de baixo têm a mesma altura, então a mensagem fica no centro vertical exato da tela (FR-010) e não se desloca quando o texto aparece. Em tela baixa as linhas crescem até caber o conteúdo e a página rola, sem sobreposição (SC-006).
- **Alternatives considered**:
  - Título com posição absoluta ou fixa: em tela baixa ele cobriria a mensagem.
  - Coluna flex centralizando mensagem, botão e texto juntos: a mensagem sairia do centro e subiria a cada clique.

## 6. Cores e estilo

- **Decision**: Título e texto sobre o login em `#1a1a1a`. Botão com fundo `#1a1a1a`, texto `#e5e5e5`, sem borda, cantos levemente arredondados e a fonte da página. O indicador de foco padrão do navegador é mantido.
- **Rationale**: São as duas cores que a tela já usa, com contraste acima de 13:1 nos dois sentidos (FR-012). O botão escuro se destaca do fundo cinza; o botão padrão do navegador é cinza claro e se confundiria com ele.
- **Alternatives considered**: Botão padrão do navegador, pelo motivo acima; uma cor de destaque nova, que a spec não pede.

## 7. Verificação

- **Decision**: Verificação manual, seguindo o roteiro de [quickstart.md](./quickstart.md).
- **Rationale**: Mesmo critério da 001. O roteiro cobre todos os cenários de aceite sem adicionar dependências.
- **Alternatives considered**: Teste automatizado com Playwright, descartado por exigir Node e dependências que o resto do projeto não usa.

## Cuidados técnicos decorrentes das decisões

- **`hidden` e CSS**: uma regra de CSS que defina `display` no texto sobre o login anula o atributo `hidden`. A regra atual de `p` não define `display` e deve continuar assim.
- **Posição do script**: o bloco `<script>` fica no fim do `<body>`, depois do botão, para que o botão já exista quando o tratador é registrado.
- **Acentuação**: o arquivo continua em UTF-8, para "não", "está" e "disponível" (FR-004).
- **Conflito com a 001**: o contrato e o plano da 001 dizem que a página não executa JavaScript. Entra na pendência já aceita pelo dono na spec; a 001 é revisada depois, na pasta dela.
