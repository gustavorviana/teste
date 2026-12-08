# Implementation Plan: Modo convidado na dashboard

**Branch**: `001-lista-de-convidados` | **Date**: 2026-12-07 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/001-lista-de-convidados/spec.md`

## Summary

A feature cria a versão mínima da dashboard: uma tela de fundo cinza claro com a mensagem "Você não está logado, pois é um convidado.". Como não existe login, toda pessoa que abre a dashboard é convidada e vê a mesma tela. Esta feature entrega só a mensagem; a spec admite na mesma tela o título "Dashboard", o botão "Entrar" e o texto "Login indisponível no momento.", que são definidos e entregues pela 002-botao-entrar.

A abordagem técnica, decidida pelo dono, é uma página estática pura: um único `index.html` na raiz do repositório, com o CSS embutido, sem framework, build, dependências ou JavaScript. A página roda só localmente e é conferida por um roteiro manual.

## Technical Context

**Language/Version**: HTML5 e CSS3 (sem JavaScript)

**Primary Dependencies**: Nenhuma

**Storage**: N/A

**Testing**: Verificação manual pelo roteiro de [quickstart.md](./quickstart.md); sem testes automatizados

**Target Platform**: Navegadores atuais de computador e celular, abrindo a página localmente (direto do arquivo ou por um servidor estático local)

**Project Type**: Site estático de página única

**Performance Goals**: A mensagem aparece assim que a página abre, sem ação da pessoa (SC-003); como o texto está no próprio HTML, não há carregamento adicional

**Constraints**: Além da mensagem, a tela só admite o título "Dashboard", o botão "Entrar" e o texto "Login indisponível no momento.", definidos pela 002-botao-entrar; nenhum outro elemento visível (FR-003, FR-005, SC-002); texto exato com acentuação correta, o que exige UTF-8 (FR-002); fundo cinza claro, distinto do branco, com texto escuro legível (FR-006, SC-005); mensagem inteira e legível em telas de celular e de computador; sem publicação nesta feature

**Scale/Scope**: 1 tela, 1 arquivo, 1 mensagem fixa entregue por esta feature (os três elementos admitidos pela FR-003 são da 002 e não são entregues aqui)

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

A constituição em `.specify/memory/constitution.md` ainda é o modelo sem preencher: não há princípios ratificados, restrições nem regras de governança.

- **Antes da Phase 0**: não há gates a aplicar. Resultado: PASS, sem violações.
- **Depois da Phase 1**: reavaliado com o design pronto. Continua sem gates a aplicar. Resultado: PASS, sem violações.

Se a constituição for preenchida antes da implementação, este plano deve ser conferido contra ela.

## Project Structure

### Documentation (this feature)

```text
specs/001-lista-de-convidados/
├── plan.md              # Este arquivo
├── research.md          # Decisões técnicas e alternativas descartadas
├── data-model.md        # Registra que não há entidades nem armazenamento
├── quickstart.md        # Como abrir a página e roteiro de verificação manual
├── contracts/
│   └── tela-dashboard.md  # Contrato da tela (texto exato, conteúdo admitido, aparência)
├── checklists/
│   └── requirements.md  # Checklist da spec (já existente)
└── tasks.md             # Criado pelo /speckit-tasks, não por este plano
```

### Source Code (repository root)

```text
index.html               # A dashboard: marcação e CSS embutido em <style>
```

**Structure Decision**: Um único arquivo `index.html` na raiz do repositório. Estar na raiz faz a dashboard abrir em `/` em qualquer servidor estático e também direto pelo arquivo. O CSS fica embutido porque o estilo é mínimo (centralização, cores e fonte). Não há pastas `src/` nem `tests/`: não existe código a organizar nem testes automatizados nesta feature.

## Design

O comportamento esperado está em [contracts/tela-dashboard.md](./contracts/tela-dashboard.md). Em resumo, o `index.html` deve:

- Declarar `lang="pt-BR"`, `<meta charset="utf-8">` e `<meta name="viewport" content="width=device-width, initial-scale=1">`.
- Ter `<title>Dashboard</title>`, que aparece só na aba do navegador. Ele é distinto do título "Dashboard" visível na tela, que a FR-003 admite e a 002-botao-entrar define.
- Ter no `<body>` o elemento de texto com a mensagem exata. Esta feature não acrescenta nenhum outro elemento visível; o título "Dashboard", o botão "Entrar" e o texto "Login indisponível no momento.", admitidos pela FR-003 e pela FR-005, são acrescentados pela 002.
- Centralizar a mensagem na horizontal e na vertical, ocupando a altura da janela, com uma margem interna para telas estreitas.
- Usar fundo cinza claro `#e5e5e5` em toda a janela, texto escuro `#1a1a1a` e a fonte padrão do sistema (FR-006).
- Não incluir JavaScript, links, imagens, favicon próprio nem recursos externos.

## Complexity Tracking

Sem violações a justificar.
