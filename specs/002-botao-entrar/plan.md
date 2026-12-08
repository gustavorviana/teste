# Implementation Plan: Botão "Entrar" e título na dashboard

**Branch**: `002-botao-entrar` | **Date**: 2026-12-08 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/002-botao-entrar/spec.md`

## Summary

A feature acrescenta três coisas à dashboard da 001: o título "Dashboard" no topo da tela, um botão "Entrar" logo abaixo da mensagem do modo convidado e o texto "Login indisponível no momento.", que aparece logo abaixo do botão depois do clique.

A abordagem técnica, pedida pelo dono, é a mais simples possível: tudo no `index.html` da raiz, que já existe, com o CSS embutido e um `<script>` embutido só para o clique. Não há arquivo novo de código, framework, build nem dependência. A conferência é manual, por roteiro.

## Technical Context

**Language/Version**: HTML5, CSS3 e JavaScript embutido mínimo (um único tratador de clique)

**Primary Dependencies**: Nenhuma

**Storage**: N/A. Nada é gravado no navegador (FR-008)

**Testing**: Verificação manual pelo roteiro de [quickstart.md](./quickstart.md); sem testes automatizados

**Target Platform**: Navegadores atuais de computador e celular, abrindo a página localmente (direto do arquivo ou por um servidor estático local)

**Project Type**: Site estático de página única

**Performance Goals**: O texto sobre o login aparece de forma percebida como imediata após o clique (SC-002); como ele já está no HTML, o clique só o revela

**Constraints**: Textos exatos, com acentuação correta (FR-001, FR-004, FR-009); mensagem do modo convidado centralizada na horizontal e na vertical, antes e depois do clique (FR-010); nenhum elemento entre mensagem, botão e texto (FR-002, FR-005); sem navegação e sem memória do clique (FR-007, FR-008); legibilidade sobre o fundo `#e5e5e5` (FR-012); nada se sobrepõe em telas estreitas ou baixas (SC-006)

**Scale/Scope**: 1 tela, 1 arquivo alterado, 3 elementos novos, 1 tratador de clique

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

A constituição em `.specify/memory/constitution.md` ainda é o modelo sem preencher: não há princípios ratificados, restrições nem regras de governança.

- **Antes da Phase 0**: não há gates a aplicar. Resultado: PASS, sem violações.
- **Depois da Phase 1**: reavaliado com o design pronto. Continua sem gates a aplicar. Resultado: PASS, sem violações.

Se a constituição for preenchida antes da implementação, este plano deve ser conferido contra ela.

## Project Structure

### Documentation (this feature)

```text
specs/002-botao-entrar/
├── plan.md              # Este arquivo
├── research.md          # Decisões técnicas e alternativas descartadas
├── data-model.md        # Registra que não há entidades nem armazenamento
├── quickstart.md        # Como abrir a página e roteiro de verificação manual
├── contracts/
│   └── tela-dashboard.md  # Contrato da tela (textos exatos, ordem, estados, clique)
├── checklists/
│   └── requirements.md  # Checklist da spec (já existente)
└── tasks.md             # Criado pelo /speckit-tasks, não por este plano
```

### Source Code (repository root)

```text
index.html               # A dashboard: marcação, CSS em <style> e o clique em <script>
```

**Structure Decision**: A feature altera apenas o `index.html` da raiz, criado pela 001. Nenhum arquivo de código é criado: o CSS continua no bloco `<style>` e o JavaScript fica em um bloco `<script>` no fim do `<body>`. Não há pastas `src/` nem `tests/`.

## Design

O comportamento esperado está em [contracts/tela-dashboard.md](./contracts/tela-dashboard.md), e as razões de cada escolha em [research.md](./research.md). Em resumo, o `index.html` passa a:

**Marcação** (dentro do `<body>`, nesta ordem):

1. `<h1>` com o texto "Dashboard".
2. O `<p>` já existente, com a mensagem do modo convidado, sem alteração de texto.
3. Um bloco que agrupa o botão e o texto sobre o login:
   - `<button type="button">` com o rótulo "Entrar";
   - `<p hidden>` com o texto "Login indisponível no momento.".
4. O bloco `<script>`.

**Estilo**:

- O `<body>` vira uma grade de três linhas, `1fr auto 1fr`, mantendo a altura mínima da janela e a margem interna atuais.
  - Linha 1: o título, alinhado ao topo e centralizado na horizontal.
  - Linha 2: a mensagem do modo convidado. Como as linhas 1 e 3 têm a mesma altura, a mensagem fica no centro vertical da tela.
  - Linha 3: o bloco do botão e do texto, alinhado ao topo da linha, logo abaixo da mensagem.
- A mensagem não se desloca quando o texto aparece, porque ele ocupa espaço da linha 3.
- A centralização vertical da mensagem e a ausência de deslocamento valem enquanto o conteúdo cabe na janela, isto é, enquanto o bloco do botão e do texto cabe na linha 3. Em tela baixa demais para caber tudo, as linhas crescem até caber o conteúdo e a página rola: a mensagem pode sair do centro vertical e subir quando o texto aparece, e vale só o edge case de tela baixa da spec (nada se sobrepõe e todo o conteúdo é alcançável pela rolagem). Isso não é falha do FR-010.
- Título e texto sobre o login em `#1a1a1a`, a cor da mensagem. Botão com fundo `#1a1a1a`, texto `#e5e5e5` e a fonte da página.
- Hierarquia visual, pelos tamanhos e pesos de fonte:
  - Título: o tamanho e o peso padrão do `<h1>` no navegador, `2em` (o dobro do tamanho base) em negrito. É o maior elemento da tela.
  - Mensagem do modo convidado, rótulo do botão e texto sobre o login: o tamanho base da página (`1em`, sem `font-size` próprio), em peso normal. O botão usa `font: inherit`, para não ficar com a fonte menor que o navegador dá aos botões.
  - Nenhuma regra de CSS define outro `font-size` ou `font-weight`.
- O indicador de foco padrão do navegador no botão é mantido.
- Nenhuma regra de CSS define `display` no texto sobre o login, para não anular o atributo `hidden`.

**Comportamento**:

- O script registra um tratador de clique no botão que apenas remove o estado oculto do texto (`hidden = false`). A operação é idempotente: cliques repetidos não mudam nada (FR-006).
- O botão é um `<button>` nativo, então Enter e Espaço disparam o mesmo tratador (FR-011).
- O script não navega, não abre janela, não faz requisição e não grava nada no navegador (FR-007, FR-008).

**O que não muda**: o texto e a aparência da mensagem do modo convidado, o fundo `#e5e5e5`, o `<title>` da aba, `lang`, `charset` e `viewport`.

## Pendências conhecidas

- **Conflito com a 001**, já aceito pelo dono na spec: a 001 diz que a mensagem é o único conteúdo da tela (o FR-005 da 001 é tratado na mesma revisão dela, conforme a spec). Este plano acrescenta um ponto da mesma natureza: o contrato e o plano da 001 dizem que a página não executa JavaScript. Nos pontos em conflito vale a 002; a 001 será revisada depois, na pasta dela, que esta feature não altera.
- **Passos do roteiro da 001 que deixam de valer**: o passo 3 do quickstart da 001 (nada além da mensagem na tela) não é mais atendido pela tela entregue aqui.

## Complexity Tracking

Sem violações a justificar.
