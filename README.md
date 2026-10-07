# Checkpoint 2 - Regressão Linear: PIB e Índice ABCR

## 👥 Integrantes:
- **Gustavo Zagato Bottechia** - RM: 569420
- **Davi Q. Zuolo** - RM: 571669
- **Daniel Vilela Mana** - RM: 571632
- **Kayo Henderson** - RM: 570706

---

## 📖 1. Introdução e Contextualização

Este trabalho tem como objetivo investigar e modelar a relação quantitativa entre o nível de atividade econômica agregada no Brasil — mensurado pelo **Índice de Volume do Produto Interno Bruto (PIB)** do IBGE — e a movimentação nas rodovias sob concessão — mensurada pelo **Índice ABCR** da Associação Brasileira de Concessionárias de Rodovias.

### 🚗 A Relevância do Estudo:
No Brasil, o transporte rodoviário é a espinha dorsal da logística nacional, respondendo por mais de 60% da movimentação de cargas e a grande maioria do transporte de passageiros intermunicipal. O fluxo de veículos pesados (caminhões e carretas) reflete o escoamento de safras agrícolas, matérias-primas e produtos industrializados, enquanto o fluxo de veículos leves está atrelado ao consumo das famílias, renda e turismo. Dessa forma, entender como a produção econômica (PIB) se relaciona com o tráfego rodoviário é fundamental para planejamento de infraestrutura e projeções macroeconômicas.

---

## 📌 2. Fontes de Dados e Metodologia de Coleta

Para garantir consistência estatística e comparabilidade direta, foram utilizadas exclusivamente **séries temporais originais (sem ajuste sazonal)** em formato de **números-índice**, cobrindo uma janela histórica de **20 anos completos em comum (2006 a 2025)**.

| Indicador | Fonte Oficial | Acesso Direto | Descrição da Série | Periodicidade Original |
| :--- | :--- | :--- | :--- | :--- |
| **PIB (Índice de Volume)** | **IBGE** (Contas Nacionais Trimestrais) | [Tabela 1620 do SIDRA](https://sidra.ibge.gov.br/tabela/1620) | Série encadeada do índice de volume trimestral a preços de mercado (Base: média 1995 = 100), sem ajuste sazonal, Total Brasil. | Trimestral (4 dados/ano) |
| **Índice ABCR** | **ABCR** (Assoc. Bras. Concessionárias Rodovias) | [Portal ABCR](https://melhoresrodovias.org.br/indice-abcr_2/) | Série original mensal de fluxo total de veículos nas praças de pedágio (Base: média 1999 = 100), sem ajuste sazonal, Total Brasil. | Mensal (12 dados/ano) |

---

## 📊 3. Preparação e Consolidação da Base de Dados (ETL)

Devido à discrepância de periodicidade entre as duas fontes primárias, realizou-se a consolidação anual através do cálculo das médias aritméticas de cada período:

$$\text{PIB\_indice} = \frac{1}{4} \sum_{t=1}^{4} \text{PIB\_Trimestral}_t$$

$$\text{ABCR\_indice} = \frac{1}{12} \sum_{m=1}^{12} \text{ABCR\_Mensal}_m$$

### Tabela Consolidada (Série Histórica 2006 a 2025: 20 Anos)

| Ano | PIB_indice (Base 1995=100) | ABCR_indice (Base 1999=100) | Observações Conjunturais |
| :---: | :---: | :---: | :--- |
| **2006** | 133.3500 | 107.4897 | Início da série histórica consolidada |
| **2007** | 141.4475 | 113.9859 | Crescimento econômico e expansão do crédito |
| **2008** | 148.6525 | 120.9087 | Forte atividade no 1º semestre pré-crise global |
| **2009** | 148.4675 | 123.6021 | Estabilidade pós-crise financeira internacional |
| **2010** | 159.6425 | 133.1206 | Forte recuperação do PIB (+7,5%) e salto no tráfego |
| **2011** | 165.9850 | 141.4430 | Expansão contínua da frota e produção industrial |
| **2012** | 169.1750 | 147.9720 | Crescimento moderado com estímulos ao consumo |
| **2013** | 174.2600 | 153.5890 | Pico de atividade pré-recessão |
| **2014** | 175.1400 | 157.2332 | Desaceleração econômica |
| **2015** | 168.9275 | 154.2482 | Recessão econômica brasileira |
| **2016** | 163.3900 | 148.9135 | Queda do PIB e retração no tráfego de carga |
| **2017** | 165.5550 | 151.3634 | Início de retomada gradual |
| **2018** | 168.5075 | 150.1215 | Greve dos caminhoneiros (impacto pontual no fluxo) |
| **2019** | 170.5650 | 155.3384 | Recuperação gradual contínua |
| **2020** | 164.9775 | 133.8131 | Pandemia de COVID-19 (restrições severas de mobilidade) |
| **2021** | 172.8325 | 144.9901 | Reabertura e recuperação das cadeias de suprimentos |
| **2022** | 178.0475 | 154.1235 | Início do Conjunto de Teste (Normalização pós-pandemia) |
| **2023** | 183.8175 | 163.4908 | Crescimento impulsionado pelo agronegócio |
| **2024** | 190.1025 | 168.8758 | Expansão contínua do volume de serviços e consumo |
| **2025** | 194.4500 | 173.1204 | Consolidação da trajetória de crescimento |

---

## 🔍 4. Análise Exploratória e Correlação de Pearson

O coeficiente de correlação linear de Pearson mede o grau de associação linear entre duas variáveis contínuas:

$$r = \frac{\sum_{i=1}^{n} (X_i - \bar{X})(y_i - \bar{y})}{\sqrt{\sum_{i=1}^{n} (X_i - \bar{X})^2} \sqrt{\sum_{i=1}^{n} (y_i - \bar{y})^2}}$$

- **Resultado Obtido:** **$r = 0.9641$**
- **Interpretação:**
  - O valor de **$r \approx 0.9641$** classifica-se como uma **correlação linear positiva quase perfeita**.
  - Esse resultado confirma que, ao longo dos 20 anos analisados, variações no volume da atividade econômica foram acompanhadas de forma consistente por variações no fluxo de veículos em rodovias.

---

## 🤖 5. Modelagem por Regressão Linear Simples

Ajustamos uma **Regressão Linear Simples** através do método dos Mínimos Quadrados Ordinários (OLS) via `scikit-learn`:

$$\hat{y} = a \cdot X + b$$

Onde:
- $X$ = `PIB_indice` (Variável explicativa / independente);
- $y$ = `ABCR_indice` (Variável dependente / resposta);
- $a$ = Coeficiente angular (sensibilidade / inclinação);
- $b$ = Coeficiente linear (intercepto).

### Estratégia de Divisão Temporal (Time-Series Split):
Para respeitar a natureza sequencial de dados macroeconômicos e evitar o vazamento de informações futuras no passado (*data leakage*), **não foi utilizado embaralhamento aleatório (*shuffle=False*)**:
- **Conjunto de Treinamento (80% da série):** Primeiros 16 anos (**2006 a 2021**).
- **Conjunto de Teste (20% da série):** Últimos 4 anos (**2022 a 2025**).

### Parâmetros da Equação Ajustada:
$$\text{ABCR\_previsto} = 1.2145 \times \text{PIB\_indice} - 56.7856$$

- **Coeficiente Angular ($a = 1.2145$):** Para cada aumento de **1 ponto** no índice de volume do PIB, o modelo estima um incremento de aproximadamente **1,21 pontos** no índice ABCR de fluxo de veículos.
- **Intercepto ($b = -56.7856$):** Ponto de interseção matemática da reta quando $X = 0$.

---

## 📈 6. Avaliação dos Resultados no Conjunto de Teste

Avaliamos a capacidade de generalização do modelo nos anos de teste (**2022 a 2025**), que não foram vistos durante o treinamento:

### 📐 Métricas de Desempenho:

1. **MAE (Mean Absolute Error - Erro Médio Absoluto):**
   $$MAE = \frac{1}{n} \sum_{i=1}^{n} |y_i - \hat{y}_i| = \mathbf{4.9489 \text{ pontos}}$$
   *Significado:* Em média, as previsões do modelo diferem do valor real por apenas 4,95 pontos no índice ABCR.

2. **MSE (Mean Squared Error - Erro Quadrático Médio):**
   $$MSE = \frac{1}{n} \sum_{i=1}^{n} (y_i - \hat{y}_i)^2 = \mathbf{25.9502}$$
   *Significado:* Penaliza com maior peso erros de magnitude elevada.

3. **RMSE (Root Mean Squared Error - Raiz do Erro Quadrático Médio):**
   $$RMSE = \sqrt{MSE} = \mathbf{5.0941 \text{ pontos}}$$
   *Significado:* Expressa o erro quadrático médio na escala original dos dados.

4. **R² (Coeficiente de Determinação):**
   $$R^2 = 1 - \frac{\sum (y_i - \hat{y}_i)^2}{\sum (y_i - \bar{y})^2} = \mathbf{0.4849}$$
   *Significado:* O modelo explica aproximadamente 48,5% da variabilidade dos dados observados no subconjunto de teste.

---

### 📋 Tabela Comparativa Detalhada: Valores Observados vs. Previstos

| Ano | PIB Real ($X$) | ABCR Observado ($y$) | ABCR Previsto ($\hat{y}$) | Erro Absoluto ($|y - \hat{y}|$) | Erro Percentual (%) |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **2022** | 178.0475 | 154.1235 | 159.4589 | 5.3354 | 3.46% |
| **2023** | 183.8175 | 163.4908 | 166.4667 | 2.9759 | 1.82% |
| **2024** | 190.1025 | 168.8758 | 174.1001 | 5.2243 | 3.09% |
| **2025** | 194.4500 | 173.1204 | 179.3803 | 6.2598 | 3.62% |

> **Conclusão sobre a precisão prática:** O erro percentual médio foi de apenas **~2,99%**, demonstrando que o modelo linear simples foi muito eficaz em projetar a ordem de grandeza real do tráfego nas rodovias para anos futuros.

---

## 💡 7. Dificuldades Encontradas e Soluções Adotadas

1. **Metadados e Estrutura Irregular nas Planilhas Brutas:**
   - *Desafio:* Os arquivos `.xlsx` do SIDRA (IBGE) e da ABCR continham textos de introdução, cabeçalhos mesclados e notas de rodapé que inviabilizavam uma leitura direta por `pd.read_excel()` convencional.
   - *Solução:* Foi feita uma inspeção prévia das estruturas tabulares utilizando `pandas` com fatiamento posicional (`iloc`) e expressões regulares (`re`) para extrair os anos, trimestres e valores numéricos consolidados do Brasil.

2. **Diferença de Periodicidades das Bases:**
   - *Desafio:* A série do PIB é trimestral e a da ABCR é mensal.
   - *Solução:* Agrupamos os registros por ano e calculamos a média aritmética dos 4 trimestres do PIB e dos 12 meses da ABCR, gerando uma base anual consistente com 20 linhas.

3. **Manutenção da Ordem Temporal no Treinamento:**
   - *Desafio:* Funções automáticas de divisão de dados (*split*) realizam o embaralhamento (*shuffle=True*) por padrão, o que é inadequado para séries econômicas.
   - *Solução:* A separação dos conjuntos foi feita por corte cronológico (2006 a 2021 para treino e 2022 a 2025 para teste).

---

## 🧠 8. Discussão Crítica: Correlação vs. Causalidade

> ⚠️ **Uma correlação linear elevada ($r = 0.9641$) não comprova, por si só, uma relação de causa e efeito direta.**

### Contexto Macroeconômico:
- **O tráfego rodoviário é um termômetro, não a causa primária do PIB:** Quando a economia cresce, as indústrias compram mais insumos, o agronegócio escoa maiores volumes de grãos e as famílias aumentam suas viagens, o que gera mais veículos nas praças de pedágio.
- **Variáveis Ocultas e Fatores Exógenos:**
  1. *Preço dos Combustíveis:* Flutuações no preço do diesel e da gasolina podem retrair o fluxo mesmo em períodos de atividade econômica moderada;
  2. *Tarifas de Pedágio:* Reajustes tarifários influenciam a escolha de rotas alternativas não pedagiadas;
  3. *Expansão da Malha Concedida:* Ao longo dos 20 anos, novas rodovias foram leiloadas e passaram a integrar a base de medição da ABCR;
  4. *Choques Não-Econômicos:* Eventos atípicos como a pandemia em 2020 causaram uma queda acentuada no fluxo devido a restrições sanitárias, sem que houvesse uma queda proporcionalmente idêntica em toda a estrutura do PIB.

---

## 📁 9. Estrutura do Repositório

```text
checkpoint_02-Matematica-Linear/
├── abcr_0826 (1).xlsx    # Base de dados original do Índice ABCR (1999-2026)
├── pib_original.xlsx      # Base de dados original do PIB IBGE Tabela 1620 (2005-2026)
├── analise.ipynb          # Jupyter Notebook executado com código, gráficos e conclusões
└── README.md              # Documentação completa e detalhada do trabalho
```

---

## 🚀 10. Instruções para Execução do Projeto

1. **Clone o repositório:**
   ```bash
   git clone <URL_DO_SEU_REPOSITORIO>
   cd checkpoint_02-Matematica-Linear
   ```

2. **Instale as bibliotecas necessárias:**
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn openpyxl
   ```

3. **Inicie o Jupyter e execute o notebook:**
   ```bash
   jupyter notebook analise.ipynb
   ```
