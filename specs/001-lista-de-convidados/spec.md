# Feature Specification: Modo convidado na dashboard

**Feature Branch**: `001-lista-de-convidados`

**Created**: 2026-12-07

**Status**: Draft

**Input**: User description: "o modo convidado é uma tela simples na dashboard dizendo que você não esta logado (hoje ainda n temos  login)"

> **Nota sobre o nome**: o identificador da feature é "lista de convidados", mas esta feature **não** trata de uma lista de pessoas convidadas. "Convidado" aqui é a pessoa que abre a dashboard sem estar logada.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Ver o aviso de modo convidado (Priority: P1)

Uma pessoa abre a dashboard. Como o produto ainda não tem login, ela é um convidado. A dashboard mostra uma tela vazia, de fundo cinza claro, com uma única mensagem de texto informando que ela não está logada por ser um convidado.

**Why this priority**: É a feature inteira. Ela entrega a dashboard mínima do produto e deixa claro para quem a abre em que condição está.

**Independent Test**: Abrir a dashboard e conferir que a mensagem exata aparece e que não há mais nada na tela.

**Acceptance Scenarios**:

1. **Given** uma pessoa qualquer (não existe login), **When** ela abre a dashboard, **Then** vê a mensagem "Você não está logado, pois é um convidado."
2. **Given** a dashboard aberta, **When** a pessoa observa a tela, **Then** a mensagem é o único conteúdo visível: não há título, menu, botão, link, imagem nem qualquer outro elemento.
3. **Given** a dashboard aberta, **When** a pessoa recarrega a tela ou a abre de novo, **Then** vê exatamente a mesma mensagem.
4. **Given** a dashboard aberta, **When** a pessoa observa o fundo da tela, **Then** ele é cinza claro, e não branco, e a mensagem está legível sobre ele.

---

### Edge Cases

- A pessoa abre a dashboard várias vezes ou em momentos diferentes: o resultado é sempre o mesmo, pois não existe outro estado além do convidado.
- A tela é aberta em tamanhos diferentes (celular, computador): a mensagem aparece inteira e legível, e continua sendo o único conteúdo.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: O sistema DEVE oferecer uma dashboard mínima que qualquer pessoa consegue abrir sem se identificar.
- **FR-002**: A dashboard DEVE exibir exatamente a mensagem "Você não está logado, pois é um convidado.", com a grafia correta (acento em "está"), inicial maiúscula e ponto final.
- **FR-003**: A dashboard NÃO DEVE exibir nenhum outro conteúdo além dessa mensagem: sem título, menu, botão, link, imagem ou explicação adicional. O restante da tela fica vazio.
- **FR-004**: O sistema DEVE tratar toda pessoa que abre a dashboard como convidado, exibindo a mesma tela para todos.
- **FR-005**: A dashboard NÃO DEVE oferecer nenhuma forma de entrar, cadastrar-se ou se identificar, nem mencionar que isso existirá.
- **FR-006**: O fundo da tela DEVE ser cinza claro (não branco), e a mensagem DEVE aparecer em texto escuro, legível sobre esse fundo.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% das pessoas que abrem a dashboard veem a mensagem exata, sem erro de grafia.
- **SC-002**: A tela contém exatamente um elemento visível: a mensagem. Nenhum outro elemento é encontrado em uma inspeção visual.
- **SC-003**: A mensagem aparece assim que a dashboard é aberta, sem exigir nenhuma ação da pessoa.
- **SC-004**: A mensagem é a mesma em todas as aberturas da dashboard, sem variação entre pessoas ou momentos.
- **SC-005**: Em uma inspeção visual, o fundo da tela é percebido como cinza claro, distinto do branco, e a mensagem é lida sem esforço.

## Assumptions

- Não existe login hoje, então todo mundo que abre a dashboard é convidado. Não há usuário logado nesta feature.
- Fora do escopo: login, cadastro, usuário logado, lista de pessoas convidadas e qualquer comportamento futuro ligado à autenticação (inclusive o que acontece com esta tela quando o login existir).
- A dashboard ainda não existe; esta feature cria a versão mínima dela, que é apenas esta tela.
- O ponto final da mensagem e o fundo cinza claro foram decididos pelo dono. A inicial maiúscula foi proposta ao dono como parte da grafia correta e não foi contestada.
- O tom exato do cinza claro não foi definido pelo dono; fica a cargo do plano, desde que seja claramente cinza e mantenha o texto escuro legível.
- A constituição do projeto ainda é o modelo sem preencher, portanto não há princípios do projeto aplicados a esta spec.
