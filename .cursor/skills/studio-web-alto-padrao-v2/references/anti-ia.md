# Lista de Proibicoes Anti-IA (Anti-Padroes)

Consulte este arquivo no No 2 (para definir Constraints no Build Plan) e no No 5 (auditoria do Agente Critico). Qualquer violacao grave abaixo e motivo de reprovacao automatica.

## 1. Visual e Layout com "Cara de Template de IA"

- **PROIBIDO criar sequencias infinitas de cards identicos:** Nao empilhe 3 ou 4 secoes seguidas usando o mesmo grid de 3 cards com icone redondo em cima, titulo no meio e 3 linhas de texto embaixo.
- **PROIBIDO minimalismo preguicoso (blocos chapados sem vida):** Nao entregue faixas gigantes de cor solida chapada com apenas duas linhas de texto e nada de profundidade, textura sutil, detalhe fotografico ou micro-interacao. Calma editorial exige acabamento tatil, nao vazio sem intencao.
- **PROIBIDO usar gradientes cliche de IA:** Evite fundo preto generico com brilhos roxo/ciano/azul neon ("purple AI glow") sem relacao real com a marca do cliente.
- **PROIBIDO encher o Hero de ruido:** Nada de 3 botoes competindo, dezenas de badges flutuantes ou textos longos sufocando a primeira dobra.
- **PROIBIDO usar sombras pesadas ou bordas brilhantes em excesso:** Prefira contraste limpo, linhas sutis (`1px` com baixa opacidade) e separacao por espaco negativo.
- **PROIBIDO layout claustrofobico:** Secoes coladas umas nas outras sem respiro vertical.

## 2. Copy e Conteudo Genericos

- **PROIBIDO texto placeholder ou lorem ipsum:** Toda palavra na pagina deve fazer sentido real para o nicho e o cliente pesquisado.
- **PROIBIDO vocabulario cliche de IA:** Evite frases vazias como "Transforme seu futuro hoje", "Solucoes inovadoras para o proximo nivel", "Nao e apenas X, e Y", "Desbloqueie todo o seu potencial" ou "Na era digital atual". Escreva copy concreta, especifica e humana.
- **PROIBIDO inventar provas falsas sem avisar:** Se o cliente nao forneceu numeros ou depoimentos reais, use estrutura realista claramente marcada como `[SUBSTITUIR COM DADO REAL DO CLIENTE]` no relatorio final.

## 3. Erros de Motion e Interacao

- **PROIBIDO animar tudo ao mesmo tempo:** Se todos os elementos pulam ou entram de direcoes diferentes, a hierarquia morre.
- **PROIBIDO delays lentos demais:** O usuario nunca deve esperar mais de 1 segundo olhando para uma tela vazia.
- **PROIBIDO estados mortos:** Botoes, links, menus e campos de formulario nunca podem ficar sem resposta visual clara de hover, focus ou clique.

## 4. Erros de Engenharia

- **PROIBIDO entregar codigo quebrado no mobile:** Overflow horizontal, textos cortados, botoes minusculos ou secoes sobrepostas em telas pequenas reprovam o projeto.
- **PROIBIDO misturar bibliotecas conflitantes:** Mantenha a stack enxuta e consistente.
- **PROIBIDO hardcode desorganizado de cores e fontes:** Centralize tokens visuais no arquivo de estilos globais / configuracao do Tailwind.
