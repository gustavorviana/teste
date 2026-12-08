# Quickstart: verificar o fundo azul claro

## Pré-requisitos

- Um navegador atual.
- O repositório na branch `003-fundo-azul`, com a mudança aplicada em `index.html`.

Não há instalação, build nem servidor: basta abrir `index.html` no navegador.

## Roteiro

1. **Cor do fundo** (FR-001): abra `index.html`. O fundo é azul claro. Nas ferramentas de desenvolvedor, o `background-color` calculado de `html` e de `body` é `rgb(219, 234, 254)`, que equivale a `#dbeafe`.
2. **Janela inteira** (FR-002): redimensione a janela para uma largura de celular e para uma de computador, e deixe a janela bem mais alta que o conteúdo. O azul claro cobre toda a área visível, sem faixa ou borda de outra cor.
3. **Mensagem** (FR-003, FR-004): a mensagem "Você não está logado, pois é um convidado." aparece em texto escuro, centralizada, inteira e legível. Não há outro elemento na tela e o título da aba continua "Dashboard".
4. **Recarga** (FR-005): recarregue a página e abra-a de novo. O fundo continua o mesmo azul claro.
5. **Diferença única** (SC-004): rode `git diff main -- index.html`. O diff mostra só as duas linhas de `background`, de `#e5e5e5` para `#dbeafe`.
