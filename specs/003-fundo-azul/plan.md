# Implementation Plan: Fundo azul claro na dashboard

**Branch**: `003-fundo-azul` | **Date**: 2026-12-08 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/003-fundo-azul/spec.md`

## Summary

O fundo da dashboard passa de cinza claro (`#e5e5e5`) para azul claro (`#dbeafe`). A mudança é uma só: trocar a cor de fundo em `index.html`, nos dois lugares em que ela é definida. Nada mais na tela muda.

## Technical Context

**Language/Version**: HTML5 e CSS embutido em `<style>`

**Primary Dependencies**: Nenhuma

**Storage**: N/A

**Testing**: Verificação manual no navegador (ver [quickstart.md](./quickstart.md)); o projeto não tem testes automatizados

**Target Platform**: Navegadores atuais, em celular e computador

**Project Type**: Página web estática de arquivo único

**Performance Goals**: N/A

**Constraints**: A única diferença visível deve ser a cor do fundo (FR-004); o fundo deve cobrir a janela inteira (FR-002)

**Scale/Scope**: 1 arquivo, 2 linhas alteradas

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

A constituição em `.specify/memory/constitution.md` ainda é o modelo sem preencher, portanto não há princípios nem gates a avaliar. Resultado: passa, antes e depois do desenho.

## Mudança

Em `index.html`, trocar `#e5e5e5` por `#dbeafe` nas duas declarações de fundo:

| Local | Hoje | Depois |
|---|---|---|
| `index.html:9` (regra `html`) | `background: #e5e5e5;` | `background: #dbeafe;` |
| `index.html:20` (regra `body`) | `background: #e5e5e5;` | `background: #dbeafe;` |

As duas linhas mudam juntas. Se só uma mudar, pode sobrar área cinza quando a janela for maior que o conteúdo, o que quebra o FR-002.

Não muda: o texto da mensagem, a cor do texto (`#1a1a1a`), a posição da mensagem, o título da aba e o resto do arquivo (FR-003, FR-004).

## Project Structure

### Documentation (this feature)

```text
specs/003-fundo-azul/
├── plan.md              # Este arquivo
├── research.md          # Decisões da Fase 0
├── quickstart.md        # Roteiro de verificação manual
└── tasks.md             # Criado pelo /speckit-tasks
```

`data-model.md` e `contracts/` não foram gerados: a feature não tem entidades, dados nem interfaces externas.

### Source Code (repository root)

```text
index.html               # Único arquivo alterado
```

**Structure Decision**: O projeto é uma página estática de arquivo único na raiz do repositório. A feature altera só `index.html` e não cria arquivos nem pastas de código.

## Complexity Tracking

Sem violações a justificar.
