# Regras de Produto, Copy Comercial e Execução em Lotes (V2.4)

Este módulo corrige falhas recorrentes de geração (Profile A e B), define prova social contextual, harmonia de mídia e protege a janela de contexto durante a construção. Leia as seções relevantes ao Profile ativo — não misture regras de varejo em galeria nem regras editoriais em loja.

## 1. Integridade de Mídia e Proibição de "Rabiscos SVG"
- **PROIBIÇÃO ABSOLUTA:** Nunca desenhe ilustrações geométricas/wireframe em `<svg>` via código para substituir fotos de produtos físicos (consoles, controles, action figures, jogos, peças, imóveis, pratos). SVGs codificados só são permitidos para ícones pequenos de UI (`16px–24px`), setas, logotipos vetoriais e divisores finos.
- **Hierarquia obrigatória de imagens para catálogo e Bento Grid:**
  1. **Extração real:** Baixar/mapear as fotos reais dos produtos e da loja física a partir do site atual, Instagram ou Google Meu Negócio do cliente para `public/loja/` (ou `public/images/`).
  2. **Curadoria escura:** Se algum item não possuir foto própria, usar fotografia de produto de alta qualidade compatível com a iluminação do site ou **remover o SKU da vitrine inicial** — nunca exibir card com fundo cinza vazio ou ícone vetorial improvisado.

## 2. Higienização de Componentes (`21st.dev` / React Bits / Magic UI)
- **Zero sobras de template:** Ao importar componentes do `21st.dev`, remover imediatamente barras de progresso/porcentagem fictícias (`84%`, `92%`, `94%`), estatísticas inventadas e badges genéricos. Substituir por atributos comerciais reais do cliente (garantia, avaliação na troca, formas de pagamento, prazo local).
- **Isolamento de posicionamento:** Controles interativos internos de uma seção (ex.: seletor de plataformas no Hero) devem ficar contidos na própria seção (`relative` / `absolute`). Nunca usar `position: fixed` para elementos de seção que acabam vazando sobre os capítulos seguintes durante o scroll.

## 3. Matemática de Grid e Hierarquia de Botões
- **Zero buracos em Bento Grids:** A soma das colunas de cada linha de um Bento Grid deve fechar 100% da largura (ex.: para 5 itens, usar `6 + 6` na linha 1 e `4 + 4 + 4` na linha 2). Nunca deixar espaços vazios à direita.
- **Zero cards órfãos na Vitrine:** A visualização padrão (`Todos`) de um catálogo em grid deve exibir um múltiplo exato do número de colunas (ex.: `6` ou `9` itens em grid de 3 colunas — nunca `10` itens deixando 1 card isolado na última linha).
- **Controle de contraste em CTAs:** Apenas **1 botão sólido na cor de destaque primária** (ex.: Volt `#C8F542`) por dobra visível. Botões repetidos dentro de cards de catálogo devem usar superfície escura com borda fina (`1px`) e iluminar na cor de destaque apenas no `:hover`.

## 4. Copywriting Comercial em PT-BR (Zero Poesia Abstrata e Zero Repetição)
- **Direto ao ponto:** Em varejo e serviços locais, headlines e subheadlines devem comunicar o que o cliente vende, onde está e seus diferenciais reais nos primeiros 3 segundos. Proibido usar metáforas poéticas ou termos trocados (ex.: chamar vitrine de loja de "bancada").
- **Regra anti-redundância:**
  - Não repetir o nome da marca gigante logo acima da headline se ele já está fixo na Navbar.
  - Não repetir o endereço na eyebrow e de novo na subheadline.
  - Não repetir horários de funcionamento em dois blocos consecutivos na seção de credibilidade.

## 5. Protocolo Obrigatório de Execução em Lotes (Proteção de Contexto)
Para evitar degradação de atenção e alucinação acima de 70% de uso de contexto, o Nó 4 nunca deve ser executado inteiro de uma só vez. O agente deve instruir e executar em **3 chats limpos**, usando `PROJECT_CONTEXT.md` como memória compartilhada:
- **Lote 1 (Chat 1 — Planejamento + Hero):** Pesquisa + `PROJECT_CONTEXT.md` + Fundação + Navbar + Hero + QA Gate 2 + `git commit` local -> **PAUSA**.
- **Lote 2 (Chat 2 — Novo Chat limpo):** Lê `PROJECT_CONTEXT.md` -> Constrói apenas Capítulos 2 a 4 (Credibilidade, Categorias/Desejo, Catálogo Visual) + QA visual desktop/mobile + `git commit` local -> **PAUSA**.
- **Lote 3 (Chat 3 — Novo Chat limpo):** Lê `PROJECT_CONTEXT.md` -> Constrói Capítulos 5 a 6 + Footer + `npm run build` + QA Gate 3 final + `git commit` local.

## 6. Prova Social Contextual (Profile B vs Profile A)
- **Proibido resumo seco:** Nunca transforme prova social em listas numeradas sem peso (`01 / 02 / 03`) ou caixas vazias de métricas.
- **No Profile B (Varejo, Comércio Local, Serviços):** Usar um componente dedicado de **Testimonials / Reviews / Marquee** do `21st.dev` com avaliações reais completas (estrelas, nome do cliente, serviço realizado e comentário autêntico) + link direto para o Google Maps.
- **No Profile A (Galeria de Arte, Arquitetura, Luxo, Editorial):** NÃO inserir carrosséis de "5 estrelas do Google" a menos que o cliente peça explicitamente. A credibilidade deve vir de **exposições, acervo, curadoria, imprensa, prêmios ou citações curatoriais** apresentadas com sobriedade e alto acabamento visual.

## 7. Harmonia Cromática de Imagens e Ritmo Entre Seções
- **Zero recorte branco em tema escuro:** Em layouts dark (`#07090C` ou similares), é proibido inserir imagens com fundo branco estourado sem tratamento, vinheta ou enquadramento escuro compatível.
- **Controle de respiro vertical:** A transição entre o fim do Hero e o Capítulo 2 deve manter ritmo contínuo (`py-20` a `py-28` no desktop), sem buracos vazios excessivos no scroll.

## 8. Regra Visual para Profile A (Galeria de Arte, Arquitetura e Editorial)
- **Obra/Projeto em primeiro plano:** O Profile A usa tipografia editorial refinada e espaço negativo generoso, mas **proíbe páginas "só de texto"**. Em galerias de arte e estúdios, as obras ou projetos são o protagonista absoluto: enquadramento curatorial amplo, alta resolução, ritmo de galeria física e micro-interações táteis/suaves — nunca blocos vazios de manifesto com uma palavra solta.
