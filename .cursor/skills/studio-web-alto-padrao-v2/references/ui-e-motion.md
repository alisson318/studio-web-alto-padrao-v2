# Arsenal Visual (21st.dev + Open-Source) e Motion Cirurgico

Consulte este arquivo no No 1 (analise de motion de referencias), no No 2 (escolha de componentes e efeitos) e no No 4 (implementacao de motion em camadas).

## 1. Arsenal Visual (Fim dos Componentes Simples Demais)

Nao construa componentes complexos ou interativos do zero com `divs` basicas quando houver um arsenal superior disponivel:

- **Prioridade 1 — 21st.dev MCP (se conectado no Cursor):** Antes de codar Hero, menus interativos, Bento Grids, carrosseis, cards com spotlight/tilt ou botoes magneticos, consulte o MCP do `21st.dev` para buscar e adaptar componentes polidos para a paleta e tipografia travadas no `PROJECT_CONTEXT.md`.
- **Prioridade 2 — Fallback Open-Source de Alto Padrao:** Se o MCP do `21st.dev` nao estiver ativo, construa componentes inspirados na qualidade de **React Bits**, **Magic UI** e **Aceternity UI** usando Tailwind + GSAP / Framer Motion.
- **Acabamento Tatil Obrigatorio:** Evite secoes "chapadas" (apenas cor solida + texto). Adicione profundidade real: grain/noise sutil (`opacity 0.03`), hairlines (`1px`), recortes de midia/detalhe, mascaras de imagem ou micro-interacoes que respondam ao cursor/scroll.

## 2. Stack Padrao

- **Framework:** Next.js (App Router) + React + TypeScript.
- **Estilizacao:** Tailwind CSS + CSS variables em `globals.css` para tokens de cor, tipografia e espacamento.
- **Animacoes e Scroll:** GSAP (com ScrollTrigger) e/ou Framer Motion (Motion).
- **Smooth Scroll:** Lenis (sincronizado ao ScrollTrigger quando usar GSAP).
- **Documentacao Atualizada:** Se o MCP `Context7` estiver disponivel, consulte-o antes de escrever codigo dependente de versao.

## 3. As 3 Funcoes do Motion e Interaction

Antes de adicionar qualquer animacao, valide se ela cumpre pelo menos uma destas funcoes:

1. **Guide (Guiar):** Direciona a ordem de leitura (ex: headline antes da imagem; stagger em listas).
2. **Connect (Conectar):** Mostra continuidade entre capitulos (ex: transicao suave de fundo, escala vinculada ao scroll).
3. **Respond (Responder):** Confirma acoes do usuario (ex: hover states, botoes magneticos, feedback de clique/foco).

## 4. Framework de Engenharia Reversa de Referencias (5 Pontos)

Ao analisar um site premiado no No 1, extraia:
1. **Sequence:** Qual elemento entra primeiro e qual a ordem de leitura?
2. **Trigger:** Load, viewport, progresso do scroll ou hover/click?
3. **Timing:** Feedback (150–300ms), reveals (500–800ms) ou transicoes de capitulo (900ms+)?
4. **Easing:** Ease-out organico, ease-in-out ou linear no scroll?
5. **Repetition:** Quais 2 ou 3 padroes se repetem pela pagina formando a assinatura da marca?

## 5. Construcao de Motion em Camadas

1. **Camada 1 - Reveal e Stagger:** Entrada suave com opacidade + leve `y` e stagger de 60ms a 120ms.
2. **Camada 2 - Hover e Micro-interactions:** Respostas tatil-visuais consistentes em botoes, links, cards e menus.
3. **Camada 3 - Depth e Sequencing:** Parallax sutil em midias, coreografia do Hero e transicoes entre secoes.
4. **Camada 4 - Efeitos Assinatura:** 1 a 2 efeitos modernos de alto impacto escolhidos cirurgicamente para o nicho.

## 6. Catalogo de Efeitos Cirurgicos de Alto Valor

- **Masked Editorial Text Reveal:** Linhas reveladas de dentro de uma mascara (`overflow-hidden`) com easing expo-out.
- **Scroll-Linked Media Scale / Clip-Path:** Midia que expande ou revela via `clip-path` sincronizado ao scroll (`scrub`).
- **Pinned Horizontal Showcase / Chapter Stack:** Secao fixada (`pin`) onde o scroll move projetos horizontalmente ou empilha cards com profundidade.
- **Magnetic CTA & Interactive Cursor Cue:** Botoes com leve atracao magnetica e/ou cursor contextual sobre midias clicaveis.
- **Interactive Hover Media Preview (Lista Editorial):** Lista tipografica onde o hover revela midia flutuante acompanhando o cursor (com fallback empilhado no mobile).
- **Ambient Kinetic Typography / Smooth Marquee:** Faixa tipografica ou logotipos em movimento continuo reagindo a direcao/velocidade do scroll.
- **Bento Grid com Micro-Visualizacoes Vivas:** Grade assimetrica onde cada bloco tem interacao real ao hover.
- **Atmospheric WebGL / Subtle Gradient Mesh:** Fundo atmosferico organico de baixo contraste reagindo ao ponteiro.

## 7. Performance e Acessibilidade

- Anime propriedades aceleradas por GPU (`transform`, `opacity`, `clip-path`).
- Respeite `prefers-reduced-motion` e garanta que nenhum elemento fique travado em `opacity: 0`.
- Simplifique efeitos de hover/scroll pesado no mobile para manter 60fps.
