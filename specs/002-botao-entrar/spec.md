# Feature Specification: Botão "Entrar" e título na dashboard

**Feature Branch**: `002-botao-entrar`

**Created**: 2026-12-08

**Status**: Draft

**Input**: User description: "Adicionar na dashboard, abaixo da mensagem do modo convidado, um botão \"Entrar\". Ao clicar, aparece logo abaixo o texto \"O login ainda não está disponível.\". A tela ganha também o título \"Dashboard\" no topo."

## Clarifications

### Session 2026-12-08

- Q: A spec da 001 hoje proíbe o que esta feature adiciona. Como você quer resolver essa contradição? → A: Seguir com a 002 e revisar a 001 depois. A 002 avança até a implementação com a contradição registrada como pendência conhecida.
- Q: Quando o texto "Login indisponível no momento." aparece, ele deve ser anunciado para quem usa leitor de tela? → A: Não exigir. O texto só precisa aparecer na tela.
- Decisão do dono na revisão da análise: o texto exibido ao clicar em "Entrar" passa a ser exatamente "Login indisponível no momento.", no lugar de "O login ainda não está disponível." da descrição original (Input).
- Avaliação do dono na análise: o aviso de login indisponível não promete login futuro, então não há conflito próprio com o FR-005 da 001; o ponto é tratado na mesma revisão da 001 que cuida do conteúdo único da tela.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Tentar entrar e saber que o login não existe ainda (Priority: P1)

Uma pessoa abre a dashboard e vê a mensagem do modo convidado. Logo abaixo dela há um botão "Entrar". Ao clicar, aparece logo abaixo do botão o texto "Login indisponível no momento.", e a pessoa entende que ainda não há como entrar.

**Why this priority**: É o centro da feature. Dá ao convidado um caminho visível para tentar entrar e uma resposta clara sobre a situação do login.

**Independent Test**: Abrir a dashboard, conferir que o botão "Entrar" está abaixo da mensagem do modo convidado e que o texto sobre o login não aparece; clicar no botão e conferir que o texto exato aparece logo abaixo dele.

**Acceptance Scenarios**:

1. **Given** a dashboard recém-aberta, **When** a pessoa observa a tela, **Then** vê o botão "Entrar" logo abaixo da mensagem "Você não está logado, pois é um convidado." e não vê o texto "Login indisponível no momento.".
2. **Given** a dashboard recém-aberta, **When** a pessoa clica em "Entrar", **Then** o texto "Login indisponível no momento." aparece logo abaixo do botão.
3. **Given** o texto "Login indisponível no momento." já visível, **When** a pessoa clica em "Entrar" de novo, uma ou mais vezes, **Then** nada muda: o texto continua visível, uma única vez.
4. **Given** o texto "Login indisponível no momento." já visível, **When** a pessoa recarrega a tela ou a abre de novo, **Then** a tela volta ao estado inicial, com o botão e sem o texto.
5. **Given** a dashboard aberta, **When** a pessoa clica em "Entrar", **Then** ela continua na mesma tela: a mensagem do modo convidado, o botão e o título permanecem visíveis e nenhuma outra tela é aberta.

---

### User Story 2 - Ver o título da tela (Priority: P2)

Uma pessoa abre a dashboard e vê, no topo da tela, o título "Dashboard", que identifica onde ela está. A mensagem do modo convidado continua no centro da tela.

**Why this priority**: Identifica a tela, mas não depende do botão nem muda o que a pessoa consegue fazer.

**Independent Test**: Abrir a dashboard e conferir que o título "Dashboard" aparece no topo da tela e que a mensagem do modo convidado continua centralizada.

**Acceptance Scenarios**:

1. **Given** uma pessoa qualquer, **When** ela abre a dashboard, **Then** vê o título "Dashboard" no topo da tela, sem precisar fazer nenhuma ação.
2. **Given** a dashboard aberta, **When** a pessoa observa a tela, **Then** a mensagem do modo convidado continua centralizada, na horizontal e na vertical, e o título fica acima dela, na parte de cima da tela.
3. **Given** a dashboard aberta, **When** a pessoa clica em "Entrar", **Then** o título continua no topo, com o mesmo texto.

---

### Edge Cases

- Vários cliques seguidos e rápidos em "Entrar": o texto aparece uma única vez e não é duplicado.
- A pessoa aciona o botão pelo teclado em vez do mouse ou do toque: o resultado é o mesmo do clique.
- A tela é aberta em tamanhos diferentes (celular, computador): título, mensagem, botão e texto aparecem inteiros e legíveis, sem se sobrepor.
- A tela é baixa demais para caber tudo: o título não cobre a mensagem, o botão nem o texto; todo o conteúdo continua alcançável.
- A dashboard é aberta de novo em outra aba ou em outro momento, depois de um clique anterior: a tela começa sempre no estado inicial, sem o texto.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: A dashboard DEVE exibir um botão com o rótulo exato "Entrar", com inicial maiúscula.
- **FR-002**: O botão "Entrar" DEVE ficar logo abaixo da mensagem do modo convidado ("Você não está logado, pois é um convidado."), sem outro elemento entre os dois.
- **FR-003**: Ao abrir a dashboard, o texto "Login indisponível no momento." NÃO DEVE estar visível.
- **FR-004**: Quando a pessoa clica em "Entrar", a dashboard DEVE exibir exatamente o texto "Login indisponível no momento.", com a grafia correta (acento em "indisponível"), inicial maiúscula e ponto final.
- **FR-005**: O texto "Login indisponível no momento." DEVE aparecer logo abaixo do botão "Entrar", sem outro elemento entre os dois.
- **FR-006**: Cliques seguintes em "Entrar", com o texto já visível, NÃO DEVEM mudar nada: o texto permanece visível, uma única vez, e não é escondido nem duplicado.
- **FR-007**: O clique em "Entrar" NÃO DEVE levar a pessoa a outra tela, abrir janela, pedir dados nem identificar a pessoa. Ela continua convidada.
- **FR-008**: A dashboard NÃO DEVE lembrar que o botão foi clicado: a cada abertura ou recarga, a tela volta ao estado inicial, sem o texto sobre o login.
- **FR-009**: A dashboard DEVE exibir o título "Dashboard", com inicial maiúscula, no topo da tela, visível desde a abertura.
- **FR-010**: A mensagem do modo convidado DEVE continuar centralizada na tela, na horizontal e na vertical; o botão e o texto sobre o login ficam logo abaixo dela, e o título fica separado, na parte de cima.
- **FR-011**: O botão "Entrar" DEVE poder ser acionado também pelo teclado, com o mesmo resultado do clique.
- **FR-012**: Título, botão e texto sobre o login DEVEM ser legíveis sobre o fundo cinza claro da dashboard.
- **FR-013**: A tela DEVE ser a mesma para toda pessoa que abre a dashboard, com o mesmo comportamento do botão.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% das pessoas que abrem a dashboard veem o título "Dashboard" no topo e o botão "Entrar" abaixo da mensagem do modo convidado, sem fazer nenhuma ação.
- **SC-002**: Com um único clique em "Entrar", a pessoa vê o texto "Login indisponível no momento.", sem erro de grafia, de forma percebida como imediata.
- **SC-003**: Depois de qualquer número de cliques em "Entrar", o texto sobre o login aparece exatamente uma vez na tela.
- **SC-004**: Em 100% das aberturas e recargas, a tela começa sem o texto sobre o login.
- **SC-005**: Em uma inspeção visual, a ordem de cima para baixo é: título no topo; depois a mensagem do modo convidado, no centro da tela; logo abaixo dela, o botão "Entrar" e, após o clique, o texto sobre o login.
- **SC-006**: Em telas de celular e de computador, todos os elementos aparecem inteiros e legíveis, sem sobreposição.

## Assumptions

- A dashboard e a mensagem do modo convidado são da feature `001-lista-de-convidados`. Esta spec descreve apenas o que é novo (título, botão e texto sobre o login).
- Pendência conhecida, aceita pelo dono: a spec da 001 ainda proíbe o que esta feature adiciona. O FR-003, o SC-002 e o cenário de aceite 2 da 001 dizem que a mensagem é o único conteúdo da tela, sem título nem botão. Sobre o FR-005 da 001 (não oferecer forma de entrar nem mencionar que o login existirá), o dono avaliou que o aviso de login indisponível não promete login futuro; o ponto é tratado na mesma revisão da 001. O dono decidiu seguir com a 002 até a implementação e revisar a 001 depois, na própria 001; esta feature não altera a pasta dela. Enquanto a 001 não for revisada, esses itens da 001 não são atendidos pela tela entregue aqui, e nos pontos em conflito vale esta spec.
- O texto, a grafia e a aparência da mensagem do modo convidado e o fundo cinza claro continuam como definidos na 001.
- Não existe login. Fora do escopo: login de verdade, cadastro, usuário logado e qualquer navegação a partir do botão "Entrar".
- Decididos pelo dono: clicar de novo em "Entrar" não muda nada; recarregar a tela volta ao estado inicial; o título fica no topo da tela e a mensagem continua centralizada.
- O título "Dashboard" desta feature é o título visível na tela. O título da aba do navegador não faz parte desta spec.
- Tamanho, cor e estilo do título, do botão e do texto sobre o login não foram definidos pelo dono; ficam a cargo do plano, desde que respeitem a legibilidade sobre o fundo cinza claro.
- O acionamento do botão pelo teclado (FR-011) não foi pedido pelo dono; entra como padrão esperado de qualquer botão.
- Fora do escopo, por decisão do dono: o anúncio do texto "Login indisponível no momento." por leitor de tela quando ele aparece. O texto só precisa ficar visível na tela.
- A constituição do projeto ainda é o modelo sem preencher, portanto não há princípios do projeto aplicados a esta spec.
