# Arsenal Visual (21st.dev + Open-Source) e Motion Cirurgico (V2.4)

Consulte no No 1 (motion de referencias), No 2 (componentes/efeitos) e No 4 (motion em camadas). Busque e anime **somente** no idioma visual do Profile ativo.

## 1. Arsenal Visual (Fim dos Componentes Simples Demais)

Nao construa componentes complexos do zero com `divs` basicas quando houver arsenal superior:

- **Prioridade 1 — 21st.dev MCP (se conectado):** Antes de Hero, menus, Bento, carrosseis, Testimonials/Reviews/Marquee (Profile B), galerias curatoriais (Profile A), cards com spotlight/tilt ou botoes magneticos, busque componentes de alto craft **alinhados ao Profile ativo** e adapte a paleta/tipografia do `PROJECT_CONTEXT.md`.
- **Prioridade 2 — Fallback Open-Source:** Se o MCP estiver inativo, inspire-se em **React Bits**, **Magic UI** e **Aceternity UI** com Tailwind + GSAP / Framer Motion.
- **Regra Anti-Flatten (obrigatoria):** Preserve riqueza visual, profundidade, masks, glows controlados, hover e micro-interacoes. **Adapte apenas** tokens hex, tipografia do Profile e copy. Strip para wireframe seco e BLOQUEANTE — vale para A e B.
- **Acabamento Tatil Obrigatorio:** Evite secoes chapadas. Use grain sutil (`opacity 0.03`), hairlines (`1px`), midia tratada (zero fundo branco estourado em tema dark — §7) e micro-interacoes.
- **Profile B — Product-First:** Cards/showcases com imagem de produto + hover rico; Reviews/Marquee reais quando houver prova.
- **Profile A — Artwork/Project-First:** Componentes de galeria/portfolio com enquadramento curatorial amplo — nao substitua obra por bloco tipografico vazio.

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
3. **Respond (Responder):** Confirma acoes do usuario (ex: hover states, botoes magneticos, feedback de clique/foco, preview de produto).

## 4. Framework de Engenharia Reversa de Referencias (5 Pontos)

Ao analisar um site premiado no No 1, extraia:
1. **Sequence:** Qual elemento entra primeiro e qual a ordem de leitura?
2. **Trigger:** Load, viewport, progresso do scroll ou hover/click?
3. **Timing:** Feedback (150–300ms), reveals (500–800ms) ou transicoes de capitulo (900ms+)?
4. **Easing:** Ease-out organico, ease-in-out ou linear no scroll?
5. **Repetition:** Quais 2 ou 3 padroes se repetem pela pagina formando a assinatura da marca?

Escolha referencias do **mesmo Niche Visual Profile** (A editorial vs B retail/product) para nao importar motion/tipografia errados.

## 5. Construcao de Motion em Camadas

1. **Camada 1 - Reveal e Stagger:** Entrada suave com opacidade + leve `y` e stagger de 60ms a 120ms.
2. **Camada 2 - Hover e Micro-interactions:** Respostas tatil-visuais consistentes em botoes, links, cards de produto e menus — **nao remova** ao adaptar componentes do arsenal.
3. **Camada 3 - Depth e Sequencing:** Parallax sutil em midias, coreografia do Hero e transicoes entre secoes.
4. **Camada 4 - Efeitos Assinatura:** 1 a 2 efeitos modernos de alto impacto escolhidos cirurgicamente para o nicho e o Profile.

## 6. Catalogo de Efeitos Cirurgicos de Alto Valor

Calibre a escolha ao Niche Visual Profile (nao force editorial em retail):

- **Masked Editorial Text Reveal:** Linhas reveladas de dentro de uma mascara (`overflow-hidden`) com easing expo-out. *(forte em Profile A; use com parcimonia em B)*
- **Scroll-Linked Media Scale / Clip-Path:** Midia que expande ou revela via `clip-path` sincronizado ao scroll (`scrub`).
- **Pinned Horizontal Showcase / Chapter Stack:** Secao fixada (`pin`) onde o scroll move projetos/produtos horizontalmente ou empilha cards com profundidade.
- **Magnetic CTA & Interactive Cursor Cue:** Botoes com leve atracao magnetica e/ou cursor contextual sobre midias clicaveis.
- **Interactive Hover Media Preview:** Lista ou grid onde o hover revela midia flutuante / preview de produto (com fallback empilhado no mobile). *(essencial em catalogos Profile B)*
- **Product Card Spotlight / Tilt / Media Swap:** Cards de produto com profundidade tatil e resposta clara ao hover. *(obrigatorio em catalogos de produtos fisicos)*
- **Ambient Kinetic Typography / Smooth Marquee:** Faixa tipografica ou logotipos em movimento continuo reagindo a direcao/velocidade do scroll — em Profile B, preferir logos/produtos a manifesto vazio.
- **Bento Grid com Micro-Visualizacoes Vivas:** Grade assimetrica onde cada bloco tem interacao real ao hover.
- **Atmospheric WebGL / Subtle Gradient Mesh:** Fundo atmosferico organico de baixo contraste reagindo ao ponteiro.

## 7. Performance e Acessibilidade

- Anime propriedades aceleradas por GPU (`transform`, `opacity`, `clip-path`).
- Respeite `prefers-reduced-motion` e garanta que nenhum elemento fique travado em `opacity: 0`.
- Simplifique efeitos de hover/scroll pesado no mobile para manter 60fps — simplificar no mobile **nao** autoriza achatar o desktop.
