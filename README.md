# Dashboard & Storytelling de Composição do PIB (Brasil)

Este projeto documenta uma análise completa de **composição do PIB brasileiro** por **estado** e **região** entre **2002 e 2020**, com foco em **storytelling** e escolha do **gráfico certo para cada pergunta**. O notebook `Composicao_pib.ipynb` parte de uma base pública, organiza as perguntas de negócio e apresenta visualizações que facilitam a interpretação de concentração, participação relativa e variações ao longo do tempo.

## 🚀 Funcionalidades

- Carregamento e exploração da base de PIB por UF e região (2002–2020).
- Preparação de recortes analíticos por ano, estado e região (`query`, `groupby`, `crosstab`).
- Cálculo de **participação percentual** e conversões para valores em **bilhões** (melhor leitura).
- Visualizações de composição e decomposição com:
  - **Pizza/Rosca** (uso apropriado com poucas categorias)
  - **Treemap** (muitas categorias sem perder legibilidade)
  - **Cascata/Waterfall** (decomposição e variação anual)
  - **Barras agrupadas vs. empilhadas 100%** (absoluto vs. relativo)
- Visualizações de **relacionamento** (Seção 5) com base do IDEB:
  - **Dispersão** (com e sem linha de tendência)
  - **Dispersão por categoria (cores)**
  - **Gráfico de bolhas** (3 variáveis na mesma visualização)
- Conclusões em primeira pessoa ao final de cada bloco (formato portfólio).

## 📌 Perguntas que guiam a análise

- Distribuição do PIB por estado em 2020: quem concentra mais e como enxergar a “cauda longa”?
- Mudança na participação do PIB por região entre 2002 e 2020.
- Participação de **Minas Gerais** no PIB do Brasil em 2020.
- Decomposição do PIB da **Bahia** (impostos líquidos vs. valor adicionado) em 2020.
- Evolução do PIB do **Rio de Janeiro** (ganhos e perdas ano a ano) entre 2010 e 2020.
- Distribuição do PIB na **Região Sul** (PR, SC, RS) em 2010, 2015 e 2020: absoluto vs. percentual.

## 📈 Principais Insights (resumo)

- **Pizza funciona mal com muitas categorias**: para todos os estados, fica difícil comparar pequenas participações.
- **Comparação por regiões (2002 vs. 2020)**: a leitura lado a lado evidencia mudanças percentuais com clareza.
- **Rosca (MG vs. “resto”)**: ótima quando a pergunta é binária e a mensagem precisa ser direta.
- **Treemap**: melhor alternativa para composição com muitas categorias, mantendo legibilidade e agrupamento por região.
- **Waterfall**:
  - ajuda a explicar **como um total é formado** (caso da Bahia);
  - ou **como um valor evolui por variações** (caso do RJ, destacando anos de queda).
- **Barras agrupadas vs. empilhadas 100%**: mostram “crescimento em R$” e “mudança de participação” — perguntas diferentes, gráficos diferentes.

## 🧱 Pipeline do Notebook

1. **Contexto e objetivos do projeto** (portfólio)
2. **Apresentação e validação dos dados** (tipos, estrutura)
3. **Composição em 2020 por estado** (pizza: limites do método)
4. **Composição por região (2002 vs. 2020)** (pizza com poucas categorias)
5. **Comparação binária (MG vs. Brasil)** (rosca)
6. **Muitas categorias (treemap)** (estados agrupados por região)
7. **Decomposição do PIB (cascata)** — Bahia (componentes)
8. **Variação anual (cascata)** — Rio de Janeiro (2010–2020)
9. **Absoluto vs. relativo (barras)** — Região Sul (2010/2015/2020)
10. **Relacionando variáveis (dispersão/bolhas)** — IDEB (2005–2021) e indicadores educacionais

## 🛠️ Tecnologias Utilizadas

- Python 3.9+
- Pandas
- Matplotlib
- Seaborn
- Plotly (Express + Graph Objects)
- Jupyter Notebook

## ▶️ Como Executar

1. **Instale as dependências**:
   ```bash
   pip install pandas matplotlib seaborn plotly
   ```
2. **Abra o notebook**:
   ```bash
   jupyter notebook "Composicao_pib.ipynb"
   ```
3. **Execute as células em ordem** para reproduzir as visualizações e conclusões.

## 📁 Estrutura do Projeto

- `Composicao_pib.ipynb` – notebook principal com o pipeline e os gráficos.
- `README.md` – descrição do projeto.
- A base é carregada via URL no próprio notebook (não precisa baixar manualmente, se o link estiver ativo).

## 🔍 Principais Aprendizados

1. Um bom projeto de dataviz começa com **perguntas claras** e termina com **conclusões objetivas**.
2. A escolha do gráfico depende do tipo de comparação:
   - **composição com poucas categorias** -> pizza/rosca;
   - **composição com muitas categorias** -> treemap;
   - **explicar “como o total se forma” ou “como varia”** -> waterfall;
   - **absoluto vs. participação** -> agrupadas vs. empilhadas 100%.
3. Formatar valores (ex.: bilhões) e explicitar percentuais melhora muito a comunicação.

## 📝 Licença

Projeto distribuído sob licença MIT.
