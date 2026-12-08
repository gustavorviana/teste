# Feature Specification: Fundo azul claro na dashboard

**Feature Branch**: `003-fundo-azul`

**Created**: 2026-12-08

**Status**: Draft

**Input**: User description: "O fundo da dashboard passa a ser azul claro (#dbeafe) no lugar do cinza claro. O resto da tela não muda."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Ver a dashboard com fundo azul claro (Priority: P1)

Uma pessoa abre a dashboard. O fundo da tela é azul claro (`#dbeafe`) e cobre a janela inteira. Todo o resto da tela está como antes: a mesma mensagem, no mesmo lugar, com o mesmo texto escuro.

**Why this priority**: É a feature inteira. A única mudança pedida é a cor do fundo.

**Independent Test**: Abrir a dashboard e conferir que o fundo é azul claro `#dbeafe` em toda a janela e que nada mais mudou na tela.

**Acceptance Scenarios**:

1. **Given** uma pessoa qualquer, **When** ela abre a dashboard, **Then** o fundo da tela é azul claro `#dbeafe`.
2. **Given** a dashboard aberta, **When** a pessoa observa a janela inteira, **Then** o azul claro cobre toda a área visível, sem faixa ou borda de outra cor.
3. **Given** a dashboard aberta, **When** a pessoa lê a tela, **Then** a mensagem "Você não está logado, pois é um convidado." aparece em texto escuro, legível sobre o fundo azul claro.
4. **Given** a dashboard aberta, **When** a pessoa compara a tela com a de antes da mudança, **Then** a única diferença é a cor do fundo: o texto da mensagem, a cor do texto, a posição e a ausência de outros elementos são os mesmos.
5. **Given** a dashboard aberta, **When** a pessoa recarrega a tela ou a abre de novo, **Then** o fundo continua azul claro `#dbeafe`.

---

### Edge Cases

- A tela é aberta em tamanhos diferentes (celular, computador): o fundo azul claro cobre a janela inteira em todos eles, e a mensagem continua inteira e legível.
- A janela é mais alta ou mais larga que o conteúdo: a área sem conteúdo também é azul claro.
- A pessoa abre a dashboard várias vezes ou em momentos diferentes: o fundo é sempre o mesmo azul claro.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: O fundo da dashboard DEVE ser azul claro, na cor exata `#dbeafe`.
- **FR-002**: O fundo azul claro DEVE cobrir a janela inteira, em qualquer tamanho de tela, sem área de outra cor.
- **FR-003**: A mensagem DEVE continuar em texto escuro e legível sobre o fundo azul claro.
- **FR-004**: Nenhum outro aspecto da tela DEVE mudar: o texto da mensagem, a cor do texto, a posição da mensagem e a ausência de outros elementos permanecem como estão.
- **FR-005**: O fundo DEVE ser o mesmo para toda pessoa e em toda abertura ou recarga da dashboard.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Em 100% das aberturas da dashboard, o fundo exibido é azul claro `#dbeafe`.
- **SC-002**: Em uma inspeção visual, 100% da área da janela aparece em azul claro, em tela de celular e de computador.
- **SC-003**: A mensagem é lida sem esforço sobre o fundo azul claro.
- **SC-004**: Uma comparação entre a tela de antes e a de depois encontra exatamente uma diferença: a cor do fundo.

## Assumptions

- A cor exata `#dbeafe` foi definida pelo dono.
- O texto escuro atual continua legível sobre o azul claro, portanto a cor do texto não precisa mudar.
- Fora do escopo: qualquer mudança no texto da mensagem, na cor do texto, na posição dos elementos, no título da aba ou em qualquer outro aspecto da tela.
- A constituição do projeto ainda é o modelo sem preencher, portanto não há princípios do projeto aplicados a esta spec.

## Substituições

Esta feature muda a cor de fundo entregue pela 001-lista-de-convidados. Só a cor do fundo é substituída; o restante da spec da 001 continua valendo, inclusive a mensagem em texto escuro e legível.

- 001-lista-de-convidados FR-006: o fundo da tela passa a ser azul claro `#dbeafe`, no lugar do cinza claro; a mensagem continua em texto escuro, legível sobre esse fundo.
- 001-lista-de-convidados SC-005: em uma inspeção visual, o fundo da tela é azul claro `#dbeafe`, e não mais cinza claro; a mensagem continua sendo lida sem esforço.
- 001-lista-de-convidados User Story 1, cenário 4: ao observar o fundo da tela, a pessoa vê azul claro `#dbeafe`, e a mensagem está legível sobre ele. Na descrição da mesma story, "de fundo cinza claro" passa a ser "de fundo azul claro".
- 001-lista-de-convidados Assumptions (fundo cinza claro decidido pelo dono e tom do cinza a cargo do plano): a cor do fundo passa a ser a cor exata `#dbeafe`, definida pelo dono; não há mais tom a escolher no plano.
