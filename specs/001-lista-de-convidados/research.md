# Research: Modo convidado na dashboard

**Feature**: `001-lista-de-convidados` | **Date**: 2026-12-07

O repositório não tinha código nem stack definida, e a constituição do projeto ainda é o modelo sem preencher. As decisões abaixo foram tomadas pelo dono da feature na conversa de planejamento e na spec, exceto o tom exato do cinza (item 6), que a spec deixa a cargo do plano. Não resta nenhum item NEEDS CLARIFICATION.

## 1. Tecnologia da dashboard

- **Decision**: Página estática pura em HTML5 e CSS3, sem framework, sem build e sem dependências.
- **Rationale**: A spec pede uma mensagem fixa de texto (FR-002) e, além dela, só admite os três elementos definidos pela 002-botao-entrar (FR-003), que não são entregues por esta feature. Uma página estática entrega isso sem nada para instalar, compilar ou manter.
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

- **Decision**: Mensagem centralizada na tela (horizontal e verticalmente), fundo cinza claro, texto escuro, fonte padrão do sistema.
- **Rationale**: Atende a FR-006 e o edge case de a mensagem aparecer inteira e legível em celular e computador. O fundo cinza claro foi decidido pelo dono na spec, depois da primeira versão deste plano, que previa fundo branco.
- **Alternatives considered**: Texto simples no canto superior esquerdo; fundo branco, substituído pela decisão do dono.

## 6. Tom do cinza e cor do texto

- **Decision**: Fundo `#e5e5e5` e texto `#1a1a1a`.
- **Rationale**: A spec deixa o tom exato a cargo do plano, desde que seja claramente cinza e mantenha o texto escuro legível. `#e5e5e5` é um cinza neutro que se distingue do branco a olho nu (SC-005) sem escurecer a tela. O contraste com `#1a1a1a` fica acima de 13:1, bem além do mínimo de 7:1 do nível AAA da WCAG.
- **Alternatives considered**: Cinzas mais claros, como `#f5f5f5`, que em muitas telas se confundem com branco; cinzas mais escuros, como `#cccccc`, que já não seriam percebidos como "claro".

## 7. Título da aba do navegador

- **Decision**: `<title>` com o texto "Dashboard".
- **Rationale**: Toda página HTML precisa de um `<title>`. Ele aparece só na aba do navegador, não na tela, e por isso é distinto do título "Dashboard" visível que a FR-003 admite e a 002-botao-entrar define. "Dashboard" é neutro e coincide com esse título visível.
- **Alternatives considered**: "Modo convidado" e a própria mensagem.

## Cuidados técnicos decorrentes das decisões

- **Acentuação**: o arquivo deve ser salvo em UTF-8 e declarar `<meta charset="utf-8">`, para que "Você" e "está" apareçam corretos (FR-002, SC-001).
- **Idioma**: `<html lang="pt-BR">`.
- **Telas pequenas**: `<meta name="viewport" content="width=device-width, initial-scale=1">` e uma margem interna, para que a mensagem quebre linha em vez de cortar no celular.
- **Sem JavaScript**: a mensagem está no próprio HTML, então aparece assim que a página abre (SC-003) e é sempre a mesma (SC-004).
