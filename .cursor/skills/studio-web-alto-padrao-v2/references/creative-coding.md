# Modo Experimental / Creative Coding (Nivel Awwwards)

Consulte este arquivo **somente** quando o projeto for classificado como **Modo 2 (Experimental / Creative Coding)** no No 0 (ex: galerias de arte, portfolios autorais, estudios criativos, marcas culturais, lancamentos imersivos).

## 1. Quando Usar Creative Coding

No Modo 2, o site deixa de ser apenas uma vitrine editorial calma e se torna uma **experiencia interativa autoral**. Aqui e permitido usar:

- **3D Narrativo (Three.js / React Three Fiber):** Cenas 3D, museus virtuais, objetos escultoricos ou ambientes que respondem ao scroll ou ao ponteiro.
- **Fisica Real (Matter.js / Rapier):** Elementos interativos com gravidade, colisoes, arraste (*drag*) ou *ragdoll* (ex: footers interativos, colecoes fisicas).
- **Shaders & WebGL (GLSL):** Distorcoes sutis de imagem ao scroll/hover, fundos atmosfericos organicos, transicoes liquidas.
- **Splash Intros & Coreografia Pesada:** Aberturas autorais (ex: stencil, preloader cinematografico curto < 2.2s) e secoes com *pin* e transicoes coreografadas de capitulo.

## 2. Regra de Ouro: Autoral, Nao Caotico

- **1 protagonista por cena:** Nunca misture Three.js + fisica pesada + particulas + texto piscando na mesma dobra. Cada capitulo tem UM momento protagonista.
- **Contraste de ritmo:** Alterne momentos de alta densidade interativa com pausas silenciosas (espaco negativo generoso e tipografia limpa).
- **Refinamento cirurgico:** Ao ajustar fisica, iluminacao, camera ou shader, altere **uma variavel por vez** e valide no preview antes de empilhar mudancas.

## 3. Engenharia de Performance (Obrigatorio para 60fps)

- **Lazy Loading de Canvas:** Carregue componentes Three.js / Matter.js com `dynamic(..., { ssr: false })` e inicialize apenas quando a secao estiver proxima da viewport (`IntersectionObserver`).
- **Cleanup Rigoroso de Memoria:** Ao desmontar componentes (`useEffect` cleanup), sempre execute `dispose()` em geometrias, materiais, texturas e renderizadores WebGL, e limpe `Engine.clear` / `Runner.stop` no Matter.js.
- **Sincronizacao Lenis + GSAP:** Mantenha um unico `requestAnimationFrame` (ou `gsap.ticker`) comandando Lenis e ScrollTrigger.
- **Limite de DPR:** Trave o `devicePixelRatio` do canvas em no maximo `Math.min(window.devicePixelRatio, 2)`.
- **Assets 3D leves:** Prefira geometrias procedurais ou modelos `.glb` comprimidos (Draco) abaixo de 3MB.

## 4. Fallback Obrigatorio para Mobile e Acessibilidade

- **Mobile (`< 768px`):** Nunca rode simulacoes pesadas de fisica ou WebGL complexo que derrubem FPS no celular. Forneca fallback elegante (imagem estatica de alta qualidade, video leve em loop ou animacao CSS/GSAP limpa) mantendo a mesma identidade visual.
- **Reduced Motion:** Respeite `prefers-reduced-motion: reduce`, pausando loops continuos de fisica/3D e exibindo o estado final legivel.
