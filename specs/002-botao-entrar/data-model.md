# Data Model: Botão "Entrar" e título na dashboard

**Feature**: `002-botao-entrar` | **Date**: 2026-12-08

Esta feature não tem modelo de dados.

- **Entidades**: nenhuma. Não existe usuário nem login; toda pessoa continua convidada (FR-007, FR-013).
- **Armazenamento**: nenhum. Nada é gravado em banco, arquivo, cookie ou armazenamento do navegador (FR-008).

## Estado da tela

O único estado é passageiro e vive só na página aberta: se o texto sobre o login está visível.

| Estado | Texto "O login ainda não está disponível." |
|--------|--------------------------------------------|
| Inicial | Oculto |
| Avisado | Visível |

Transições:

- **Inicial → Avisado**: clique em "Entrar", ou acionamento pelo teclado (FR-004, FR-011).
- **Avisado → Avisado**: novos cliques em "Entrar" não mudam nada (FR-006).
- **Qualquer estado → Inicial**: recarregar ou abrir a página de novo (FR-008).

Não existe transição de Avisado para Inicial dentro da mesma página aberta.

Os textos e a disposição da tela estão em [contracts/tela-dashboard.md](./contracts/tela-dashboard.md).
