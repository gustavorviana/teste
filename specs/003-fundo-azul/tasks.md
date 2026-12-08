---

description: "Lista de tarefas da feature 003-fundo-azul"
---

# Tasks: Fundo azul na dashboard

**Input**: Documentos de `/specs/003-fundo-azul/` (spec.md, plan.md, research.md, quickstart.md, checklists/)

**Prerequisites**: plan.md, spec.md

**Tests**: O projeto não tem testes automatizados e a spec não pede nenhum. A verificação é manual, pelo roteiro do `quickstart.md`.

**Organization**: Uma só user story (US1, P1). A feature altera apenas `index.html`: duas linhas de `background` (azul claro, a partir de 768px, Phase 3) e um bloco `@media (max-width: 767px)` (azul marinho e texto branco, até 767px, Phase 6 - Revisão 1).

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

## Phase 3: User Story 1 - Ver a dashboard com fundo azul (Priority: P1) 🎯 MVP

**Goal**: Com 768px ou mais de largura, o fundo da dashboard passa de `#e5e5e5` para `#dbeafe`, cobre a janela inteira e nada mais na tela muda. Até 767px, o fundo é azul marinho `#1e3a8a` e o texto é branco `#ffffff` (Phase 6 - Revisão 1).

**Independent Test**: Abrir `index.html` em uma janela com 768px ou mais e conferir que o fundo é `#dbeafe` em toda a janela, com texto escuro. Abrir em uma janela com até 767px e conferir que o fundo é `#1e3a8a` em toda a janela, com texto branco `#ffffff`. Conferir que nada mais mudou na tela.

> Estado desta fase: T001 a T008 cobrem janelas com 768px ou mais e valem como estavam. As tarefas para até 767px estão na Phase 6 (Revisão 1).

### Implementation for User Story 1

- [X] T001 [US1] Em `index.html:9`, na regra `html`, trocar `background: #e5e5e5;` por `background: #dbeafe;` (FR-001, FR-002)
- [X] T002 [US1] Em `index.html:20`, na regra `body`, trocar `background: #e5e5e5;` por `background: #dbeafe;` (FR-001, FR-002; depende de T001, mesmo arquivo)

> T001 e T002 mudam juntas. Se só uma mudar, pode sobrar área cinza quando a janela for maior que o conteúdo (FR-002). Não alterar o texto da mensagem, a cor do texto (`#1a1a1a`), a posição, o título da aba nem o resto de `index.html` (FR-003, FR-004).

### Verification for User Story 1 (manual, roteiro do `quickstart.md`)

- [X] T003 [P] [US1] Cor do fundo (FR-001): abrir `index.html` e conferir, nas ferramentas de desenvolvedor, que o `background-color` calculado de `html` e de `body` é `rgb(219, 234, 254)`
- [X] T004 [P] [US1] Janela inteira (FR-002), a partir de 768px: abrir `index.html` em janelas com 768px ou mais de largura, com a janela bem mais alta e mais larga que o conteúdo, e conferir que não há faixa nem borda de outra cor (até 767px, ver T012)
- [X] T005 [P] [US1] Mensagem (FR-003, FR-004), a partir de 768px: em `index.html`, em janela com 768px ou mais, conferir que "Você não está logado, pois é um convidado." aparece em texto escuro, centralizada, inteira e legível, sem outro elemento na tela, e que o título da aba continua "Dashboard" (até 767px, ver T010 e T014)
- [X] T006 [P] [US1] Recarga (FR-005): recarregar `index.html` e abri-lo de novo, e conferir que o fundo continua `#dbeafe`
- [X] T007 [P] [US1] Diferença única (SC-004), antes da Revisão 1: rodar `git diff main -- index.html` e conferir que o diff mostra só as duas linhas de `background`, de `#e5e5e5` para `#dbeafe`; depois da T009 o diff passa a incluir também o bloco `@media`, conferido na T015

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

### Revisão 1 (Phase 6)

- T009 vem depois de T001 e T002, no mesmo arquivo, e antes de T010 a T015.
- T010 a T015 dependem de T009 e são independentes entre si.

### Parallel Opportunities

- T003 a T007 são verificações de leitura e podem rodar em paralelo.
- Não há paralelismo entre T001 e T002.
- T010 a T015 são verificações de leitura e podem rodar em paralelo depois de T009.

---

## Parallel Example: User Story 1

```text
# Depois de T001 e T002, rodar as verificações juntas:
Task: "Cor do fundo em index.html (rgb(219, 234, 254))"
Task: "Janela inteira em index.html (celular e computador)"
Task: "Mensagem em index.html (texto escuro, título da aba)"
Task: "Recarga de index.html"
Task: "git diff main -- index.html"

# Depois de T009 (Revisão 1), rodar as verificações juntas:
Task: "Fundo e texto até 767px em index.html (375px de largura)"
Task: "Limite exato de 767px e 768px"
Task: "Troca de largura sem recarregar"
Task: "Janela mais alta que o conteúdo, nas duas larguras"
Task: "Resto da tela e recarga nas duas larguras"
Task: "Diff de index.html só com o bloco @media"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Fazer T001 e T002 juntas em `index.html`.
2. Rodar T003 a T007.
3. **Parar e validar** (768px ou mais): a única diferença visível é a cor do fundo.

### Incremental Delivery

Há uma só story, e ela é o MVP inteiro. A Revisão 1 (Phase 6) a completa para até 767px:

1. Fazer T009 em `index.html`, depois das regras base.
2. Rodar T010 a T015.
3. **Parar e validar**: até 767px, fundo azul marinho e texto branco; a partir de 768px, a tela segue idêntica à de antes da Revisão 1.

---

## Notes

- Gate do checklist: `checklists/visual.md` tem os 19 itens (CHK001 a CHK019) desmarcados. O `/speckit-implement` lê o estado dos checkboxes como gate, então o dono precisa revisá-los e marcá-los, ou aceitar seguir com eles em aberto.
- A feature muda um comportamento já entregue (o fundo cinza claro da 001-lista-de-convidados, hoje `#e5e5e5`). A seção `## Substituições` da spec declara o que é substituído. Não há tarefa para isso, porque a spec da 001 não é alterada.
- Fazer commit depois de T001 e T002, ou ao fim da verificação.
- Pendência de revisão da spec, sem tarefa: CHK013 (larguras fracionárias entre 767px e 768px, como 767,5px com zoom) e CHK018 (critério mensurável do FR-006). As verificações da Revisão 1 ficam em 767px e 768px exatos.

---

## Phase 5: Convergence

- [X] T008 [US1] Abrir `index.html` num navegador, em janelas com 768px ou mais de largura, com a janela bem mais alta e mais larga que o conteúdo, e conferir que o fundo `#dbeafe` cobre a janela inteira, sem faixa nem borda de outra cor; a conferência anterior foi só por leitura do código (`index.html:9` e `index.html:13-15`), sem navegador, per T004 / FR-002 (partial); até 767px, ver T012

---

## Phase 6: Revisão 1

**Goal**: Até 767px de largura, o fundo é azul marinho `#1e3a8a` e a mensagem aparece em texto branco `#ffffff`. A partir de 768px nada muda: fundo `#dbeafe` e texto `#1a1a1a`.

**Independent Test**: Abrir `index.html` com 375px de largura e conferir fundo `#1e3a8a` em toda a janela e texto `#ffffff`; abrir com 768px ou mais e conferir fundo `#dbeafe` e texto escuro.

### Implementation for Revisão 1

- [ ] T009 [US1] Em `index.html`, no fim do `<style>` (depois das regras `html`, `body` e `p`), acrescentar um bloco `@media (max-width: 767px)` com `html { background: #1e3a8a; }` e `body { background: #1e3a8a; color: #ffffff; }` (FR-001, FR-002, FR-003, FR-006). Mudar o fundo de `html` e de `body` juntos, para não sobrar área azul claro. Não usar JavaScript nem `!important`, não alterar as regras base nem o resto do arquivo (FR-004)

### Verification for Revisão 1 (manual, roteiro do `quickstart.md`)

- [ ] T010 [P] [US1] Até 767px (FR-001, FR-003): abrir `index.html` com 375px de largura e conferir, nas ferramentas de desenvolvedor, que o `background-color` calculado de `html` e de `body` é `rgb(30, 58, 138)` e o `color` do texto é `rgb(255, 255, 255)`, com a mensagem inteira e legível
- [ ] T011 [P] [US1] Limite exato (FR-001): em `index.html`, com 767px de largura o fundo é azul marinho `#1e3a8a` e o texto é branco; com 768px o fundo é azul claro `#dbeafe` e o texto é `rgb(26, 26, 26)`. Contraste (SC-003): em cada lado do limite, conferir no seletor de cores das ferramentas de desenvolvedor que o contraste entre o texto e o fundo é de pelo menos 4,5:1
- [ ] T012 [P] [US1] Janela inteira (FR-002): abrir `index.html` com 375px e com 768px ou mais, deixando a janela bem mais alta que o conteúdo, e conferir que a cor de fundo de cada largura cobre toda a área visível, sem faixa nem borda de outra cor
- [ ] T013 [P] [US1] Troca sem recarregar (FR-006): com `index.html` aberto, arrastar a largura da janela de um lado do limite de 767px/768px para o outro, nos dois sentidos, e conferir que o fundo e o texto trocam de cor sem recarregar a tela
- [ ] T014 [P] [US1] Resto da tela e recarga (FR-004, FR-005): em `index.html`, nas duas larguras, conferir que a mensagem tem o mesmo texto e continua centralizada, que não há outro elemento e que o título da aba continua "Dashboard"; recarregar e abrir de novo e conferir que, para a mesma largura, o fundo e o texto têm as mesmas cores
- [ ] T015 [P] [US1] Diferença única (SC-004): rodar `git diff` de `index.html` em relação à versão anterior à Revisão 1 e conferir que o diff mostra só o bloco `@media (max-width: 767px)` acrescentado, sem alteração nas regras base de `html` e `body`

**Checkpoint**: A User Story 1 está completa nas duas larguras e verificável sozinha.
