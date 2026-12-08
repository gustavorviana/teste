# Feature Specification: Fundo azul claro na dashboard

**Feature Branch**: `003-fundo-azul`

**Created**: 2026-12-08

**Status**: Draft

**Input**: User description: "O fundo da dashboard passa a ser azul claro (#dbeafe) no lugar do cinza claro. O resto da tela não muda."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Ver a dashboard com fundo azul (Priority: P1)

Uma pessoa abre a dashboard. O fundo cobre a janela inteira e a cor depende da largura da janela. Com 768px ou mais, o fundo é azul claro (`#dbeafe`) e a mensagem aparece em texto escuro. Com até 767px (mobile), o fundo é azul marinho (`#1e3a8a`) e a mensagem aparece em texto branco (`#ffffff`). Todo o resto da tela está como antes: a mesma mensagem, no mesmo lugar.

**Why this priority**: É a feature inteira. As únicas mudanças pedidas são a cor do fundo e, no mobile, a cor do texto que o fundo escuro exige.

**Independent Test**: Abrir a dashboard em uma janela com 768px ou mais e conferir que o fundo é azul claro `#dbeafe` em toda a janela, com texto escuro. Abrir em uma janela com até 767px e conferir que o fundo é azul marinho `#1e3a8a` em toda a janela, com texto branco `#ffffff`. Conferir que nada mais mudou na tela.

**Acceptance Scenarios**:

Os cenários 1 a 5 valem para janelas com 768px ou mais de largura.

1. **Given** uma pessoa qualquer, **When** ela abre a dashboard, **Then** o fundo da tela é azul claro `#dbeafe`.
2. **Given** a dashboard aberta, **When** a pessoa observa a janela inteira, **Then** o azul claro cobre toda a área visível, sem faixa ou borda de outra cor.
3. **Given** a dashboard aberta, **When** a pessoa lê a tela, **Then** a mensagem "Você não está logado, pois é um convidado." aparece em texto escuro, legível sobre o fundo azul claro.
4. **Given** a dashboard aberta, **When** a pessoa compara a tela com a de antes da mudança, **Then** a única diferença é a cor do fundo: o texto da mensagem, a cor do texto, a posição e a ausência de outros elementos são os mesmos.
5. **Given** a dashboard aberta, **When** a pessoa recarrega a tela ou a abre de novo, **Then** o fundo continua azul claro `#dbeafe`.
6. **Given** uma janela com até 767px de largura, **When** a pessoa abre a dashboard, **Then** o fundo é azul marinho `#1e3a8a` em toda a área visível, sem faixa ou borda de outra cor, e a mensagem "Você não está logado, pois é um convidado." aparece em texto branco `#ffffff`, legível.
7. **Given** uma janela com 768px ou mais de largura, **When** a pessoa abre a dashboard, **Then** o fundo é azul claro `#dbeafe` e a mensagem aparece em texto escuro, como antes da Revisão 1.
8. **Given** a dashboard aberta, **When** a largura da janela passa de 768px para 767px ou o contrário, **Then** o fundo e o texto trocam para as cores da nova largura, sem recarregar a tela.
9. **Given** a dashboard aberta em uma janela com até 767px de largura, **When** a pessoa recarrega a tela ou a abre de novo, **Then** o fundo continua azul marinho `#1e3a8a` e o texto continua branco `#ffffff`.

---

### Edge Cases

- A tela é aberta em tamanhos diferentes (celular, computador): o fundo cobre a janela inteira em todos eles, azul marinho até 767px e azul claro a partir de 768px, e a mensagem continua inteira e legível.
- A janela tem exatamente 767px de largura: o fundo é azul marinho. Com exatamente 768px: azul claro.
- A janela é estreita no computador (até 767px): vale a largura da janela, portanto o fundo é azul marinho.
- A largura cruza o limite com a tela aberta (redimensionar a janela, girar o aparelho): as cores acompanham a nova largura.
- A janela é mais alta ou mais larga que o conteúdo: a área sem conteúdo também tem a cor de fundo que vale para a largura.
- A pessoa abre a dashboard várias vezes ou em momentos diferentes: para a mesma largura, o fundo é sempre o mesmo.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: O fundo da dashboard DEVE ser azul marinho, na cor exata `#1e3a8a`, quando a janela tem até 767px de largura, e azul claro, na cor exata `#dbeafe`, quando tem 768px ou mais.
- **FR-002**: O fundo DEVE cobrir a janela inteira, em qualquer tamanho de tela, sem área de outra cor, na cor que vale para a largura da janela.
- **FR-003**: A mensagem DEVE ser legível sobre o fundo: texto branco `#ffffff` quando a janela tem até 767px de largura, e texto escuro, como antes da Revisão 1, quando tem 768px ou mais. Legível é medido pelo limiar de contraste do SC-003.
- **FR-004**: Além da cor do fundo e da cor do texto no mobile, nenhum outro aspecto da tela DEVE mudar: o texto da mensagem, a posição da mensagem e a ausência de outros elementos permanecem como estão.
- **FR-005**: Para uma mesma largura de janela, o fundo e a cor do texto DEVEM ser os mesmos para toda pessoa e em toda abertura ou recarga da dashboard.
- **FR-006**: Quando a largura da janela cruza o limite entre 767px e 768px (redimensionar a janela, girar o aparelho), as cores do fundo e do texto DEVEM acompanhar a nova largura, sem recarregar a tela.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Em 100% das aberturas da dashboard, o fundo exibido é azul marinho `#1e3a8a` em janelas com até 767px de largura e azul claro `#dbeafe` em janelas com 768px ou mais.
- **SC-002**: Em uma inspeção visual, 100% da área da janela aparece na cor que vale para a largura: azul marinho em tela de celular, azul claro em tela de computador.
- **SC-003**: A mensagem é lida sem esforço nas duas larguras: branca sobre o azul marinho, escura sobre o azul claro. Nas duas, o contraste entre a cor do texto e a cor do fundo é de pelo menos 4,5:1, o mínimo das WCAG para texto normal.
- **SC-004**: A partir de 768px de largura, a tela é idêntica à de antes da Revisão 1. Até 767px, uma comparação com a tela de antes da Revisão 1 encontra exatamente duas diferenças: a cor do fundo e a cor do texto.

## Assumptions

- A cor exata `#dbeafe` foi definida pelo dono.
- A cor `#1e3a8a`, o limite de 767px e o texto branco `#ffffff` no mobile foram definidos pelo dono.
- O que decide a cor é a largura da janela, não o tipo de aparelho.
- O texto escuro continua legível sobre o azul claro, portanto a cor do texto não muda a partir de 768px.
- Fora do escopo: qualquer mudança no texto da mensagem, na cor do texto a partir de 768px, na posição dos elementos, no título da aba ou em qualquer outro aspecto da tela.
- A constituição do projeto ainda é o modelo sem preencher, portanto não há princípios do projeto aplicados a esta spec.

## Substituições

Esta feature muda a cor de fundo entregue pela 001-lista-de-convidados e, no mobile, a cor do texto da mensagem. O restante da spec da 001 continua valendo.

Para janelas com 768px ou mais de largura:

- 001-lista-de-convidados FR-006: o fundo da tela passa a ser azul claro `#dbeafe`, no lugar do cinza claro; a mensagem continua em texto escuro, legível sobre esse fundo.
- 001-lista-de-convidados SC-005: em uma inspeção visual, o fundo da tela é azul claro `#dbeafe`, e não mais cinza claro; a mensagem continua sendo lida sem esforço.
- 001-lista-de-convidados User Story 1, cenário 4: ao observar o fundo da tela, a pessoa vê azul claro `#dbeafe`, e a mensagem está legível sobre ele. Na descrição da mesma story, "de fundo cinza claro" passa a ser "de fundo azul claro".
- 001-lista-de-convidados Assumptions (fundo cinza claro decidido pelo dono e tom do cinza a cargo do plano): a cor do fundo passa a ser a cor exata `#dbeafe`, definida pelo dono; não há mais tom a escolher no plano.

Para janelas com até 767px de largura (Revisão 1):

- 001-lista-de-convidados FR-006: o fundo da tela é azul marinho `#1e3a8a`, e a mensagem aparece em texto branco `#ffffff`, legível sobre esse fundo, no lugar do texto escuro.
- 001-lista-de-convidados SC-005: em uma inspeção visual, o fundo da tela é azul marinho `#1e3a8a`; a mensagem, em branco, continua sendo lida sem esforço.
- 001-lista-de-convidados User Story 1, cenário 4: ao observar o fundo da tela, a pessoa vê azul marinho `#1e3a8a`, e a mensagem está legível sobre ele em texto branco `#ffffff`.
- 001-lista-de-convidados Assumptions: as cores do fundo e do texto no mobile são as exatas definidas pelo dono; não há tom a escolher no plano.

## Revisão 1

**Pedido**: "quando for mobile deve ser fundo azul marinho"

No mobile, o fundo da dashboard passa a ser azul marinho `#1e3a8a` e o texto da mensagem passa a ser branco `#ffffff`. Mobile é a janela com até 767px de largura. A partir de 768px, nada muda: fundo azul claro `#dbeafe` e texto escuro.

Decisões do dono nesta revisão:

- Cor do azul marinho: `#1e3a8a`.
- Mobile: janela com até 767px de largura.
- Cor do texto da mensagem no mobile: branco `#ffffff`.

O que mudou na spec:

- **User Story 1**: a descrição e o teste independente passam a cobrir as duas larguras. Os cenários 1 a 5 ficam restritos a janelas com 768px ou mais. Cenários 6 a 9 são novos.
- **Edge Cases**: o caso dos tamanhos diferentes passa a distinguir as duas cores. Casos novos: limite exato de 767px/768px, janela estreita no computador e troca de largura com a tela aberta.
- **FR-001**: a cor do fundo passa a depender da largura da janela.
- **FR-002**: o fundo cobre a janela inteira na cor que vale para a largura.
- **FR-003**: o texto passa a ser branco `#ffffff` até 767px; continua escuro a partir de 768px.
- **FR-004**: a cor do texto no mobile entra na lista do que muda.
- **FR-005**: a constância do fundo e do texto passa a valer por largura de janela.
- **FR-006**: novo. As cores acompanham a largura quando ela cruza o limite, sem recarregar a tela.
- **SC-001 a SC-004**: reescritos para as duas larguras.
- **Assumptions**: registradas as decisões do dono e a regra pela largura da janela; a cor do texto no mobile sai do fora do escopo.
- **Substituições**: as substituições da 001-lista-de-convidados já registradas ficam restritas a janelas com 768px ou mais; entram as substituições para janelas com até 767px.
