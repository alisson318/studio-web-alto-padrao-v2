---
name: studio-web-alto-padrao-v2
description: Orquestra a criacao de websites e landing pages de alto padrao (nivel Awwwards, Godly, Siteinspire) nos modos Editorial/Alto Ticket e Experimental/Creative Coding, usando arquitetura multi-agente, pesquisa baseada em evidencias reais, Arsenal Visual (21st.dev MCP com fallback open-source), direcao de arte sem ambiguidade, motion cirurgico, economia de tokens e auditoria critica adversarial. Use sempre que o usuario pedir para criar, desenhar, planejar ou programar um site, landing page, portfolio ou pagina web premium para qualquer nicho ou cliente, ou quando quiser elevar um site existente ao padrao de agencia.
---

# Studio Web Alto Padrao (V2.4 — Clean Production Release)

Skill de orquestracao multi-agente para projetar e construir websites de alto impacto visual e alto valor percebido. Aplica **carregamento progressivo** e **higiene de contexto**: leia os arquivos em `references/` apenas na etapa indicada e **somente as regras do Profile ativo** (A ou B) para economizar tokens e evitar *Context Rot*.

## Progressive Disclosure (V2.4)

1. **Trave um Profile unico** no No 0 e confirme no No 1: **Profile A OU Profile B** — nunca os dois.
2. **Aplique apenas as regras visuais do Profile ativo.** Nao misture prova social de Google/estrelas (Profile B) em galeria de arte/arquitetura (Profile A). Nao misture serifa editorial / manifesto tipografico (Profile A) em varejo, games ou comercio local (Profile B).
3. **Leitura sob demanda:** `criterios-alto-padrao.md` e `ui-e-motion.md` no No 1–2; `anti-ia.md` no No 2 e No 5; `regras-produto-e-execucao.md` no No 2+ (lotes, midia, prova social, harmonia) filtrando secoes pelo Profile; `checklist-qa.md` nos Gates; `creative-coding.md` so no Modo 2; `operacao-cursor.md` no No 0 se Cursor/Claude Code.
4. **Arsenal 21st.dev permanece ativo** em ambos os Profiles: busque secoes de alto craft alinhadas ao Profile (Anti-Flatten — preserve profundidade e micro-interacoes; adapte so paleta + copy).
5. **Protocolo em 3 lotes:** Lote 1 = Plan + Hero; Lote 2 = Capitulos 2–4 em chat limpo; Lote 3 = Capitulos 5–6 + Footer + QA em chat limpo.

## Quando Usar

- Criacao de landing pages, sites institucionais, portfolios ou experiencias web interativas de alto padrao.
- Redesign completo de uma empresa real ou de referencia para elevar posicionamento e impacto visual.
- Planejamento de arquitetura narrativa, direcao de arte, copy real e coreografia de motion para qualquer nicho.

## Arquitetura do Fluxo (Grafo de Execucao)

Execute as etapas na ordem exata abaixo. Nunca pule para o codigo antes de atingir **95% de confianca** no escopo, concluir a pesquisa com evidencias e passar pelos checkpoints de aprovacao.

### No 0 - Intake, Escolha de Modo, Perfil Visual e Isolamento de Contexto

Antes de iniciar qualquer pesquisa ou codigo:

1. Verifique se o usuario forneceu informacoes minimas: nome/nicho do negocio (ou URL da empresa de referencia), objetivo principal do site, idioma final do site (atencao: mesmo que o prompt seja em ingles, respeite o idioma pedido para o site), publico-alvo e assets disponiveis.
2. **Defina o Modo do Projeto** (pergunte se nao estiver obvio):
   - **Modo 1 - Editorial / Alto Ticket:** Empresas, clinicas, arquitetura, turismo, servicos B2B/B2C. Foco em elegancia, acabamento tatil, conversao e 1 a 2 efeitos assinatura cirurgicos.
   - **Modo 2 - Experimental / Creative Coding:** Galerias de arte, portfolios autorais, estudios criativos, marcas culturais e lancamentos de impacto. Libera Three.js, Matter.js (fisica), shaders/WebGL e splash intros autorais. (Neste modo, leia `references/creative-coding.md` no No 2 e No 4).
3. **Defina e trave o Niche Visual Profile (obrigatorio — um so; nao assuma Editorial por padrao):**
   - **Profile A — Editorial / High-Ticket / Galeria / Arquitetura / Luxo:** Tipografia calma, serifas permitidas, espaco negativo generoso, obra/projeto em primeiro plano, prova social via curadoria/imprensa/premios (nao carrossel Google por default).
   - **Profile B — Retail / Product / Games / Tech / Local Commerce / Servicos Locais:** Tipografia sans-serif/display moderna e forte (**proibido serifa jornalistica/editorial como default**), product-first, UI tatil, prova social via Testimonials/Reviews/Marquee reais + Maps quando cabivel.
   - Crave **Profile A OU B** no `PROJECT_CONTEXT.md`. A partir daqui, ignore regras do Profile inativo.
4. Se faltar informacao critica (abaixo de 95% de clareza), pare e faca de 3 a 5 perguntas diretas antes de prosseguir.
5. Crie (ou atualize) na raiz do projeto um arquivo `PROJECT_CONTEXT.md` enxuto (< 200 linhas, funcionando como indice de decisoes, tokens, links e aprendizados curtos) para isolar este cliente.
6. Se estiver operando no Cursor ou Claude Code, leia `references/operacao-cursor.md` para aplicar gestao de modelos, economia de tokens e `git commit` previo.

### No 1 - Scouts em Paralelo + Lock do Profile (Pesquisa Baseada em Evidencias Reais)

**Confirme o Profile travado (A ou B).** Toda pesquisa, referencia e regra visual deste No em diante deve servir **somente** ao Profile ativo.

Se a ferramenta suportar subagentes paralelos, dispare os 3 Scouts com contexto isolado (preferindo modelos rapidos/economicos e exigindo retorno apenas de resumo objetivo no `PROJECT_CONTEXT.md`). Caso contrario, execute sequencialmente.

**Regra Anti-Teatro:** E estritamente proibido inventar referencias ou citar sites de memoria sem verificacao. Se houver busca web, pesquise ao vivo e registre URLs reais. Se nao houver acesso web, declare a limitacao e peca 2 a 3 URLs ou prints ao usuario.

1. **Scout de Cliente:** Pesquise o site real, redes sociais, proposta de valor, produtos/servicos reais, diferenciais, tom de voz e provas existentes. Identifique se vende **produtos fisicos** (consoles, games, gear, itens tangiveis) — isso trava a regra de catalogo visual. Em Profile A, mapeie acervo/obras/projetos; em Profile B, mapeie SKUs e reviews reais.
2. **Scout de Mercado:** Analise 2 a 3 concorrentes diretos reais (com URLs) para mapear cliches visuais e argumentos repetidos a evitar.
3. **Scout de Referencias (Awwwards / Godly / Siteinspire):** Busque 3 a 5 sites premiados reais (com URLs) **do mesmo Niche Visual Profile**. Leia `references/criterios-alto-padrao.md` e `references/ui-e-motion.md` para extrair Visao Raio-X (5 a 6 blocos) e linguagem de motion (Sequence, Trigger, Timing, Easing, Repetition) **filtradas ao Profile ativo**.

### No 2 - Diretor de Arte (Sintetizador) + Pre-Auditoria Adversarial

Leia `references/criterios-alto-padrao.md` (secao do Profile ativo), `references/anti-ia.md`, `references/ui-e-motion.md` e `references/regras-produto-e-execucao.md` (lotes + secoes do Profile ativo; e `references/creative-coding.md` se Modo 2).

1. Sintetize as pesquisas em um **Build Plan em 6 Partes** salvo no `PROJECT_CONTEXT.md` (**zero ambiguidade**: crave fontes, hex, grid e decisoes exatas; nunca escreva "A ou B"):
   - **Context, Modo & Niche Visual Profile:** Marca, publico, idioma, sensacao, Modo (1 ou 2) e **Profile unico (A ou B)** com justificativa.
   - **Stack & Arsenal Visual:** Next.js (App Router) + TypeScript + Tailwind CSS + GSAP / Framer Motion + Lenis. **Arsenal Visual:** se o MCP `21st.dev` estiver disponivel, use-o como fonte prioritaria para componentes de alto craft **do Profile ativo**; senao, fallback React Bits / Magic UI / Aceternity UI. **Anti-Flatten:** preserve riqueza, profundidade e micro-interacoes — mude apenas paleta e copy. No Modo 2, adicione Three.js / Matter.js conforme o conceito.
   - **Structure & Copy Real (Flow Narrativo):** Secoes Identidade -> Credibilidade -> Desejo -> Exploracao -> Seguranca -> Acao, Raio-X, **copy real do Hero** no idioma final e titulos dos capitulos. Profile B: zero manifesto filler. Profile A: obra/projeto protagonistas — nao pagina so de texto.
   - **Direcao Visual Exata (Tokens):** Hex, fontes (Primary/Secondary/Tertiary) com `clamp()` alinhadas ao Profile ativo, grid, acabamento tatil e respiro vertical (`py-20`–`py-28` Hero→Cap. 2).
   - **Estrategia de Midia & Prova Social:** Origem real das imagens; harmonia cromatica (zero recorte branco estourado em tema dark). Profile B: catalogo product-first + Testimonials/Reviews do 21st quando houver prova real. Profile A: curadoria/imprensa/premios — sem carrossel Google por default. Produtos fisicos: cards com foto real (nunca SVG wireframe).
   - **Behavior, Motion Cirurgico & Constraints:** Responsividade, motion base, 1–2 Efeitos Assinatura (Modo 1) ou protagonistas interativos com fallback mobile (Modo 2) e proibicoes de `references/anti-ia.md` + `regras-produto-e-execucao.md` do Profile ativo.
2. **Pre-Auditoria Adversarial (Agente Critico):** Audite o plano usando o Gate 1 de `references/checklist-qa.md`. O Critico e **obrigado a apontar pelo menos 2 fraquezas, cliches ou riscos reais** e corrigi-los antes de liberar.

**CHECKPOINT HUMANO 1 (Pausa Obrigatoria):**
Apresente o resumo executivo do **Build Plan + Niche Visual Profile + Direcao Visual Exata + Copy Real do Hero + Estrategia de Midia/Prova Social + Arsenal Visual/Efeitos + Relatorio do Critico**. Nao escreva codigo antes do "ok".

### No 3 - Fundacao Tecnica + Construcao do Hero (Lote 1)

Apos aprovacao do Checkpoint 1 — alinhado ao **Protocolo de Execucao em Lotes** de `references/regras-produto-e-execucao.md`:

1. **Seguranca Git:** Oriente ou faca `git commit` limpo antes de iniciar.
2. **Fundacao enxuta (Anti-Overengineering):** Configure pastas, `global styles`, tokens exatos, Lenis e setup de animacao sem abstracoes desnecessarias.
3. **Construa apenas o Hero (Lote 1):** Navegacao minima + Hero com copy real, tokens aprovados e acabamento rico via 21st.dev MCP se ativo (**Anti-Flatten**; remova sobras de template). Controles internos: `relative`/`absolute` na secao — **nunca** `position: fixed` vazando.
4. **Auditoria do Hero (Gate 2):** Inspecione no preview local usando `references/checklist-qa.md`. Refine uma variavel por vez em no maximo 2 ciclos.
5. **Checkpoint local:** `git commit` local no repo do cliente -> **PAUSA**. Nunca faca push de repos de teste de cliente para o repositorio da skill.

**CHECKPOINT HUMANO 2 (Pausa Obrigatoria):**
Apresente o Hero pronto para validacao visual. So avance apos aprovacao — preferencialmente em **novo chat limpo** lendo `@PROJECT_CONTEXT.md`.

### No 4 - Construcao dos Capitulos + Motion em Camadas (Lotes 2 e 3 — chats limpos)

**Leitura obrigatoria:** `references/regras-produto-e-execucao.md` (secoes do Profile ativo) e, se Modo 2, `references/creative-coding.md`. O No 4 **nunca** deve ser executado inteiro de uma so vez. Cada lote termina com `git commit` local no repo do cliente (nunca push de repos de teste para o repositorio da skill).

#### Lote 1 (ja concluido no No 3 — Hero)
Planejamento + Fundacao + Navbar + Hero + QA Gate 2 + `git commit` local -> **PAUSA**.

#### Lote 2 (Chat 2 — Novo Chat limpo) — Capitulos 2 a 4
Leia `@PROJECT_CONTEXT.md` + regras do Profile ativo e construa **apenas**:

1. **Capitulos 2 a 4:** Credibilidade (prova social contextual ao Profile), Desejo e Catalogo/Exploracao — com componentes 21st.dev ou fallback (**Anti-Flatten**). Profile B: product-first, grid fechado, max 1 CTA solido por dobra. Profile A: obra/projeto em primeiro plano, sem manifesto vazio.
2. **Catalogo de Produtos Fisicos (se aplicavel):** Showcases com imagem real/curada — nunca SVG wireframe nem lista seca.
3. **Motion em Camadas (parcial):** Camada 1 (Reveal/Stagger) e Camada 2 (Hover/Micro-interactions).
4. **QA visual desktop/mobile** dos capitulos 2–4 + `git commit` local -> **PAUSA**.

#### Lote 3 (Chat 3 — Novo Chat limpo) — Capitulos 5 a 6 + Footer + QA Final
Leia `@PROJECT_CONTEXT.md` + regras do Profile ativo e construa:

1. **Capitulos 5 a 6 + Footer:** Seguranca/Acao e encerramento.
2. **Motion em Camadas (fechamento):** Camada 3 — Parallax sutil, Sequencing e Efeitos Assinatura (ou Creative Coding com lazy-load e fallback mobile).
3. **`npm run build` + QA Gate 3 final** (`references/checklist-qa.md`) + `git commit` local.

### No 5 - Loop de QA Final (Filtros Deterministicos + Critico Adversarial)

1. **Filtro Deterministico (Custo Zero de Tokens):** Rode `npm run build` e checagem de TypeScript/lint no terminal antes da revisao visual.
2. **Auditoria Final Adversarial (Gate 3):** Leia `references/checklist-qa.md` por completo e confirme `references/regras-produto-e-execucao.md` (secoes do Profile ativo); inspecione desktop e mobile.
3. **Loop Controlado:** Corrija itens BLOQUEANTES em no maximo 3 ciclos.
4. **Entrega:** Resumo do que foi construido, componentes/efeitos, relatorio sincero do Critico e sugestoes de refinamento fino.

## Gotchas e Armadilhas Comuns

- **Mistura de Profiles:** BLOQUEANTE — regras de Google/estrelas nao entram em Profile A; serifa editorial nao e default em Profile B.
- **Zero Teatro de Pesquisa & Zero Critico Puxa-Saco:** Sem inventar URLs e sem aprovar no piloto automatico.
- **Achatamento do Arsenal (21st / React Bits / Magic UI / Aceternity):** Adaptar paleta e copy; nunca strip para wireframe seco.
- **Execucao monolítica do No 4:** BLOQUEANTE — Lote 1 (Hero), Lote 2 (Caps 2–4 chat limpo), Lote 3 (Caps 5–6 + Footer + QA chat limpo).
- **Recorte branco em tema dark / buraco Hero→Cap. 2:** Tratar midia e manter ritmo `py-20`–`py-28`.
- **Profile A so de texto:** Obras/projetos devem protagonizar — nao manifesto vazio.
- **Anti-Overengineering & Higiene de Contexto:** Codigo minimo; `PROJECT_CONTEXT.md` enxuto; `references/` sob demanda.
