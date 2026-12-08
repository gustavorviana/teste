# Quickstart: Modo convidado na dashboard

**Feature**: `001-lista-de-convidados` | **Date**: 2026-12-07

Guia para abrir a dashboard e conferir, manualmente, que ela atende à spec. O que a tela deve mostrar está em [contracts/tela-dashboard.md](./contracts/tela-dashboard.md).

## Pré-requisitos

- Um navegador.
- Python 3, para servir a pasta localmente. Não há nada para instalar nem compilar.

## Como abrir

A verificação usa as duas formas abaixo, e o roteiro é executado em cada uma delas (T004):

1. **Direto do arquivo**: abra o `index.html` da raiz do repositório no navegador.
2. **Servidor local**: na raiz do repositório, rode o comando abaixo e acesse `http://localhost:8000/`.

   ```bash
   python3 -m http.server 8000
   ```

## Roteiro de verificação

| # | Passo | Resultado esperado | Cobre |
|---|-------|--------------------|-------|
| 1 | Abrir a dashboard. | A mensagem aparece de imediato, sem nenhuma ação. | FR-001, SC-003 |
| 2 | Ler a mensagem e comparar com o texto do contrato. | O texto é exatamente "Você não está logado, pois é um convidado.", com acentos, inicial maiúscula e ponto final. | FR-002, SC-001 |
| 3 | Observar o resto da tela. | Além da mensagem, a tela tem no máximo o título "Dashboard", o botão "Entrar" e o texto "Login indisponível no momento." (elementos definidos pela 002-botao-entrar, que podem ainda não estar na tela). Não há menu, link, imagem nem qualquer outro elemento. | FR-003, FR-005, SC-002 |
| 4 | Conferir a posição e o fundo, de preferência ao lado de uma janela de fundo branco. | Mensagem centralizada. O fundo é cinza claro em toda a janela, visivelmente distinto do branco, e o texto escuro é lido sem esforço. | FR-006, SC-005 |
| 5 | Olhar a aba do navegador. | O título da aba é "Dashboard". | Contrato de tela |
| 6 | Recarregar a página e abri-la em outra aba ou janela anônima. | A mesma mensagem, sem variação. | FR-004, SC-004 |
| 7 | Estreitar a janela até a largura de um celular (ou usar o modo de dispositivo do navegador, por volta de 320 px). | A mensagem continua inteira e legível, sem barra de rolagem horizontal, e a tela continua sem conteúdo além dela e dos elementos definidos pela 002. | Edge case de tamanhos de tela |

A feature está conforme quando os sete passos dão o resultado esperado nas duas formas de abertura.
