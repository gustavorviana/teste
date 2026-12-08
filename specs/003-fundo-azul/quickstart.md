# Quickstart: verificar o fundo azul da dashboard

## Pré-requisitos

- Um navegador atual, com ferramentas de desenvolvedor e modo de dispositivo (para fixar a largura exata da janela).
- O repositório com a mudança da Revisão 1 aplicada em `index.html`.

Não há instalação, build nem servidor: basta abrir `index.html` no navegador.

## Roteiro

### Janela com 768px ou mais

1. **Cor do fundo** (FR-001): abra `index.html` em uma janela larga. O fundo é azul claro. Nas ferramentas de desenvolvedor, o `background-color` calculado de `html` e de `body` é `rgb(219, 234, 254)`, que equivale a `#dbeafe`.
2. **Mensagem** (FR-003): a mensagem "Você não está logado, pois é um convidado." aparece em texto escuro, com `color` calculado `rgb(26, 26, 26)`.

### Janela com até 767px

3. **Cor do fundo** (FR-001): fixe a largura em 375px. O fundo é azul marinho. O `background-color` calculado de `html` e de `body` é `rgb(30, 58, 138)`, que equivale a `#1e3a8a`.
4. **Mensagem** (FR-003): a mensagem aparece em texto branco, com `color` calculado `rgb(255, 255, 255)`, inteira e legível.

### Limite

5. **Limite exato** (FR-001): com 767px de largura, o fundo é azul marinho e o texto é branco. Com 768px, o fundo é azul claro e o texto é escuro. Em cada lado do limite, o contraste entre o texto e o fundo, lido no seletor de cores das ferramentas de desenvolvedor, é de pelo menos 4,5:1 (SC-003): cerca de 10:1 no azul marinho e cerca de 14:1 no azul claro.
6. **Troca sem recarregar** (FR-006): arraste a largura da janela de um lado do limite para o outro, nos dois sentidos. O fundo e o texto trocam de cor sem recarregar a tela.

### Nas duas larguras

7. **Janela inteira** (FR-002): deixe a janela bem mais alta que o conteúdo. A cor de fundo cobre toda a área visível, sem faixa ou borda de outra cor.
8. **Resto da tela** (FR-004): a mensagem tem o mesmo texto e continua centralizada. Não há outro elemento na tela e o título da aba continua "Dashboard".
9. **Recarga** (FR-005): recarregue a página e abra-a de novo. Para a mesma largura, o fundo e o texto têm as mesmas cores.

### Diferença no código

10. **Só o bloco novo** (SC-004): o diff de `index.html` em relação à versão anterior à Revisão 1 mostra só o bloco `@media (max-width: 767px)` acrescentado. As regras base de `html` e `body` não aparecem alteradas.
