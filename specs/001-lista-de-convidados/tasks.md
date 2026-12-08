---

description: "Lista de tarefas da feature Modo convidado na dashboard"
---

# Tasks: Modo convidado na dashboard

**Input**: Documentos de design em `/specs/001-lista-de-convidados/`

**Prerequisites**: plan.md, spec.md, contracts/tela-dashboard.md, quickstart.md

**Tests**: Não há tarefas de teste automatizado. O plano define verificação manual pelo roteiro do quickstart.md (T004).

**Organization**: A feature tem uma única história de usuário (US1, P1), então há uma única fase de história.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Pode rodar em paralelo (arquivos diferentes, sem dependências). Nenhuma tarefa desta feature é [P], pois todas editam o mesmo arquivo.
- **[Story]**: História a que a tarefa pertence (US1)

## Path Conventions

- Arquivo único na raiz do repositório: `index.html` (sem `src/` nem `tests/`, conforme o plano)

## Avisos antes de implementar

- O checklist `checklists/compatibilidade.md` tem 11 itens abertos (CHK001 a CHK011). O `/speckit-implement` lê o estado dos checklists como gate. Os itens foram deixados como estão, para o dono revisar antes de implementar.
- A constituição (`.specify/memory/constitution.md`) ainda é o modelo sem preencher. Se for preenchida antes da implementação, confira o plano contra ela.

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Inicialização do projeto

Sem tarefas. O plano não prevê dependências, build, linting nem estrutura de pastas.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Infraestrutura que bloqueia as histórias

Sem tarefas. Não há armazenamento, entidades nem infraestrutura compartilhada (ver `data-model.md`).

---

## Phase 3: User Story 1 - Ver o aviso de modo convidado (Priority: P1) 🎯 MVP

**Goal**: Quem abre a dashboard vê uma tela de fundo cinza claro com a mensagem "Você não está logado, pois é um convidado.". Esta feature entrega só a mensagem; a tela admite também o título "Dashboard", o botão "Entrar" e o texto "Login indisponível no momento.", definidos e entregues pela 002-botao-entrar.

**Independent Test**: Abrir `index.html` (direto do arquivo e por servidor local) e conferir que a mensagem exata aparece, centralizada, sobre fundo cinza claro, e que, além dela, a tela só tem os elementos definidos pela 002: o título "Dashboard", o botão "Entrar" e o texto "Login indisponível no momento.".

### Implementation for User Story 1

- [X] T001 [US1] Criar `index.html` na raiz do repositório com o esqueleto: `<!doctype html>`, `<html lang="pt-BR">`, `<meta charset="utf-8">`, `<meta name="viewport" content="width=device-width, initial-scale=1">` e `<title>Dashboard</title>` (contrato "Fora da tela"; UTF-8 do FR-002)
- [X] T002 [US1] Em `index.html`, adicionar CSS embutido em `<style>`, com regras em `body` e `p` (o elemento da mensagem ainda não existe): mensagem centralizada na horizontal e na vertical, ocupando a altura da janela, com margem interna; fundo `#e5e5e5` em toda a janela; texto `#1a1a1a`; fonte padrão do sistema; quebra de linha em telas estreitas, sem barra de rolagem horizontal (FR-006, SC-005, edge case de tamanhos de tela)
- [X] T003 [US1] Em `index.html`, colocar no `<body>` um único `<p>` com exatamente "Você não está logado, pois é um convidado.", sem JavaScript, links, imagens, favicon próprio nem recursos externos (FR-002, FR-003, FR-005, SC-001, SC-002)
- [X] T004 [US1] Executar os 7 passos do roteiro de `specs/001-lista-de-convidados/quickstart.md` abrindo a página de duas formas: direto do arquivo `index.html` e por `python3 -m http.server 8000` na raiz, em `http://localhost:8000/`. Conferir em ambas a acentuação de "Você" e "está" (FR-001, FR-004, SC-003, SC-004)

**Checkpoint**: A US1 está completa e testável de forma independente quando os 7 passos do roteiro dão o resultado esperado nos dois modos de abertura.

---

## Phase 4: Polish & Cross-Cutting Concerns

Sem tarefas. A publicação está fora do escopo desta feature, conforme o plano.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup e Foundational**: vazias, não bloqueiam nada.
- **User Story 1 (Phase 3)**: pode começar imediatamente.

### Within User Story 1

- T001 → T002 (CSS) → T003 (mensagem), em sequência, pois editam o mesmo arquivo `index.html`.
- T004 só começa depois de T001, T002 e T003.

### Parallel Opportunities

Nenhuma. As tarefas são sequenciais e a feature tem uma única história.

---

## Parallel Example: User Story 1

Não se aplica: as quatro tarefas são sequenciais.

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Executar T001 a T003 para criar `index.html` completo.
2. Executar T004 para validar a US1 nos dois modos de abertura.
3. **Parar e validar**: a feature está pronta quando os 7 passos do quickstart dão o resultado esperado.

### Incremental Delivery

A US1 é a feature inteira e o próprio MVP. Não há histórias adicionais.

---

## Notes

- Commitar após cada tarefa ou ao fim do grupo T001 a T003.
- Esta feature entrega só a mensagem. Além dela, a tela admite apenas o título "Dashboard", o botão "Entrar" e o texto "Login indisponível no momento.", que são da 002-botao-entrar (FR-003); continuam proibidos menu, link, imagem, outro botão e outra explicação.
- Fora o botão "Entrar" e o texto "Login indisponível no momento.", não oferecer cadastro, formulário de identificação nem outra forma de entrar (FR-005).
- A T003 foi concluída quando a FR-003 e a FR-005 ainda exigiam a mensagem como único conteúdo. O "único `<p>`" da T003 é o que esta feature entrega e continua válido depois da Revisão 1 da spec; a tarefa não é reaberta.
