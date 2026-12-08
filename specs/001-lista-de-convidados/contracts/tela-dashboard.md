# Contrato de tela: Dashboard (modo convidado)

**Feature**: `001-lista-de-convidados` | **Date**: 2026-12-07

A feature não expõe API. A única interface é a tela da dashboard, e este é o contrato dela.

## Endereço

- A dashboard abre na raiz (`/`), servida pelo arquivo `index.html` da raiz do repositório.
- Não exige identificação, parâmetro nem ação da pessoa (FR-001, SC-003).

## Conteúdo visível

- A tela exibe a mensagem abaixo, que é o único elemento visível entregue por esta feature (FR-002).

  ```text
  Você não está logado, pois é um convidado.
  ```

- A mensagem é reproduzida caractere por caractere: inicial maiúscula, acento em "Você" e "está", vírgula depois de "logado" e ponto final (FR-002, SC-001).
- Além da mensagem, a tela só pode exibir o título "Dashboard", o botão "Entrar" e o texto "Login indisponível no momento.". Esses três elementos são definidos e entregues pela 002-botao-entrar; este contrato apenas os admite (FR-003, SC-002).
- Nada mais aparece na tela: sem menu, link, imagem, rodapé, outro botão ou outra explicação (FR-003).
- Fora o botão "Entrar" e o texto "Login indisponível no momento.", a tela não oferece cadastro, formulário de identificação nem outra forma de entrar (FR-005).

## Aparência

- Mensagem centralizada na tela, na horizontal e na vertical.
- Fundo cinza claro `#e5e5e5`, cobrindo a janela inteira, e não branco (FR-006, SC-005).
- Texto escuro `#1a1a1a`, legível sobre o fundo, na fonte padrão do sistema.
- Em telas estreitas a mensagem quebra linha e continua inteira e legível, sem barra de rolagem horizontal.

## Fora da tela

- Título da aba do navegador (`<title>`): `Dashboard`. É distinto do título "Dashboard" visível na tela, admitido pela FR-003 e definido pela 002.
- Idioma do documento: `pt-BR`. Codificação: UTF-8.

## Comportamento

- A tela é a mesma para toda pessoa e em toda abertura ou recarga (FR-004, SC-004).
- A página não executa JavaScript, não referencia recursos externos e não grava nada no navegador.
