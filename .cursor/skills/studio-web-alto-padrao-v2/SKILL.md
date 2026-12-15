---
name: studio-web-alto-padrao-v2
description: Orquestra a criacao de websites e landing pages de alto padrao (nivel Awwwards, Godly, Siteinspire) nos modos Editorial/Alto Ticket e Experimental/Creative Coding, usando arquitetura multi-agente, pesquisa baseada em evidencias reais, Arsenal Visual (21st.dev MCP com fallback open-source), direcao de arte sem ambiguidade, motion cirurgico, economia de tokens e auditoria critica adversarial. Use sempre que o usuario pedir para criar, desenhar, planejar ou programar um site, landing page, portfolio ou pagina web premium para qualquer nicho ou cliente, ou quando quiser elevar um site existente ao padrao de agencia.
---

# Studio Web Alto Padrao (V2.3)

Skill de orquestracao multi-agente para projetar e construir websites de alto impacto visual e alto valor percebido. Aplica **carregamento progressivo** e **higiene de contexto**: leia os arquivos em `references/` apenas na etapa indicada para economizar tokens e evitar *Context Rot*.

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
3. **Defina o Niche Visual Profile (obrigatorio — nao assuma Editorial por padrao):**
   - **Profile A — Editorial / High-Ticket:** Arquitetura, clinicas, direito, consultoria, turismo premium, servicos B2B de alto ticket. Tipografia calma, serifas permitidas, espaco negativo generoso, ritmo editorial.
   - **Profile B — Retail / Product / Games / Tech / Local Commerce:** Varejo, produtos fisicos, games, tech, comercio local, e-commerce. Tipografia sans-serif/display moderna e forte (**proibido usar serifa jornalistica/editorial como default**), hierarquia product-first vibrante, UI tatil escura ou de alto contraste, desejo comercial imediato.
   - Crave o Profile escolhido no `PROJECT_CONTEXT.md`. Nunca force a cara de arquitetura/editorial serifada em um cliente Profile B.
   - **Leitura obrigatoria em Profile B:** leia `references/regras-produto-e-execucao.md` (integridade de midia, higienizacao de componentes, matematica de grid, copy comercial e execucao em lotes).
4. Se faltar informacao critica (abaixo de 95% de clareza), pare e faca de 3 a 5 perguntas diretas antes de prosseguir.
5. Crie (ou atualize) na raiz do projeto um arquivo `PROJECT_CONTEXT.md` enxuto (< 200 linhas, funcionando como indice de decisoes, tokens, links e aprendizados curtos) para isolar este cliente.
6. Se estiver operando no Cursor ou Claude Code, leia `references/operacao-cursor.md` para aplicar gestao de modelos, economia de tokens e `git commit` previo.

### No 1 - Scouts em Paralelo (Pesquisa Baseada em Evidencias Reais)

Se a ferramenta suportar subagentes paralelos, dispare os 3 Scouts com contexto isolado (preferindo modelos rapidos/economicos e exigindo retorno apenas de resumo objetivo no `PROJECT_CONTEXT.md`). Caso contrario, execute sequencialmente.

**Regra Anti-Teatro:** E estritamente proibido inventar referencias ou citar sites de memoria sem verificacao. Se houver busca web, pesquise ao vivo e registre URLs reais. Se nao houver acesso web, declare a limitacao e peca 2 a 3 URLs ou prints ao usuario.

1. **Scout de Cliente:** Pesquise o site real, redes sociais, proposta de valor, produtos/servicos reais, diferenciais, tom de voz e provas existentes. Identifique se vende **produtos fisicos** (consoles, games, gear, itens tangiveis) — isso trava a regra de catalogo visual.
2. **Scout de Mercado:** Analise 2 a 3 concorrentes diretos reais (com URLs) para mapear cliches visuais e argumentos repetidos a evitar.
3. **Scout de Referencias (Awwwards / Godly / Siteinspire):** Busque 3 a 5 sites premiados reais (com URLs) **do mesmo Niche Visual Profile**. Leia `references/criterios-alto-padrao.md` e `references/ui-e-motion.md` para extrair Visao Raio-X (5 a 6 blocos) e linguagem de motion (Sequence, Trigger, Timing, Easing, Repetition).

### No 2 - Diretor de Arte (Sintetizador) + Pre-Auditoria Adversarial

Leia `references/criterios-alto-padrao.md`, `references/anti-ia.md` e `references/ui-e-motion.md` (e `references/creative-coding.md` se estiver no Modo 2). Em **Profile B**, leia tambem `references/regras-produto-e-execucao.md`.

1. Sintetize as pesquisas em um **Build Plan em 6 Partes** salvo no `PROJECT_CONTEXT.md` (**zero ambiguidade**: crave fontes, hex, grid e decisoes exatas; nunca escreva "A ou B"):
   - **Context, Modo & Niche Visual Profile:** Marca, publico, idioma do site, sensacao desejada, Modo (1 ou 2) e Profile (A ou B) com justificativa.
   - **Stack & Arsenal Visual:** Next.js (App Router) + TypeScript + Tailwind CSS + GSAP / Framer Motion + Lenis. **Arsenal Visual:** se o MCP `21st.dev` estiver disponivel, use-o como fonte prioritaria para componentes de alto impacto; caso contrario, use padroes open-source inspirados em React Bits / Magic UI / Aceternity UI. **Regra Anti-Flatten:** ao adaptar componentes do arsenal, preserve riqueza visual, profundidade e micro-interacoes — mude apenas paleta e copy. No Modo 2, adicione Three.js / Matter.js conforme o conceito.
   - **Structure & Copy Real (Flow Narrativo):** Secoes em ordem intencional (Identidade -> Credibilidade -> Desejo -> Exploracao -> Seguranca -> Acao), bloco Raio-X de cada uma, **copy real completa do Hero (Headline, Subheadline e CTA)** no idioma final do site e titulos reais dos capitulos. Em Profile B / retail: **proibido** faixas vazias de "arte conceitual" (ex: manifesto de uma palavra gigante) — cada secao deve gerar desejo de produto ou conversao.
   - **Direcao Visual Exata (Tokens):** Paleta com codigos hex exatos, fontes exatas (Primary, Secondary, Tertiary) com `clamp()` alinhadas ao Niche Visual Profile, grid, acabamento tatil (profundidade, textura sutil ou contraste de midia — sem blocos chapados sem vida) e respiro vertical.
   - **Estrategia de Midia & Catalogo:** Mood de iluminacao, proporcoes exatas e origem real das imagens/videos/3D. Se o cliente vende **produtos fisicos**, o catalogo/exploracao **deve** usar cards/showcases visuais com imagem real ou placeholder de produto + hover states ricos — **nunca** tabela/lista somente texto. Em Profile B, siga a hierarquia de midia de `references/regras-produto-e-execucao.md` (extracao real -> curadoria escura; zero rabiscos SVG).
   - **Behavior, Motion Cirurgico & Constraints:** Responsividade, sistema de motion base, **1 a 2 Efeitos Assinatura** (Modo 1) ou **protagonistas interativos com fallback mobile** (Modo 2) e proibicoes de `references/anti-ia.md`.
2. **Pre-Auditoria Adversarial (Agente Critico):** Audite o plano usando o Gate 1 de `references/checklist-qa.md`. O Critico e **obrigado a apontar pelo menos 2 fraquezas, cliches ou riscos reais** e corrigi-los antes de liberar.

**CHECKPOINT HUMANO 1 (Pausa Obrigatoria):**
Apresente o resumo executivo do **Build Plan + Niche Visual Profile + Direcao Visual Exata + Copy Real do Hero + Estrategia de Midia/Catalogo + Arsenal Visual/Efeitos + Relatorio do Critico**. Nao escreva codigo antes do "ok".

### No 3 - Fundacao Tecnica + Construcao do Hero (Lote 1)

Apos aprovacao do Checkpoint 1 — e alinhado ao **Protocolo de Execucao em Lotes** de `references/regras-produto-e-execucao.md`:

1. **Seguranca Git:** Oriente ou faca `git commit` limpo antes de iniciar.
2. **Fundacao enxuta (Anti-Overengineering):** Configure pastas, `global styles`, tokens exatos, Lenis e setup de animacao sem criar abstracoes desnecessarias.
3. **Construa apenas o Hero (Lote 1):** Implemente navegacao minima e Hero com a copy real, tokens aprovados e acabamento visual rico (usando 21st.dev MCP se ativo — **sem achatar** o componente; remova sobras de template como barras de porcentagem ficticias). Controles internos do Hero usam `relative`/`absolute` na secao — **nunca** `position: fixed` vazando para capitulos seguintes.
4. **Auditoria do Hero (Gate 2):** Inspecione no preview local (ex: Cursor Browser) usando `references/checklist-qa.md`. Refine uma variavel por vez em no maximo 2 ciclos.
5. **Checkpoint local:** `git commit` local no repo do cliente -> **PAUSA**. Nunca faca push de repos de teste de cliente para o repositorio da skill.

**CHECKPOINT HUMANO 2 (Pausa Obrigatoria):**
Apresente o Hero pronto para validacao visual. So avance para o restante da pagina apos aprovacao — preferencialmente em **novo chat limpo** lendo `@PROJECT_CONTEXT.md`.

### No 4 - Construcao dos Capitulos + Motion em Camadas (Lotes 2 e 3 — chats limpos)

**Leitura obrigatoria no No 4:** `references/regras-produto-e-execucao.md` (e `references/creative-coding.md` se Modo 2). O No 4 **nunca** deve ser executado inteiro de uma so vez. Divida a implementacao em lotes com `PROJECT_CONTEXT.md` como memoria compartilhada. Cada lote termina com `git commit` local no repo do cliente (nunca push de repos de teste de cliente para o repositorio da skill).

#### Lote 1 (ja concluido no No 3 — Hero)
Planejamento + Fundacao + Navbar + Hero + QA Gate 2 + `git commit` local -> **PAUSA**.

#### Lote 2 (Chat 2 — Novo Chat limpo) — Capítulos 2 a 4
Com o Hero aprovado, abra um **novo chat limpo**, leia `@PROJECT_CONTEXT.md` e `references/regras-produto-e-execucao.md`, e construa **apenas**:

1. **Capítulos 2 a 4:** Credibilidade, Categorias/Desejo, Catalogo Visual — com ritmo, profundidade tatil e componentes polidos (21st.dev MCP ou fallback open-source). **Preserve a riqueza do componente**; adapte so marca e texto. Remova porcentagens/estatisticas ficticias do arsenal. Em Profile B: zero faixas manifesto/conceito vazias; zero rabiscos SVG no lugar de fotos de produto; Bento Grid sem buracos; vitrine sem cards orfaos; no maximo 1 CTA solido neon por dobra.
2. **Catalogo de Produtos Fisicos (se aplicavel):** Showcases/cards com imagem real (ou fotografia curada) — nunca SVG wireframe, fundo cinza vazio ou lista seca so de texto.
3. **Motion em Camadas (parcial):** Camada 1 (Reveal/Stagger) e Camada 2 (Hover/Micro-interactions) nestes capitulos.
4. **QA visual desktop/mobile** dos capitulos 2–4 + `git commit` local -> **PAUSA**.

#### Lote 3 (Chat 3 — Novo Chat limpo) — Capítulos 5 a 6 + Footer + QA Final
Abra outro **novo chat limpo**, leia `@PROJECT_CONTEXT.md` e `references/regras-produto-e-execucao.md`, e construa:

1. **Capítulos 5 a 6 + Footer:** Seguranca/Acao e encerramento.
2. **Motion em Camadas (fechamento):** Camada 3 — Parallax sutil, Sequencing e Efeitos Assinatura (ou protagonistas Creative Coding com lazy-load e fallback mobile).
3. **`npm run build` + QA Gate 3 final** (`references/checklist-qa.md`) + `git commit` local.

### No 5 - Loop de QA Final (Filtros Deterministicos + Critico Adversarial)

1. **Filtro Deterministico (Custo Zero de Tokens):** Rode `npm run build` e checagem de TypeScript/lint no terminal antes da revisao visual.
2. **Auditoria Final Adversarial (Gate 3):** Leia `references/checklist-qa.md` por completo (e, em Profile B / apos No 4, confirme tambem `references/regras-produto-e-execucao.md`) e inspecione desktop e mobile.
3. **Loop Controlado:** Corrija itens BLOQUEANTES em no maximo 3 ciclos para nao queimar tokens.
4. **Entrega:** Resumo do que foi construido, componentes/efeitos implementados, relatorio sincero do Agente Critico e sugestoes de refinamento fino.

## Gotchas e Armadilhas Comuns

- **Zero Teatro de Pesquisa & Zero Critico Puxa-Saco:** Sem inventar URLs e sem aprovar no piloto automatico.
- **Niche Visual Profile errado:** Nao force serifa editorial / arquitetura em retail, games, tech ou comercio local (Profile B).
- **Catalogo texto-only ou rabiscos SVG em produto fisico:** BLOQUEANTE — use fotos reais/curadas; nunca SVG wireframe como substituto de produto.
- **Achatamento do Arsenal (21st / React Bits / Magic UI / Aceternity):** Adaptar paleta e copy, nao virar wireframe seco; remover barras de porcentagem ficticias.
- **Execucao monolítica do No 4:** BLOQUEANTE — use Lote 1 (Hero), Lote 2 (Caps 2–4 em chat limpo), Lote 3 (Caps 5–6 + Footer + QA em chat limpo) com `git commit` local em cada checkpoint.
- **Arte conceitual vazia em retail:** Manifestos de uma palavra / faixas filler sem desejo comercial sao proibidos em Profile B.
- **Anti-Minimalismo Preguicoso:** Calma editorial nao significa site vazio ou blocos chapados sem vida. Garanta acabamento tatil, contraste de midia e micro-interacoes reais.
- **Anti-Overengineering:** Codigo minimo, limpo e direto que entrega o padrao visual — sem 15 camadas de abstracao queimando tokens.
- **Higiene de Contexto:** Mantenha `PROJECT_CONTEXT.md` enxuto, leia `references/` sob demanda e compacte/renove o chat antes de saturar a janela.
