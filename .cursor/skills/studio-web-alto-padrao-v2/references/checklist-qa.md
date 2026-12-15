# Checklist de Auditoria do Agente Critico (Modo Adversarial)

Este protocolo e usado pelo **Agente Critico (Supervisor)** nos Nos 2, 3 e 5. Atue como um diretor criativo exigente de agencia premiada (Awwwards). Seu trabalho NAO e elogiar o plano ou o codigo, e encontrar falhas reais, cliches e pontos fracos antes que cheguem ao usuario.

## Regras de Governanca Adversarial

1. **Proibido aprovar no piloto automatico:** Em toda auditoria (Gates 1, 2 e 3), voce e **obrigado a identificar pelo menos 2 fraquezas, cliches do nicho ou riscos reais** antes de emitir o veredito final.
2. **Proibido inflar notas:** Notas acima de 9.0 sao reservadas apenas para execucoes com assinatura visual unica, acabamento tatil rico, zero cliches e execucao impecavel.
3. **Limite de ciclos (Anti-Loop Infinito):** Rode **no maximo 2 ciclos** na Auditoria do Hero (Gate 2) e **no maximo 3 ciclos** na Auditoria Final (Gate 3).
4. **Classificacao clara:** Classifique cada achado como **BLOQUEANTE** ou **REFINAMENTO**. So devolva ao Builder se houver itens BLOQUEANTES.

---

## Gate 1 - Auditoria de Plano (Final do No 2, antes do Checkpoint Humano 1)

- [ ] **Evidencia real nos Scouts:** As decisoes citam URLs reais pesquisadas de cliente, concorrentes e referencias? Zero teatro de pesquisa?
- [ ] **Niche Visual Profile cravado:** Profile A (Editorial/High-Ticket) ou Profile B (Retail/Product/Games/Tech) esta declarado e coerente com o nicho? Tipografia alinhada (serif ok em A; sans/display obrigatoria em B — sem broadsheet default)?
- [ ] **Assinatura visual vs. Cliche:** A paleta e a tipografia fogem do obvio do nicho **sem** forcar cara de arquitetura/editorial em retail?
- [ ] **Zero ambiguidade:** Fontes exatas, escala tipografica, codigos hex, grid e espacamentos estao cravados?
- [ ] **Copy real do Hero pronta (no idioma pedido):** Headline, Subheadline, CTA principal e titulos dos capitulos estao escritos com linguagem humana e especifica?
- [ ] **Arsenal Visual (Anti-Flatten):** Ha definicao clara de componentes de impacto (21st.dev MCP ou fallback) com compromisso de **preservar** riqueza/micro-interacoes (so adaptar paleta + copy)?
- [ ] **Estrategia de Midia & Catalogo:** Origem real das imagens/videos? Se produtos fisicos: catalogo visual com cards/imagens + hover (nao texto-only)?
- [ ] **Anti-filler Profile B:** Em retail/comercial, o plano evita faixas manifesto/conceito vazias (ex: uma palavra gigante sem produto/CTA)?
- [ ] **Flow narrativo logico:** Identidade -> Credibilidade -> Desejo -> Exploracao -> Seguranca -> Acao?

---

## Gate 2 - Auditoria do Hero (Final do No 3 / Lote 1, antes do Checkpoint Humano 2)

- [ ] **Clareza em 3 segundos:** Fica obvio quem e a marca, o que oferece e qual o proximo passo?
- [ ] **Impacto e acabamento tatil:** O Hero tem presenca de agencia (nao parece vazio, generico ou wireframe achatado de um componente 21st)?
- [ ] **Profile coerente:** Tipografia e clima batem com Profile A ou B (sem serifa editorial default em games/retail/tech)?
- [ ] **Hierarquia em 3 niveis:** Contraste claro entre Primary, Secondary e Tertiary?
- [ ] **Composicao acima da dobra:** Equilibrado em desktop (1440x900 / 1280x800) e mobile (390x844)?
- [ ] **Zero rabiscos SVG de produto:** Nenhum placeholder de produto fisico desenhado em `<svg>` via codigo (so icones UI pequenos permitidos).
- [ ] **Zero porcentagens ficticias do 21st.dev:** Sem barras `84%` / `92%` / `94%` ou stats inventadas herdadas do template.
- [ ] **Zero `position: fixed` vazando do Hero:** Controles internos da secao (seletores, widgets) usam `relative`/`absolute` — nao sobrepoem capitulos inferiores no scroll.
- [ ] **Zero redundancia de marca/copy no Hero:** Sem nome da marca gigante duplicado se ja esta na Navbar; sem endereco repetido eyebrow + subheadline.
- [ ] **CTA unico solido na dobra:** Apenas 1 botao solido na cor de destaque primaria acima da dobra.

---

## Gate 3 - Auditoria Final Completa (No 5 / Lote 3, antes da Entrega)

### A. Filtros Deterministicos (Obrigatorios)
- [ ] `npm run build` passa sem erros.
- [ ] Sem erros de TypeScript ou console do navegador.
- [ ] Todas as imagens, fontes e links carregam corretamente.

### B. Qualidade Visual, Acabamento Tatil e Anti-IA
- [ ] **Zero cara de template de IA e zero minimalismo preguicoso:** Passou em 100% de `references/anti-ia.md` (sem blocos chapados sem vida, sem fila de cards iguais, sem achatamento do arsenal).
- [ ] **Niche Visual Profile respeitado:** Tipografia e hierarquia coerentes com A ou B em toda a pagina.
- [ ] **Catalogo de produtos fisicos (se aplicavel):** Cards/showcases com imagem + hover rico — **BLOQUEANTE** se for texto-only.
- [ ] **Zero rabiscos SVG / placeholders geometricos de produto:** Nenhuma foto de produto substituida por SVG wireframe codificado.
- [ ] **Zero porcentagens ficticias / sobras de template:** Sem barras de progresso inventadas do 21st.dev ou badges genericos.
- [ ] **Zero buracos de grid / cards orfaos:** Bento fecha 100% por linha; vitrine padrao e multiplo exato das colunas (sem card isolado).
- [ ] **Zero spam de CTA neon em cards:** So 1 CTA solido primario por dobra; CTAs de catalogo usam borda fina + hover.
- [ ] **Zero `position: fixed` de secao vazando:** Nenhum controle de Hero/capitulo fixo sobrepondo secoes inferiores no scroll.
- [ ] **Zero duplicacao de marca/horarios/endereco:** Sem headers de marca redundantes; sem horarios repetidos em blocos consecutivos de credibilidade.
- [ ] **Zero filler conceitual em retail:** Sem bandas manifesto vazias / arte conceitual sem desejo comercial (Profile B).
- [ ] **Ritmo de capitulos:** Secoes alternam densidade, contraste e composicao mantendo uma unica lingua visual.
- [ ] **Footer de encerramento:** Fecha a pagina com contraste limpo e CTA claro.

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
