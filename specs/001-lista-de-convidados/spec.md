# Feature Specification: Modo convidado na dashboard

**Feature Branch**: `001-lista-de-convidados`

**Created**: 2026-12-07

**Status**: Draft

**Input**: User description: "o modo convidado é uma tela simples na dashboard dizendo que você não esta logado (hoje ainda n temos  login)"

> **Nota sobre o nome**: o identificador da feature é "lista de convidados", mas esta feature **não** trata de uma lista de pessoas convidadas. "Convidado" aqui é a pessoa que abre a dashboard sem estar logada.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Ver o aviso de modo convidado (Priority: P1)

Uma pessoa abre a dashboard. Como o produto ainda não tem login, ela é um convidado. A dashboard mostra, sobre fundo cinza claro, a mensagem de texto informando que ela não está logada por ser um convidado. A tela pode conter também os elementos definidos pela feature 002-botao-entrar: o título "Dashboard", o botão "Entrar" e o texto "Login indisponível no momento.".

**Why this priority**: É a feature inteira. Ela entrega a dashboard mínima do produto e deixa claro para quem a abre em que condição está.

**Independent Test**: Abrir a dashboard e conferir que a mensagem exata aparece e que, além dela, a tela só tem os elementos definidos pela 002: o título "Dashboard", o botão "Entrar" e o texto "Login indisponível no momento.".

**Acceptance Scenarios**:

1. **Given** uma pessoa qualquer (não existe login), **When** ela abre a dashboard, **Then** vê a mensagem "Você não está logado, pois é um convidado."
2. **Given** a dashboard aberta, **When** a pessoa observa a tela, **Then** vê a mensagem e, além dela, no máximo o título "Dashboard", o botão "Entrar" e o texto "Login indisponível no momento."; não há menu, link, imagem nem qualquer outro elemento.
3. **Given** a dashboard aberta, **When** a pessoa recarrega a tela ou a abre de novo, **Then** vê exatamente a mesma mensagem.
4. **Given** a dashboard aberta, **When** a pessoa observa o fundo da tela, **Then** ele é cinza claro, e não branco, e a mensagem está legível sobre ele.

---

### Edge Cases

- A pessoa abre a dashboard várias vezes ou em momentos diferentes: o resultado é sempre o mesmo, pois não existe outro estado além do convidado.
- A tela é aberta em tamanhos diferentes (celular, computador): a mensagem aparece inteira e legível, e a tela continua sem conteúdo além dela e dos elementos definidos pela 002.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: O sistema DEVE oferecer uma dashboard mínima que qualquer pessoa consegue abrir sem se identificar.
- **FR-002**: A dashboard DEVE exibir exatamente a mensagem "Você não está logado, pois é um convidado.", com a grafia correta (acento em "está"), inicial maiúscula e ponto final.
- **FR-003**: Além dessa mensagem, a dashboard só PODE exibir o título "Dashboard", o botão "Entrar" e o texto "Login indisponível no momento.", conforme a spec da 002-botao-entrar. NÃO DEVE exibir menu, link, imagem, outro botão ou outra explicação.
- **FR-004**: O sistema DEVE tratar toda pessoa que abre a dashboard como convidado, exibindo a mesma tela para todos.
- **FR-005**: A dashboard PODE exibir o botão "Entrar" e o texto "Login indisponível no momento.", conforme a spec da 002-botao-entrar. Fora isso, NÃO DEVE oferecer cadastro, formulário de identificação nem outra forma de entrar.
- **FR-006**: O fundo da tela DEVE ser cinza claro (não branco), e a mensagem DEVE aparecer em texto escuro, legível sobre esse fundo.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% das pessoas que abrem a dashboard veem a mensagem exata, sem erro de grafia.
- **SC-002**: Em uma inspeção visual, a tela contém a mensagem e, no máximo, o título "Dashboard", o botão "Entrar" e o texto "Login indisponível no momento.". Nenhum outro elemento é encontrado.
- **SC-003**: A mensagem aparece assim que a dashboard é aberta, sem exigir nenhuma ação da pessoa.
- **SC-004**: A mensagem é a mesma em todas as aberturas da dashboard, sem variação entre pessoas ou momentos.
- **SC-005**: Em uma inspeção visual, o fundo da tela é percebido como cinza claro, distinto do branco, e a mensagem é lida sem esforço.

## Assumptions

- Não existe login hoje, então todo mundo que abre a dashboard é convidado. Não há usuário logado nesta feature.
- Fora do escopo: login, cadastro, usuário logado, lista de pessoas convidadas e qualquer comportamento futuro ligado à autenticação (inclusive o que acontece com esta tela quando o login existir).
- A dashboard ainda não existia; esta feature criou a versão mínima dela, que era apenas esta tela. A feature 002-botao-entrar acrescenta a ela o título "Dashboard", o botão "Entrar" e o texto "Login indisponível no momento."; o comportamento desses três elementos é definido pela spec da 002.
- O ponto final da mensagem e o fundo cinza claro foram decididos pelo dono. A inicial maiúscula foi proposta ao dono como parte da grafia correta e não foi contestada.
- O tom exato do cinza claro não foi definido pelo dono; fica a cargo do plano, desde que seja claramente cinza e mantenha o texto escuro legível.
- A constituição do projeto ainda é o modelo sem preencher, portanto não há princípios do projeto aplicados a esta spec.

## Revisão 1

**Data**: 2026-12-08

**Motivo**: a feature 002-botao-entrar acrescenta à dashboard o título "Dashboard", o botão "Entrar" e o texto "Login indisponível no momento." (achado O1 da análise da 002, alto). A 001 dizia que a mensagem do modo convidado era o único conteúdo da tela e proibia qualquer forma de entrar. O dono decidiu aplicar a recomendação inteira, incluindo o FR-005: a exclusividade da mensagem cai, e a dashboard passa a admitir esses três elementos. O comportamento deles é definido pela spec da 002, que é a dona deles; esta spec só os admite.

**O que mudou**:

- **História 1**: a dashboard deixa de ser descrita como "tela vazia" com "uma única mensagem". A mensagem continua obrigatória, e a tela pode conter também os três elementos da 002.
- **Independent Test**: em vez de "não há mais nada na tela", confere que, além da mensagem, a tela só tem os três elementos da 002.
- **Cenário de aceite 2**: a mensagem deixa de ser "o único conteúdo visível". Além dela, a tela tem no máximo o título, o botão e o texto; continuam proibidos menu, link, imagem e qualquer outro elemento.
- **Edge case de tamanhos de tela**: em vez de "continua sendo o único conteúdo", a tela continua sem conteúdo além da mensagem e dos elementos da 002.
- **FR-003**: antes proibia qualquer conteúdo além da mensagem (inclusive título e botão). Agora admite o título "Dashboard", o botão "Entrar" e o texto "Login indisponível no momento.", e proíbe o resto.
- **FR-005**: antes proibia oferecer qualquer forma de entrar e mencionar que ela existiria. Agora admite o botão "Entrar" e o texto "Login indisponível no momento."; continuam proibidos cadastro, formulário de identificação e outra forma de entrar.
- **SC-002**: antes exigia exatamente um elemento visível. Agora exige a mensagem e, no máximo, os três elementos da 002.
- **Assumptions**: o item sobre a versão mínima da dashboard registra que a 002 acrescenta o título, o botão e o texto.

**O que não mudou**: a mensagem exata e a grafia (FR-002), o acesso sem identificação e o tratamento de todos como convidado (FR-001, FR-004), o fundo cinza claro com texto escuro (FR-006), os cenários de aceite 1, 3 e 4, o primeiro edge case e os critérios SC-001, SC-003, SC-004 e SC-005. Login, cadastro e usuário logado seguem fora do escopo da 001.

**Artefatos que acompanham nas próximas etapas**: `contracts/tela-dashboard.md`, `plan.md` e o passo 3 do `quickstart.md` ("não executa JavaScript", "nada além da mensagem") ainda descrevem a tela antiga e são revistos depois, um a um. Esta revisão alterou só a spec.
