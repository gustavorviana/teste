# Contrato de tela: Dashboard (título e botão "Entrar")

**Feature**: `002-botao-entrar` | **Date**: 2026-12-08

A feature não expõe API. A única interface é a tela da dashboard. Este contrato descreve o que a 002 acrescenta à tela da 001; nos pontos em que os dois contratos divergem, vale este (pendência registrada na spec).

## Endereço

- O mesmo da 001: a raiz (`/`), servida pelo `index.html` da raiz do repositório, sem identificação, parâmetro nem ação da pessoa.

## Conteúdo visível

De cima para baixo (SC-005):

| # | Elemento | Texto exato | Visível |
|---|----------|-------------|---------|
| 1 | Título | `Dashboard` | Sempre (FR-009) |
| 2 | Mensagem do modo convidado | `Você não está logado, pois é um convidado.` | Sempre (definida na 001) |
| 3 | Botão | `Entrar` | Sempre (FR-001) |
| 4 | Texto sobre o login | `O login ainda não está disponível.` | Só depois do clique (FR-003, FR-004) |

- Os textos são reproduzidos caractere por caractere: iniciais maiúsculas, acentos em "não", "está" e "disponível", e ponto final no texto sobre o login.
- Não há outro elemento entre a mensagem e o botão (FR-002) nem entre o botão e o texto sobre o login (FR-005).
- O texto sobre o login aparece no máximo uma vez (FR-006, SC-003).

## Aparência

- O título fica no topo da tela, centralizado na horizontal.
- A mensagem do modo convidado fica centralizada na tela, na horizontal e na vertical, antes e depois do clique (FR-010). Isso vale enquanto o conteúdo cabe na janela; em tela baixa demais para caber tudo, a mensagem pode sair do centro vertical e vale só a regra de tela baixa abaixo (nada se sobrepõe e tudo é alcançável pela rolagem).
- O botão e o texto sobre o login ficam logo abaixo da mensagem, centralizados na horizontal.
- Tamanhos: o título tem o dobro do tamanho base da página, em negrito (padrão do `<h1>`), e é o maior elemento da tela. A mensagem, o rótulo do botão e o texto sobre o login têm o tamanho base da página, em peso normal.
- Fundo cinza claro `#e5e5e5`, como na 001. Título, mensagem e texto sobre o login em `#1a1a1a`. Botão com fundo `#1a1a1a` e rótulo `#e5e5e5` (FR-012).
- Em telas estreitas os textos quebram linha, sem barra de rolagem horizontal. Em telas baixas a página rola na vertical; nenhum elemento cobre outro (SC-006).

## Comportamento

| Situação | Resultado |
|----------|-----------|
| Abrir ou recarregar a página | Título, mensagem e botão visíveis; texto sobre o login oculto (FR-003, FR-008) |
| Clicar em "Entrar" | O texto sobre o login aparece logo abaixo do botão, de imediato (FR-004, FR-005) |
| Clicar de novo, uma ou mais vezes | Nada muda (FR-006) |
| Focar o botão e pressionar Enter ou Espaço | O mesmo resultado do clique (FR-011) |

- O clique não muda de tela, não abre janela, não pede dados e não identifica a pessoa (FR-007).
- A página executa um único script embutido, que só revela o texto sobre o login. Ela não faz requisições além do próprio documento e não grava nada no navegador.
- A tela e o comportamento são os mesmos para toda pessoa (FR-013).

## Fora da tela

- Sem mudança: título da aba `Dashboard`, idioma `pt-BR`, codificação UTF-8.
- Fora do escopo, por decisão do dono: anúncio do texto sobre o login por leitor de tela.
