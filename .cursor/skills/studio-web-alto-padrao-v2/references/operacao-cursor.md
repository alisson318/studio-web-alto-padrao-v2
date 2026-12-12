# Manual de Operacao no Cursor / Claude Code e Economia de Tokens

Consulte este arquivo no No 0 para entregar qualidade maxima sem estourar cota de tokens nem degradar a janela de contexto (*Context Rot*).

## 1. Estrategia Plan Big, Execute Small (Roteamento de Modelos)

- **Planejamento e Direcao de Arte (Nos 0 e 2):** Use **Plan Mode** com modelo de alto raciocinio (ex: Auto / Claude Sonnet/Opus).
- **Regra dos 95% de Confianca:** Nunca comece a codar antes de ter 95% de clareza sobre escopo, idioma e visual.
- **Construcao e Ajustes Pontuais (Nos 3 e 4):** Use modelos rapidos/eficientes (ex: Grok, Sonnet, Composer) para implementar componentes e ajustes.
- **Auditoria Critica e Bugs Complexos (No 5):** Escale para um modelo mais forte apenas quando travar ou na revisao final.

## 2. Higiene de Contexto (Onde 80% dos Tokens Sao Salvos)

- **1 tarefa = 1 chat (`/clear`):** Ao mudar de capitulo ou tarefa independente, salve decisoes no `PROJECT_CONTEXT.md`, abra um chat limpo e referencie `@PROJECT_CONTEXT.md`.
- **Compacte cedo (~60%):** Ao atingir ~60% de contexto, compacte preservando decisoes e arquivos ativos (ou reinicie o chat).
- **Edite em vez de empilhar correcoes:** Se o agente errou na primeira resposta, edite o prompt original e regenere.
- **Relevancia vence volume:** Marque apenas os arquivos exatos da secao atual (`@Hero.tsx`, `@globals.css`).

## 3. Custo de Subagentes e MCPs

- **Subagentes custam 7x a 10x mais tokens:** Dispare subagentes paralelos apenas quando o ganho for real (ex: Scouts isolados devolvendo resumo enxuto) e prefira modelos leves neles.
- **MCPs estrategicos:** Deixe ativos apenas os MCPs que realmente elevam a entrega nesta sessao (ex: `21st.dev` para UI de alto impacto e `Context7` para docs atualizadas). Desligue qualquer MCP ocioso.
- **Anti-Overengineering:** Escreva o codigo mais enxuto e direto possivel que entregue o visual aprovado — sem abstracoes desnecessarias.

## 4. Seguranca com Git e Aprendizado Enxuto

- **Commit antes do Agent Mode:** Faca `git commit` limpo antes de liberar o Builder (inicio do No 3 e do No 4).
- **`.cursorignore` otimizado:** Ignore `node_modules`, `.next`, arquivos 3D pesados (`.glb`, `.fbx`) e imagens brutas.
- **Aprendizado Aplicado (< 15 palavras):** Registre erros recorrentes no `PROJECT_CONTEXT.md` em 1 linha curta (< 15 palavras).
