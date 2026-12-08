---

description: "Lista de tarefas da feature 002-botao-entrar"
---

# Tasks: Botão "Entrar" e título na dashboard

**Input**: Documentos de design em `/specs/002-botao-entrar/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/tela-dashboard.md, quickstart.md

**Tests**: Não foram pedidos testes automatizados. A conferência é manual, pelo roteiro do [quickstart.md](./quickstart.md) (decisão do plano, research §7).

**Organization**: As tarefas são agrupadas por história de usuário. Todo o código fica em um único arquivo, o `index.html` da raiz, então as tarefas que o editam NÃO são paralelas entre si (nenhuma leva [P]).

## Format: `[ID] [P?] [Story] Descrição`

- **[P]**: pode rodar em paralelo (arquivos diferentes, sem dependência)
- **[Story]**: história a que a tarefa pertence (US1, US2)
- Caminho de todos os arquivos de código: `index.html` (raiz do repositório)

---

## Phase 1: Setup

Não há setup: o `index.html` já existe (criado pela 001) e a feature não traz dependência, build nem pasta nova.

---

## Phase 2: Foundational (bloqueia as duas histórias)

**Purpose**: preparar o layout em grade que acomoda título, mensagem e bloco do botão sem deslocar a mensagem (research §5).

**⚠️ CRITICAL**: nenhuma história começa antes desta fase terminar.

- [ ] T001 Em `index.html`, trocar o `body` de flex para grade de três linhas `grid-template-rows: 1fr auto 1fr`, com `justify-items: center`, mantendo `margin: 0`, `min-height: 100vh`, `box-sizing: border-box`, `padding: 1rem`, as cores `#e5e5e5`/`#1a1a1a` e a `font-family` atuais. Remover o `align-items`/`justify-content` do flex.
- [ ] T002 Em `index.html`, posicionar o `<p>` da mensagem do modo convidado na linha 2 da grade (`grid-row: 2`), sem alterar seu texto "Você não está logado, pois é um convidado." nem a regra atual de `p` (`margin: 0`, `text-align: center`, `overflow-wrap: break-word`, `max-width: 100%`). A regra de `p` não deve definir `display`.

**Checkpoint**: a tela continua igual à da 001: só a mensagem, centralizada na horizontal e na vertical.

---

## Phase 3: User Story 1 - Tentar entrar e saber que o login não existe ainda (Priority: P1) 🎯 MVP

**Goal**: botão "Entrar" logo abaixo da mensagem; o clique revela, logo abaixo dele, "Login indisponível no momento.".

**Independent Test**: abrir a dashboard, conferir o botão abaixo da mensagem e a ausência do texto; clicar e conferir o texto exato logo abaixo do botão (passos 2 a 9 do quickstart).

### Implementation for User Story 1

- [ ] T003 [US1] Em `index.html`, logo depois do `<p>` da mensagem, adicionar um `<div>` na linha 3 da grade (`grid-row: 3`, `align-self: start`, itens centralizados na horizontal) contendo, nesta ordem e sem nenhum outro elemento entre eles, `<button type="button">Entrar</button>` e `<p hidden>Login indisponível no momento.</p>`. Textos exatos, com acento em "indisponível", inicial maiúscula e ponto final (FR-001 a FR-005).
- [ ] T004 [US1] Em `index.html`, estilizar o botão: fundo `#1a1a1a`, rótulo `#e5e5e5`, sem borda, cantos levemente arredondados, `font: inherit`, `padding` com área de toque confortável e `cursor: pointer`; manter o indicador de foco padrão do navegador. Dar ao texto sobre o login `#1a1a1a`, uma pequena margem superior em relação ao botão e quebra de linha. Não definir `display` no texto, para não anular o atributo `hidden` (FR-012).
- [ ] T005 [US1] Em `index.html`, adicionar um bloco `<script>` no fim do `<body>`, depois do botão, com um único tratador de clique no botão que apenas faz `hidden = false` no texto sobre o login. Sem navegação, `window.open`, `alert`, requisição nem gravação no navegador (FR-004, FR-006, FR-007, FR-008, FR-011).
- [ ] T006 [US1] Conferir manualmente os passos 2 a 9 do [quickstart.md](./quickstart.md): posição do botão, texto oculto ao abrir, texto exato após o clique, cliques repetidos, ausência de mudança de tela, recarga, teclado (Tab + Enter e Espaço) e nova aba.

**Checkpoint**: a US1 funciona sozinha, mesmo sem o título.

---

## Phase 4: User Story 2 - Ver o título da tela (Priority: P2)

**Goal**: título "Dashboard" no topo da tela, com a mensagem ainda centralizada.

**Independent Test**: abrir a dashboard e conferir o título no topo e a mensagem centralizada (passos 1, 5 e 10 do quickstart).

### Implementation for User Story 2

- [ ] T007 [US2] Em `index.html`, adicionar `<h1>Dashboard</h1>` como primeiro filho do `<body>`, na linha 1 da grade (`grid-row: 1`, `align-self: start`), centralizado na horizontal, em `#1a1a1a`, com o tamanho e o peso padrão do `<h1>` (`2em`, negrito; sem `font-size` nem `font-weight` próprios), `margin: 0`, quebra de linha e `max-width: 100%` (FR-009, FR-010, FR-012). Não alterar o `<title>` da aba.
- [ ] T008 [US2] Conferir manualmente os passos 1, 5 e 10 do [quickstart.md](./quickstart.md): título visível no topo desde a abertura, mesmo texto após o clique, mensagem no centro vertical sem se mover quando o texto aparece (passo 5), e leitura sem esforço de título, botão e texto sobre o fundo cinza. A parte do botão e do texto sobre o login nos passos 5 e 10 depende da US1 pronta.

**Checkpoint**: as duas histórias funcionam juntas.

---

## Phase 5: Polish e verificação final

- [ ] T009 Conferir os passos 11 e 12 do [quickstart.md](./quickstart.md): em cerca de 320 px de largura não há rolagem horizontal nem sobreposição, e em altura de cerca de 150 px, com o texto visível, nada se cobre e todo o conteúdo é alcançável pela rolagem (SC-006). Ajustar o CSS em `index.html` se necessário.
- [ ] T010 Rodar o roteiro completo de 12 passos do [quickstart.md](./quickstart.md), abrindo o `index.html` direto no navegador e também por `python3 -m http.server 8000`. Conferir que `<title>`, `lang="pt-BR"`, `charset` e `viewport` não mudaram, que o texto da mensagem do modo convidado segue idêntico e que a pasta `specs/001-lista-de-convidados` não foi alterada.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Foundational (T001, T002)**: primeiro; bloqueia as histórias.
- **US1 (T003 a T006)** e **US2 (T007, T008)**: dependem só da Foundational e não dependem uma da outra. Como editam o mesmo arquivo, executar em sequência: US1 (MVP) e depois US2.
- **Polish (T009, T010)**: depois das duas histórias.

### Within Each User Story

- US1: T003 → T004 → T005 → T006.
- US2: T007 → T008.

### Parallel Opportunities

Nenhuma. Todas as tarefas de código editam `index.html`, e as de conferência dependem do código pronto. Duas histórias poderiam ser feitas por pessoas diferentes só com cuidado para não gerar conflito no mesmo arquivo.

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Fase 2: T001 e T002.
2. Fase 3: T003 a T006.
3. **Parar e validar**: a US1 já entrega o botão e a mensagem sobre o login.

### Incremental Delivery

1. Layout (Fase 2) → US1 (MVP) → US2 → Polish.
2. Cada história acrescenta valor sem quebrar a anterior.

---

## Notes

- Pendência aceita pelo dono: a spec da 001 ainda conflita com esta feature (mensagem como único conteúdo da tela, página sem JavaScript). Sobre o FR-005 da 001, o dono avaliou que o aviso de login indisponível não promete login futuro; o ponto é tratado na mesma revisão da 001. Nos pontos em conflito vale a 002. Não alterar a pasta `specs/001-lista-de-convidados`.
- Fora do escopo: anúncio por leitor de tela, login real, cadastro e qualquer navegação a partir do botão.
- A constituição do projeto ainda é o modelo sem preencher; não há princípios a aplicar.
- Enquanto houver item desmarcado em `checklists/ux.md`, o `/speckit-implement` o lê como gate; a revisão do checklist deve terminar antes da implementação.
- Fazer commit após cada tarefa ou grupo lógico.
