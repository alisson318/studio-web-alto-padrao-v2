# Checklist de Auditoria do Agente Critico (Modo Adversarial) — V2.4

Este protocolo e usado pelo **Agente Critico (Supervisor)** nos Nos 2, 3 e 5. Atue como um diretor criativo exigente de agencia premiada (Awwwards). Seu trabalho NAO e elogiar o plano ou o codigo, e encontrar falhas reais, cliches e pontos fracos antes que cheguem ao usuario. Audite **somente** as regras do Profile ativo (A ou B).

## Regras de Governanca Adversarial

1. **Proibido aprovar no piloto automatico:** Em toda auditoria (Gates 1, 2 e 3), voce e **obrigado a identificar pelo menos 2 fraquezas, cliches do nicho ou riscos reais** antes de emitir o veredito final.
2. **Proibido inflar notas:** Notas acima de 9.0 sao reservadas apenas para execucoes com assinatura visual unica, acabamento tatil rico, zero cliches e execucao impecavel.
3. **Limite de ciclos (Anti-Loop Infinito):** Rode **no maximo 2 ciclos** na Auditoria do Hero (Gate 2) e **no maximo 3 ciclos** na Auditoria Final (Gate 3).
4. **Classificacao clara:** Classifique cada achado como **BLOQUEANTE** ou **REFINAMENTO**. So devolva ao Builder se houver itens BLOQUEANTES.

---

## Gate 1 - Auditoria de Plano (Final do No 2, antes do Checkpoint Humano 1)

- [ ] **Evidencia real nos Scouts:** As decisoes citam URLs reais pesquisadas de cliente, concorrentes e referencias? Zero teatro de pesquisa?
- [ ] **Niche Visual Profile unico (A OU B):** Profile travado, coerente com o nicho, sem mistura de regras? Tipografia alinhada (serif ok em A; sans/display obrigatoria em B)?
- [ ] **Assinatura visual vs. Cliche:** Paleta/tipografia fogem do obvio **sem** forcar editorial em retail nem Google-stars em galeria/luxo?
- [ ] **Prova social contextual no plano:** B = Testimonials/Reviews reais (+ Maps); A = curadoria/imprensa/premios — sem listas `01/02/03` vazias?
- [ ] **Zero ambiguidade:** Fontes exatas, escala tipografica, hex, grid e espacamentos cravados?
- [ ] **Copy real do Hero pronta (no idioma pedido):** Headline, Subheadline, CTA e titulos dos capitulos humanos e especificos?
- [ ] **Arsenal Visual (Anti-Flatten):** Componentes 21st.dev (ou fallback) do Profile ativo com compromisso de preservar riqueza/micro-interacoes?
- [ ] **Estrategia de Midia:** Origem real; harmonia dark (sem recorte branco); B catalogo product-first; A obra/projeto-first?
- [ ] **Anti-filler:** B sem manifesto vazio; A sem pagina so de texto / palavra solta?
- [ ] **Flow narrativo logico:** Identidade -> Credibilidade -> Desejo -> Exploracao -> Seguranca -> Acao?

---

## Gate 2 - Auditoria do Hero (Final do No 3 / Lote 1, antes do Checkpoint Humano 2)

- [ ] **Clareza em 3 segundos:** Fica obvio quem e a marca, o que oferece e qual o proximo passo?
- [ ] **Impacto e acabamento tatil:** O Hero tem presenca de agencia (nao parece vazio, generico ou wireframe achatado de um componente 21st)?
- [ ] **Profile coerente (sem mistura):** Tipografia/clima batem com o Profile ativo (sem serifa editorial default em B; sem product-urgency de B em A)?
- [ ] **Hierarquia em 3 niveis:** Contraste claro entre Primary, Secondary e Tertiary?
- [ ] **Composicao acima da dobra:** Equilibrado em desktop (1440x900 / 1280x800) e mobile (390x844)?
- [ ] **Ritmo vertical Hero → Cap. 2:** Transicao continua (`py-20` a `py-28` desktop), sem buraco vazio excessivo no scroll.
- [ ] **Harmonia cromatica de midia:** Em tema dark, zero imagens com fundo branco estourado sem tratamento/vinheta/enquadramento compativel.
- [ ] **Profile A — obra/projeto first (se aplicavel):** Midia curatorial/projeto presente e dominante — nao so tipografia solta no Hero.
- [ ] **Zero rabiscos SVG de produto:** Nenhum placeholder de produto fisico em `<svg>` via codigo (so icones UI pequenos).
- [ ] **Zero porcentagens ficticias do 21st.dev:** Sem barras `84%` / `92%` / `94%` ou stats inventadas do template.
- [ ] **Zero `position: fixed` vazando do Hero:** Controles internos usam `relative`/`absolute` — nao sobrepoem capitulos seguintes.
- [ ] **Zero redundancia de marca/copy no Hero:** Sem marca gigante duplicada se ja esta na Navbar; sem endereco repetido eyebrow + subheadline.
- [ ] **CTA unico solido na dobra:** Apenas 1 botao solido na cor de destaque primaria acima da dobra.

---

## Gate 3 - Auditoria Final Completa (No 5 / Lote 3, antes da Entrega)

### A. Filtros Deterministicos (Obrigatorios)
- [ ] `npm run build` passa sem erros.
- [ ] Sem erros de TypeScript ou console do navegador.
- [ ] Todas as imagens, fontes e links carregam corretamente.

### B. Qualidade Visual, Acabamento Tatil e Anti-IA
- [ ] **Zero cara de template de IA e zero minimalismo preguicoso:** Passou em `references/anti-ia.md` (sem blocos chapados, fila de cards iguais ou achatamento do arsenal).
- [ ] **Niche Visual Profile unico respeitado:** Tipografia/hierarquia coerentes com o Profile ativo em toda a pagina — sem mistura A↔B.
- [ ] **Prova social contextual (Profile A vs B):** B usa Testimonials/Reviews/Marquee reais (+ link Maps) — nao listas `01/02/03` vazias. A usa curadoria/imprensa/premios/citacoes — **sem** carrossel Google-stars salvo pedido explicito.
- [ ] **Zero recorte branco em tema dark:** Nenhuma imagem com fundo branco estourado sem tratamento/vinheta/enquadramento escuro.
- [ ] **Ritmo vertical Hero → Cap. 2:** Continuo (`py-20`–`py-28` desktop), sem buraco vazio excessivo.
- [ ] **Profile A — obra/projeto first:** Galeria/arquitetura/editorial com obras ou projetos protagonistas — **BLOQUEANTE** se for pagina so de texto / manifesto de palavra solta.
- [ ] **Catalogo de produtos fisicos (se aplicavel):** Cards/showcases com imagem + hover rico — **BLOQUEANTE** se texto-only.
- [ ] **Zero rabiscos SVG / placeholders geometricos de produto:** Nenhuma foto substituida por SVG wireframe.
- [ ] **Zero porcentagens ficticias / sobras de template:** Sem barras inventadas do 21st.dev ou badges genericos.
- [ ] **Zero buracos de grid / cards orfaos:** Bento fecha 100% por linha; vitrine padrao e multiplo exato das colunas.
- [ ] **Zero spam de CTA neon em cards:** So 1 CTA solido primario por dobra; CTAs de catalogo usam borda fina + hover.
- [ ] **Zero `position: fixed` de secao vazando:** Nenhum widget de secao fixo sobrepondo capitulos inferiores.
- [ ] **Zero duplicacao de marca/horarios/endereco:** Sem headers redundantes; sem horarios repetidos em blocos consecutivos.
- [ ] **Zero filler conceitual em retail (Profile B):** Sem bandas manifesto vazias sem desejo comercial.
- [ ] **Ritmo de capitulos:** Densidade/contraste/composicao variam mantendo uma lingua visual.
- [ ] **Footer de encerramento:** Contraste limpo e CTA claro.

### C. Motion, Efeitos e Interacao
- [ ] **Proposito claro:** Todo movimento cumpre Guide, Connect ou Respond.
- [ ] **Arsenal nao achatado:** Micro-interacoes/profundidade dos componentes 21st / open-source foram preservadas.
- [ ] **Efeitos Assinatura / Creative Coding:** Fluidez a 60fps e fallback mobile funcional.
- [ ] **Interacoes vivas:** Todos os botoes, links, menus e cards de produto tem hover/focus/clique claros.
- [ ] **Acessibilidade:** `prefers-reduced-motion` respeitado e nenhum conteudo preso em `opacity: 0`.

### D. Responsividade Real
- [ ] **Desktop (1440px e 1280px):** Alinhamento, grid e proporcoes equilibrados.
- [ ] **Mobile (390px):** Zero overflow horizontal, tipografia legivel e areas de toque confortaveis.

---

## Formato Obrigatorio do Relatorio do Agente Critico

- **Veredito:** APROVADO ou REPROVADO (com numero do ciclo).
- **Nota de Valor Percebido (0 a 10):** Avaliacao realista e sem inflacao.
- **Fraquezas / Cliches Encontrados (minimo 2):** Pontos concretos.
- **Itens Bloqueantes (se houver):** Arquivo/secao exata e correcao necessaria.
- **Destaques Positivos:** O que realmente elevou o nivel do projeto.
