# Contrato de tela: Dashboard (modo convidado)

**Feature**: `001-lista-de-convidados` | **Date**: 2026-12-07

A feature não expõe API. A única interface é a tela da dashboard, e este é o contrato dela.

## Endereço

- A dashboard abre na raiz (`/`), servida pelo arquivo `index.html` da raiz do repositório.
- Não exige identificação, parâmetro nem ação da pessoa (FR-001, SC-003).

## Conteúdo visível

- Exatamente um elemento visível: um texto com a mensagem abaixo (FR-003, SC-002).

  ```text
  Você não está logado, pois é um convidado.
  ```

- A mensagem é reproduzida caractere por caractere: inicial maiúscula, acento em "Você" e "está", vírgula depois de "logado" e ponto final (FR-002, SC-001).
- Nada mais aparece na tela: sem título, menu, botão, link, imagem, rodapé ou explicação adicional (FR-003).
- Nenhuma forma de entrar, cadastrar-se ou se identificar, nem menção a isso (FR-005).

## Aparência

- Mensagem centralizada na tela, na horizontal e na vertical.
- Fundo cinza claro `#e5e5e5`, cobrindo a janela inteira, e não branco (FR-006, SC-005).
- Texto escuro `#1a1a1a`, legível sobre o fundo, na fonte padrão do sistema.
- Em telas estreitas a mensagem quebra linha e continua inteira e legível, sem barra de rolagem horizontal.

## Fora da tela

- Título da aba do navegador: `Dashboard`.
- Idioma do documento: `pt-BR`. Codificação: UTF-8.

## Comportamento

- A tela é a mesma para toda pessoa e em toda abertura ou recarga (FR-004, SC-004).
- A página não executa JavaScript, não faz requisições além do próprio documento e não grava nada no navegador.
