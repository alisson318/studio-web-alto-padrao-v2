# Lista de Proibicoes Anti-IA (Anti-Padroes)

Consulte este arquivo no No 2 (para definir Constraints no Build Plan) e no No 5 (auditoria do Agente Critico). Qualquer violacao grave abaixo e motivo de reprovacao automatica.

## 1. Visual e Layout com "Cara de Template de IA"

- **PROIBIDO criar sequencias infinitas de cards identicos:** Nao empilhe 3 ou 4 secoes seguidas usando o mesmo grid de 3 cards com icone redondo em cima, titulo no meio e 3 linhas de texto embaixo.
- **PROIBIDO minimalismo preguicoso (blocos chapados sem vida):** Nao entregue faixas gigantes de cor solida chapada com apenas duas linhas de texto e nada de profundidade, textura sutil, detalhe fotografico ou micro-interacao. Calma editorial exige acabamento tatil, nao vazio sem intencao.
- **PROIBIDO forcar Profile A (editorial/serif) em todo cliente:** Retail, games, tech, comercio local e produtos fisicos exigem **Profile B** (sans/display moderna, product-first). Serifa jornalistica/editorial como default nesses nichos e BLOQUEANTE.
- **PROIBIDO catalogo texto-only para produtos fisicos:** Consoles, games, gear e itens tangiveis exigem cards/showcases com imagem de produto (real ou placeholder) e hover rico — nunca tabela/lista seca so de texto.
- **PROIBIDO rabiscos SVG / wireframes codificados como substituto de foto de produto:** Nunca desenhe ilustracoes geometricas em `<svg>` via codigo para substituir fotos de produtos fisicos (consoles, controles, action figures, jogos, pecas, imoveis, pratos). SVGs codificados so para icones UI pequenos (`16px–24px`), setas, logos vetoriais e divisores finos. Violacao e BLOQUEANTE.
- **PROIBIDO faixas de "arte conceitual" vazia em sites comerciais/retail:** Manifestos de uma palavra gigante, bandas filler sem midia/CTA/produto, ou pausas "artisticas" que nao geram desejo comercial sao BLOQUEANTES em Profile B.
- **PROIBIDO achatar componentes do Arsenal Visual:** Ao usar 21st.dev MCP, React Bits, Magic UI ou Aceternity UI, preserve riqueza visual, profundidade e micro-interacoes. Adaptar apenas paleta e copy — nao transformar em wireframe seco.
- **PROIBIDO sobras de template do 21st.dev (barras de porcentagem ficticias):** Remova imediatamente barras de progresso/porcentagem inventadas (`84%`, `92%`, `94%`), estatisticas falsas e badges genericos. Substitua por atributos comerciais reais do cliente.
- **PROIBIDO `position: fixed` em widgets de secao:** Controles internos (ex.: seletor de plataformas no Hero) devem ficar em `relative`/`absolute` dentro da propria secao. Fixed que vaza e sobrepoe capitulos seguintes no scroll e BLOQUEANTE.
- **PROIBIDO Bento Grid com buracos de coluna:** A soma das colunas de cada linha deve fechar 100% da largura (ex.: `6+6` / `4+4+4`). Nunca deixar espacos vazios a direita.
- **PROIBIDO cards orfaos na vitrine/catalogo:** A vista padrao (`Todos`) deve exibir multiplo exato do numero de colunas (ex.: 6 ou 9 em grid de 3 — nunca 10 deixando 1 card isolado).
- **PROIBIDO spam de CTA solido neon em todo card de catalogo:** Apenas **1 botao solido na cor de destaque primaria** por dobra visivel. CTAs repetidos em cards usam superficie escura + borda fina (`1px`) e iluminam no `:hover` apenas.
- **PROIBIDO usar gradientes cliche de IA:** Evite fundo preto generico com brilhos roxo/ciano/azul neon ("purple AI glow") sem relacao real com a marca do cliente.
- **PROIBIDO encher o Hero de ruido:** Nada de 3 botoes competindo, dezenas de badges flutuantes ou textos longos sufocando a primeira dobra.
- **PROIBIDO usar sombras pesadas ou bordas brilhantes em excesso:** Prefira contraste limpo, linhas sutis (`1px` com baixa opacidade) e separacao por espaco negativo (calibrado ao Profile).
- **PROIBIDO layout claustrofobico:** Secoes coladas umas nas outras sem respiro vertical.

## 2. Copy e Conteudo Genericos

- **PROIBIDO texto placeholder ou lorem ipsum:** Toda palavra na pagina deve fazer sentido real para o nicho e o cliente pesquisado.
- **PROIBIDO vocabulario cliche de IA:** Evite frases vazias como "Transforme seu futuro hoje", "Solucoes inovadoras para o proximo nivel", "Nao e apenas X, e Y", "Desbloqueie todo o seu potencial" ou "Na era digital atual". Escreva copy concreta, especifica e humana.
- **PROIBIDO poesia abstrata / termos trocados em varejo:** Headlines devem dizer o que vende, onde esta e os diferenciais reais nos primeiros 3 segundos — sem metaforas poeticas nem chamar vitrine de "bancada".
- **PROIBIDO redundancia de marca/endereco/horarios:** Nao repetir o nome da marca gigante acima da headline se ja esta na Navbar; nao repetir endereco na eyebrow e de novo na subheadline; nao repetir horarios em dois blocos consecutivos na secao de credibilidade.
- **PROIBIDO inventar provas falsas sem avisar:** Se o cliente nao forneceu numeros ou depoimentos reais, use estrutura realista claramente marcada como `[SUBSTITUIR COM DADO REAL DO CLIENTE]` no relatorio final.

## 3. Erros de Motion e Interacao

- **PROIBIDO animar tudo ao mesmo tempo:** Se todos os elementos pulam ou entram de direcoes diferentes, a hierarquia morre.
- **PROIBIDO delays lentos demais:** O usuario nunca deve esperar mais de 1 segundo olhando para uma tela vazia.
- **PROIBIDO estados mortos:** Botoes, links, menus, cards de produto e campos de formulario nunca podem ficar sem resposta visual clara de hover, focus ou clique.
- **PROIBIDO remover micro-interacoes ao "simplificar" um componente do arsenal:** Hover, tilt, spotlight, mask e profundidade fazem parte do valor — manter.

## 4. Erros de Engenharia

- **PROIBIDO entregar codigo quebrado no mobile:** Overflow horizontal, textos cortados, botoes minusculos ou secoes sobrepostas em telas pequenas reprovam o projeto.
- **PROIBIDO misturar bibliotecas conflitantes:** Mantenha a stack enxuta e consistente.
- **PROIBIDO hardcode desorganizado de cores e fontes:** Centralize tokens visuais no arquivo de estilos globais / configuracao do Tailwind.
