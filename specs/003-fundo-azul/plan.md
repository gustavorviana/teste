# Implementation Plan: Fundo azul claro na dashboard

**Branch**: `003-fundo-azul` | **Date**: 2026-12-08 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/003-fundo-azul/spec.md`, incluindo a Revisão 1

## Summary

O fundo da dashboard depende da largura da janela. Com 768px ou mais, é azul claro (`#dbeafe`) com texto escuro; essa parte já está aplicada em `index.html`. Com até 767px, passa a ser azul marinho (`#1e3a8a`) com texto branco (`#ffffff`); essa é a Revisão 1 e é o que falta fazer.

A mudança que falta é uma só: acrescentar um bloco `@media (max-width: 767px)` no `<style>` de `index.html`. Nada mais na tela muda.

## Technical Context

**Language/Version**: HTML5 e CSS embutido em `<style>`

**Primary Dependencies**: Nenhuma

**Storage**: N/A

**Testing**: Verificação manual no navegador (ver [quickstart.md](./quickstart.md)); o projeto não tem testes automatizados

**Target Platform**: Navegadores atuais, em celular e computador

**Project Type**: Página web estática de arquivo único

**Performance Goals**: N/A

**Constraints**: Só mudam a cor do fundo e, até 767px, a cor do texto (FR-004); o fundo cobre a janela inteira (FR-002); as cores acompanham a largura sem recarregar (FR-006); sem JavaScript

**Scale/Scope**: 1 arquivo, 1 bloco de CSS acrescentado

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

A constituição em `.specify/memory/constitution.md` ainda é o modelo sem preencher, portanto não há princípios nem gates a avaliar. Resultado: passa, antes e depois do desenho.

## Mudança

### Já aplicada (768px ou mais)

As duas declarações de fundo de `index.html` (regras `html` e `body`) já usam `#dbeafe`, e o texto continua em `#1a1a1a`. Essas regras não são tocadas pela Revisão 1.

### A fazer (Revisão 1, até 767px)

Acrescentar, no fim do `<style>` de `index.html`, um bloco `@media (max-width: 767px)` com:

| Regra dentro do bloco | Declaração | Requisito |
|---|---|---|
| `html` | `background: #1e3a8a;` | FR-001, FR-002 |
| `body` | `background: #1e3a8a;` | FR-001, FR-002 |
| `body` | `color: #ffffff;` | FR-003 |

Pontos de atenção:

- O bloco fica depois das regras `html` e `body` existentes. As regras têm a mesma especificidade, então vale a que vem por último.
- O fundo muda em `html` e em `body` juntos, como nas regras base. Se só um mudar, pode sobrar área azul claro quando a janela for maior que o conteúdo, o que quebra o FR-002.
- A troca ao cruzar o limite (FR-006) não exige código: o navegador reavalia a media query ao redimensionar a janela ou girar o aparelho.
- A regra usa a largura da janela, não o tipo de aparelho, como a spec define. A tag `<meta name="viewport">` já existe no arquivo, então no celular a largura considerada é a da tela.

Não muda: o texto da mensagem, a posição da mensagem, o título da aba, as regras base e o resto do arquivo (FR-004).

## Project Structure

### Documentation (this feature)

```text
specs/003-fundo-azul/
├── plan.md              # Este arquivo
├── research.md          # Decisões da Fase 0
├── quickstart.md        # Roteiro de verificação manual
└── tasks.md             # Refeito pelo /speckit-tasks
```

`data-model.md` e `contracts/` não foram gerados: a feature não tem entidades, dados nem interfaces externas.

O `tasks.md` atual é anterior à Revisão 1 e não cobre o bloco para até 767px.

### Source Code (repository root)

```text
index.html               # Único arquivo alterado
```

**Structure Decision**: O projeto é uma página estática de arquivo único na raiz do repositório. A feature altera só `index.html` e não cria arquivos nem pastas de código.

## Complexity Tracking

Sem violações a justificar.
