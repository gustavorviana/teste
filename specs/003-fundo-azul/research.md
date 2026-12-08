# Research: Fundo azul claro na dashboard

Não há pontos em aberto (nenhum NEEDS CLARIFICATION) no contexto técnico. As decisões abaixo vêm da leitura de `index.html` e da spec, incluindo a Revisão 1.

## Fundo a partir de 768px (já aplicado)

- **Decision**: As duas declarações de `background` de `index.html` (regras `html` e `body`) usam `#dbeafe`. Isso já está no arquivo e não muda na Revisão 1.
- **Rationale**: O fundo é definido nos dois lugares. Manter os dois iguais garante que a janela inteira fique azul claro, inclusive a área sem conteúdo (FR-002).
- **Alternatives considered**: Trocar só uma das regras, descartado porque pode aparecer área de outra cor. Extrair a cor para uma variável CSS ou para um arquivo `.css` separado, descartado porque o dono pediu o plano mínimo.

## Como aplicar as cores até 767px

- **Decision**: Um bloco `@media (max-width: 767px)` no fim do `<style>`, que define `background: #1e3a8a` em `html` e `body` e `color: #ffffff` em `body`.
- **Rationale**: É a menor mudança que atende à Revisão 1. A media query usa a largura da janela, como a spec define, e o navegador a reavalia sozinho ao redimensionar ou girar o aparelho, o que atende ao FR-006 sem JavaScript. As regras base ficam intactas, então a tela a partir de 768px continua idêntica (SC-004).
- **Alternatives considered**:
  - Inverter a lógica (azul marinho como base e `@media (min-width: 768px)` para o azul claro), descartado porque reescreve as regras já entregues sem ganho.
  - JavaScript ouvindo o redimensionamento, descartado porque o CSS resolve sozinho.
  - Detectar o tipo de aparelho, descartado porque a spec define que vale a largura da janela.
  - Sintaxe de intervalo `@media (width < 768px)`, descartada para manter a forma mais conhecida. A diferença só aparece em larguras fracionárias entre 767px e 768px, que podem ocorrer com zoom: com `max-width: 767px`, uma janela de 767,5px fica azul claro. A spec só trata de 767px e 768px exatos.

## Ordem das regras

- **Decision**: O bloco `@media` fica depois das regras base `html` e `body`.
- **Rationale**: As regras de dentro do bloco têm a mesma especificidade das regras base. Com especificidade igual, vale a que aparece por último.
- **Alternatives considered**: Aumentar a especificidade ou usar `!important`, descartado por ser desnecessário.

## Cor do texto

- **Decision**: `#1a1a1a` a partir de 768px, sem mudança; `#ffffff` até 767px.
- **Rationale**: As duas cores estão fixadas na spec (FR-003). O contraste fica bem acima do mínimo de 4,5:1 que o SC-003 exige (WCAG, texto normal) nos dois casos: cerca de 14:1 para `#1a1a1a` sobre `#dbeafe` e cerca de 10:1 para o branco sobre `#1e3a8a`.
- **Alternatives considered**: Nenhuma; as cores foram definidas pelo dono.

## Verificação

- **Decision**: Verificação manual no navegador, descrita em `quickstart.md`, nas duas larguras e no limite exato.
- **Rationale**: O projeto não tem testes automatizados nem ferramenta de build, e a mudança é visual.
- **Alternatives considered**: Adicionar uma ferramenta de teste automatizado, descartado por estar fora do plano mínimo.
