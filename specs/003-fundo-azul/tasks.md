---

description: "Lista de tarefas da feature 003-fundo-azul"
---

# Tasks: Fundo azul claro na dashboard

**Input**: Documentos de `/specs/003-fundo-azul/` (spec.md, plan.md, research.md, quickstart.md, checklists/)

**Prerequisites**: plan.md, spec.md

**Tests**: O projeto não tem testes automatizados e a spec não pede nenhum. A verificação é manual, pelo roteiro do `quickstart.md`.

**Organization**: Uma só user story (US1, P1). A feature altera apenas `index.html`, em duas linhas.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Pode rodar em paralelo (arquivos diferentes ou só leitura, sem dependência de tarefa incompleta)
- **[Story]**: A user story da tarefa (US1)
- Os caminhos de arquivo são relativos à raiz do repositório

---

## Phase 1: Setup (Shared Infrastructure)

Sem tarefas. O projeto é uma página estática de arquivo único, sem dependências, build nem servidor.

---

## Phase 2: Foundational (Blocking Prerequisites)

Sem tarefas. Não há pré-requisito bloqueante, e a constituição em `.specify/memory/constitution.md` ainda é o modelo sem preencher, sem gates.

---

## Phase 3: User Story 1 - Ver a dashboard com fundo azul claro (Priority: P1) 🎯 MVP

**Goal**: O fundo da dashboard passa de `#e5e5e5` para `#dbeafe`, cobre a janela inteira e nada mais na tela muda.

**Independent Test**: Abrir `index.html` e conferir que o fundo é `#dbeafe` em toda a janela e que a única diferença para antes é a cor do fundo.

### Implementation for User Story 1

- [X] T001 [US1] Em `index.html:9`, na regra `html`, trocar `background: #e5e5e5;` por `background: #dbeafe;` (FR-001, FR-002)
- [X] T002 [US1] Em `index.html:20`, na regra `body`, trocar `background: #e5e5e5;` por `background: #dbeafe;` (FR-001, FR-002; depende de T001, mesmo arquivo)

> T001 e T002 mudam juntas. Se só uma mudar, pode sobrar área cinza quando a janela for maior que o conteúdo (FR-002). Não alterar o texto da mensagem, a cor do texto (`#1a1a1a`), a posição, o título da aba nem o resto de `index.html` (FR-003, FR-004).

### Verification for User Story 1 (manual, roteiro do `quickstart.md`)

- [X] T003 [P] [US1] Cor do fundo (FR-001): abrir `index.html` e conferir, nas ferramentas de desenvolvedor, que o `background-color` calculado de `html` e de `body` é `rgb(219, 234, 254)`
- [X] T004 [P] [US1] Janela inteira (FR-002): abrir `index.html` em largura de celular e de computador, com a janela bem mais alta e mais larga que o conteúdo, e conferir que não há faixa nem borda de outra cor
- [X] T005 [P] [US1] Mensagem (FR-003, FR-004): em `index.html`, conferir que "Você não está logado, pois é um convidado." aparece em texto escuro, centralizada, inteira e legível, sem outro elemento na tela, e que o título da aba continua "Dashboard"
- [X] T006 [P] [US1] Recarga (FR-005): recarregar `index.html` e abri-lo de novo, e conferir que o fundo continua `#dbeafe`
- [X] T007 [P] [US1] Diferença única (SC-004): rodar `git diff main -- index.html` e conferir que o diff mostra só as duas linhas de `background`, de `#e5e5e5` para `#dbeafe`

**Checkpoint**: A User Story 1 está completa e verificável sozinha.

---

## Phase 4: Polish & Cross-Cutting Concerns

Sem tarefas. A feature não cria documentação nem código além da edição em `index.html`.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup e Foundational**: vazias, nada a esperar.
- **User Story 1**: pode começar de imediato.

### Within User Story 1

- T001 e T002 vêm primeiro e em sequência (mesmo arquivo).
- T003 a T007 dependem de T001 e T002 e são independentes entre si.

### Parallel Opportunities

- T003 a T007 são verificações de leitura e podem rodar em paralelo.
- Não há paralelismo entre T001 e T002.

---

## Parallel Example: User Story 1

```text
# Depois de T001 e T002, rodar as verificações juntas:
Task: "Cor do fundo em index.html (rgb(219, 234, 254))"
Task: "Janela inteira em index.html (celular e computador)"
Task: "Mensagem em index.html (texto escuro, título da aba)"
Task: "Recarga de index.html"
Task: "git diff main -- index.html"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Fazer T001 e T002 juntas em `index.html`.
2. Rodar T003 a T007.
3. **Parar e validar**: a única diferença visível é a cor do fundo.

### Incremental Delivery

Há uma só story, e ela é o MVP inteiro. Não há entregas posteriores.

---

## Notes

- Gate do checklist: `checklists/visual.md` tem os 11 itens (CHK001 a CHK011) desmarcados. O `/speckit-implement` lê o estado dos checkboxes como gate, então o dono precisa revisá-los e marcá-los, ou aceitar seguir com eles em aberto.
- A feature muda um comportamento já entregue (o fundo cinza claro da 001-lista-de-convidados, hoje `#e5e5e5`). A seção `## Substituições` da spec declara o que é substituído. Não há tarefa para isso, porque a spec da 001 não é alterada.
- Fazer commit depois de T001 e T002, ou ao fim da verificação.

---

## Phase 5: Convergence

- [X] T008 [US1] Abrir `index.html` num navegador, em largura de celular e de computador, com a janela bem mais alta e mais larga que o conteúdo, e conferir que o fundo `#dbeafe` cobre a janela inteira, sem faixa nem borda de outra cor; a conferência anterior foi só por leitura do código (`index.html:9` e `index.html:13-15`), sem navegador, per T004 / FR-002 (partial)
