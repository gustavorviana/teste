# Quickstart: Botão "Entrar" e título na dashboard

**Feature**: `002-botao-entrar` | **Date**: 2026-12-08

Guia para abrir a dashboard e conferir, manualmente, que ela atende à spec. O que a tela deve mostrar está em [contracts/tela-dashboard.md](./contracts/tela-dashboard.md).

## Pré-requisitos

- Um navegador.
- Opcional: Python 3, para servir a pasta localmente. Não há nada para instalar nem compilar.

## Como abrir

Escolha uma das formas:

1. **Direto do arquivo**: abra o `index.html` da raiz do repositório no navegador.
2. **Servidor local**: na raiz do repositório, rode o comando abaixo e acesse `http://localhost:8000/`.

   ```bash
   python3 -m http.server 8000
   ```

## Roteiro de verificação

| # | Passo | Resultado esperado | Cobre |
|---|-------|--------------------|-------|
| 1 | Abrir a dashboard. | O título "Dashboard" aparece no topo, sem nenhuma ação. | FR-009, SC-001 |
| 2 | Observar o centro da tela. | A mensagem "Você não está logado, pois é um convidado." está centralizada, na horizontal e na vertical, e o botão "Entrar" está logo abaixo dela, sem nada entre os dois. | FR-001, FR-002, FR-010 |
| 3 | Procurar o texto sobre o login. | "Login indisponível no momento." não aparece. | FR-003, SC-004 |
| 4 | Clicar em "Entrar". | O texto "Login indisponível no momento." aparece de imediato, logo abaixo do botão, com acento em "indisponível", inicial maiúscula e ponto final. | FR-004, FR-005, SC-002 |
| 5 | Observar o resto da tela depois do clique. | A tela é a mesma: título no topo, mensagem ainda centralizada e no mesmo lugar, botão visível. Nenhuma outra tela ou janela foi aberta e o endereço não mudou. | FR-007, FR-010, SC-005 |
| 6 | Clicar em "Entrar" várias vezes, inclusive bem rápido. | Nada muda: o texto continua visível, uma única vez. | FR-006, SC-003 |
| 7 | Recarregar a página. | A tela volta ao estado inicial, sem o texto sobre o login. | FR-008, SC-004 |
| 8 | Sem usar o mouse, pressionar Tab até o botão ficar em foco e pressionar Enter. Recarregar e repetir com Espaço. | O texto aparece, como no clique. | FR-011 |
| 9 | Clicar em "Entrar" e, em seguida, abrir a dashboard em outra aba. | A nova aba começa sem o texto sobre o login. | FR-008, FR-013 |
| 10 | Conferir a leitura do título, do rótulo do botão e do texto sobre o login. | Os três são lidos sem esforço sobre o fundo cinza claro. | FR-012 |
| 11 | Estreitar a janela até a largura de um celular (ou usar o modo de dispositivo do navegador, por volta de 320 px) e clicar em "Entrar". | Título, mensagem, botão e texto aparecem inteiros e legíveis, sem sobreposição e sem barra de rolagem horizontal. | SC-006 |
| 12 | Reduzir a altura da janela até não caber tudo (por volta de 150 px), com o texto sobre o login visível. | O título não cobre a mensagem, o botão nem o texto; rolando a página, todo o conteúdo é alcançado. Nessa altura a mensagem pode não estar no centro vertical; isso não é falha do FR-010. | Edge case de tela baixa |

A feature está conforme quando os doze passos dão o resultado esperado.

## Observação sobre a 001

O passo 3 do roteiro da 001 (nada além da mensagem na tela) deixa de valer com esta feature. É a pendência registrada na spec: a 001 será revisada depois, na pasta dela.
