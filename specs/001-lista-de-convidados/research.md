# Research: Modo convidado na dashboard

**Feature**: `001-lista-de-convidados` | **Date**: 2026-12-07

O repositório não tinha código nem stack definida, e a constituição do projeto ainda é o modelo sem preencher. Todas as decisões abaixo foram tomadas pelo dono da feature na conversa de planejamento. Não resta nenhum item NEEDS CLARIFICATION.

## 1. Tecnologia da dashboard

- **Decision**: Página estática pura em HTML5 e CSS3, sem framework, sem build e sem dependências.
- **Rationale**: A spec pede uma única mensagem em uma tela em branco (FR-002, FR-003). Uma página estática entrega isso sem nada para instalar, compilar ou manter.
- **Alternatives considered**:
  - React + Vite: traria build e dependências para exibir uma frase.
  - Next.js: traria servidor e rotas pensando em um login que está fora do escopo da spec.

## 2. Onde a dashboard roda

- **Decision**: Somente local por enquanto, sem publicação. A dashboard abre na raiz (`/`).
- **Rationale**: A spec não pede publicação, e a dashboard é a única tela do produto hoje.
- **Alternatives considered**: GitHub Pages, Vercel e servidor próprio, descartados por ora; um caminho `/dashboard`, descartado por não haver outra tela que dispute a raiz.

## 3. Organização dos arquivos

- **Decision**: Um único `index.html` na raiz do repositório, com o CSS embutido em um bloco `<style>`.
- **Rationale**: É a forma mais simples de a página abrir em `/`: servidores estáticos entregam `index.html` na raiz, e o arquivo também abre direto no navegador. Com tão pouco estilo, um arquivo `.css` separado não se paga.
- **Alternatives considered**: Pasta própria (por exemplo `src/`) e folha de estilo separada, apresentadas ao dono e não escolhidas.

## 4. Verificação

- **Decision**: Verificação manual, seguindo o roteiro de [quickstart.md](./quickstart.md).
- **Rationale**: Para uma página estática com uma frase, o roteiro manual cobre todos os critérios da spec sem adicionar dependências.
- **Alternatives considered**: Teste automatizado com Playwright, descartado por exigir Node e dependências que o resto da feature não usa.

## 5. Aparência

- **Decision**: Mensagem centralizada na tela (horizontal e verticalmente), fundo branco, texto escuro, fonte padrão do sistema.
- **Rationale**: Atende "tela em branco com a mensagem" e o edge case de a mensagem aparecer inteira e legível em celular e computador.
- **Alternatives considered**: Texto simples no canto superior esquerdo.

## 6. Título da aba do navegador

- **Decision**: `<title>` com o texto "Dashboard".
- **Rationale**: Toda página HTML precisa de um `<title>`. Ele aparece só na aba do navegador, não na tela, então não fere a FR-003. "Dashboard" é neutro e não menciona login (FR-005).
- **Alternatives considered**: "Modo convidado" e a própria mensagem.

## Cuidados técnicos decorrentes das decisões

- **Acentuação**: o arquivo deve ser salvo em UTF-8 e declarar `<meta charset="utf-8">`, para que "Você" e "está" apareçam corretos (FR-002, SC-001).
- **Idioma**: `<html lang="pt-BR">`.
- **Telas pequenas**: `<meta name="viewport" content="width=device-width, initial-scale=1">` e uma margem interna, para que a mensagem quebre linha em vez de cortar no celular.
- **Sem JavaScript**: a mensagem está no próprio HTML, então aparece assim que a página abre (SC-003) e é sempre a mesma (SC-004).
