# Lista de Proibicoes Anti-IA (Anti-Padroes) — V2.4

Consulte este arquivo no No 2 (Constraints no Build Plan) e no No 5 (auditoria). Qualquer violacao grave abaixo reprova automaticamente.

**Progressive disclosure:** Detalhes de midia/SVG, higienizacao 21st, grid/CTA, copy comercial, lotes, prova social, harmonia de imagem e Profile A obra-first vivem em `references/regras-produto-e-execucao.md` — nao duplique; aplique so as secoes do Profile ativo.

## 1. Visual e Layout com "Cara de Template de IA"

- **PROIBIDO criar sequencias infinitas de cards identicos:** Nao empilhe 3 ou 4 secoes seguidas com o mesmo grid de 3 cards (icone redondo + titulo + 3 linhas).
- **PROIBIDO minimalismo preguicoso (blocos chapados sem vida):** Faixas de cor solida + duas linhas de texto sem profundidade, textura, midia ou micro-interacao. Calma editorial exige acabamento tatil — nao vazio.
- **PROIBIDO misturar Profiles:** Nao force Profile A (editorial/serif, curadoria) em retail/games/tech/comercio local (**Profile B**). Nao force carrosseis Google/estrelas ou product-urgency de Profile B em galeria/arquitetura/luxo (**Profile A**), salvo pedido explicito do cliente.
- **PROIBIDO achatar componentes do Arsenal Visual:** Ao usar 21st.dev MCP, React Bits, Magic UI ou Aceternity UI, preserve riqueza, profundidade e micro-interacoes. Adaptar apenas paleta e copy — nunca strip para wireframe seco.
- **PROIBIDO usar gradientes cliche de IA:** Evite fundo preto generico com brilhos roxo/ciano/azul neon ("purple AI glow") sem relacao com a marca.
- **PROIBIDO encher o Hero de ruido:** Nada de 3 botoes competindo, dezenas de badges flutuantes ou textos longos sufocando a primeira dobra.
- **PROIBIDO sombras pesadas ou bordas brilhantes em excesso:** Prefira contraste limpo, hairlines (`1px` baixa opacidade) e espaco negativo calibrado ao Profile.
- **PROIBIDO layout claustrofobico:** Secoes coladas sem respiro vertical coerente (ver ritmo Hero→Cap. 2 em `regras-produto-e-execucao.md` §7).

## 2. Copy e Conteudo Genericos

- **PROIBIDO texto placeholder ou lorem ipsum:** Toda palavra deve fazer sentido real para o nicho e o cliente.
- **PROIBIDO vocabulario cliche de IA:** Evite "Transforme seu futuro hoje", "Solucoes inovadoras para o proximo nivel", "Nao e apenas X, e Y", "Desbloqueie todo o seu potencial", "Na era digital atual".
- **PROIBIDO inventar provas falsas sem avisar:** Sem numeros/depoimentos reais, marque `[SUBSTITUIR COM DADO REAL DO CLIENTE]` no relatorio final — nunca fabrique reviews.

## 3. Erros de Motion e Interacao

- **PROIBIDO animar tudo ao mesmo tempo:** Hierarquia morre se tudo pula de direcoes diferentes.
- **PROIBIDO delays lentos demais:** Usuario nunca deve esperar > 1s olhando tela vazia.
- **PROIBIDO estados mortos:** Botoes, links, menus, cards e campos precisam de hover/focus/clique claros.
- **PROIBIDO remover micro-interacoes ao "simplificar" o arsenal:** Hover, tilt, spotlight, mask e profundidade sao valor — manter.

## 4. Erros de Engenharia

- **PROIBIDO entregar codigo quebrado no mobile:** Overflow horizontal, textos cortados, botoes minusculos ou secoes sobrepostas reprovam.
- **PROIBIDO misturar bibliotecas conflitantes:** Stack enxuta e consistente.
- **PROIBIDO hardcode desorganizado de cores e fontes:** Centralize tokens em estilos globais / Tailwind.
