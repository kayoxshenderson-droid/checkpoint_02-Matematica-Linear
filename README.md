# Regressão Linear com PIB e Índice ABCR

## 👥 Integrantes:
- **Gustavo Zagato Bottechia** - RM: 569420
- **Davi Q. Zuolo** - RM: 571669
- **Daniel Vilela Mana** - RM: 571632
- **Kayo Henderson** - RM: 570706

---

Este projeto investiga a relação estatística entre o nível de atividade econômica do Brasil — mensurado pelo **Índice de Volume do Produto Interno Bruto (PIB)** do IBGE — e o tráfego de veículos nas rodovias sob concessão — mensurado pelo **Índice ABCR** da Associação Brasileira de Concessionárias de Rodovias.

---

## 📌 1. Visão Geral e Fontes de Dados

Para garantir comparabilidade, foram utilizadas séries temporais **sem ajuste sazonal** abrangendo **20 anos completos em comum (2006 a 2025)**.

| Fonte | Acesso | Descrição da Série | Período Utilizado |
| :--- | :--- | :--- | :--- |
| **IBGE** | [Tabela 1620 do SIDRA](https://sidra.ibge.gov.br/tabela/1620) | Série encadeada do índice de volume trimestral (Base: média 1995 = 100), Brasil, "PIB a preços de mercado". | 2006 a 2025 (4 trimestres/ano) |
| **ABCR** | [Índice ABCR](https://melhoresrodovias.org.br/indice-abcr_2/) | Série original mensal de fluxo total de veículos no Brasil (Base: média 1999 = 100). | 2006 a 2025 (12 meses/ano) |

---

## 📊 2. Organização da Base de Dados

Como as duas séries possuem periodicidades diferentes (PIB trimestral e ABCR mensal), foi realizada a consolidação anual calculando:
- **`PIB_indice`:** Média aritmética dos 4 trimestres de cada ano.
- **`ABCR_indice`:** Média aritmética dos 12 meses de cada ano.

### Tabela Consolidada (2006 a 2025)

| Ano | PIB_indice | ABCR_indice |
| :---: | :---: | :---: |
| 2006 | 133.3500 | 107.4897 |
| 2007 | 141.4475 | 113.9859 |
| 2008 | 148.6525 | 120.9087 |
| 2009 | 148.4675 | 123.6021 |
| 2010 | 159.6425 | 133.1206 |
| 2011 | 165.9850 | 141.4430 |
| 2012 | 169.1750 | 147.9720 |
| 2013 | 174.2600 | 153.5890 |
| 2014 | 175.1400 | 157.2332 |
| 2015 | 168.9275 | 154.2482 |
| 2016 | 163.3900 | 148.9135 |
| 2017 | 165.5550 | 151.3634 |
| 2018 | 168.5075 | 150.1215 |
| 2019 | 170.5650 | 155.3384 |
| 2020 | 164.9775 | 133.8131 |
| 2021 | 172.8325 | 144.9901 |
| 2022 | 178.0475 | 154.1235 |
| 2023 | 183.8175 | 163.4908 |
| 2024 | 190.1025 | 168.8758 |
| 2025 | 194.4500 | 173.1204 |

---

## 🔍 3. Análise da Relação (Exploratória)

- **Correlação de Pearson ($r$):** **0.9641**
- **Interpretação:** Há uma **associação linear positiva muito forte** entre as duas variáveis. À medida que o volume de bens e serviços produzidos no país aumenta, o volume de veículos trafegando pelas rodovias pedagiadas cresce em ritmo compatível.

---

## 🤖 4. Treinamento do Modelo de Regressão Linear

Foi utilizado o algoritmo de **Regressão Linear** (`LinearRegression` da biblioteca `scikit-learn`):
- **Variável de entrada ($X$):** `PIB_indice`
- **Variável dependente ($y$):** `ABCR_indice`
- **Divisão temporal:**
  - **Treino:** Primeiros 16 anos (2006 a 2021).
  - **Teste:** Últimos 4 anos (2022 a 2025).
  - *Critério:* Manutenção da ordem cronológica sem embaralhamento (*shuffle=False*).

### Equação Ajustada do Modelo:
$$\text{ABCR\_previsto} = 1.2145 \times \text{PIB\_indice} - 56.7856$$

- **Coeficiente Angular ($a$):** $1.2145$ (para cada 1 ponto adicional no índice do PIB, o índice ABCR tende a subir cerca de 1,21 pontos).
- **Intercepto ($b$):** $-56.7856$.

---

## 📈 5. Avaliação dos Resultados no Conjunto de Teste

### Métricas de Desempenho (2022 a 2025)

| Métrica | Valor | Descrição |
| :--- | :---: | :--- |
| **MAE** (Erro Médio Absoluto) | **4.9489** | Média das diferenças absolutas entre o valor real e o previsto. |
| **MSE** (Erro Quadrático Médio) | **25.9502** | Média dos erros elevados ao quadrado (penaliza maiores desvios). |
| **RMSE** (Raiz do MSE) | **5.0941** | Erro na mesma escala e unidade dos dados originais. |
| **R²** (Coeficiente de Determinação) | **0.4849** | Proporção da variância do conjunto de teste explicada pela reta. |

### Tabela Comparativa: Observado vs. Previsto

| Ano | PIB Real | ABCR Real ($y$) | ABCR Previsto ($\hat{y}$) | Erro Absoluto | Erro Percentual (%) |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **2022** | 178.0475 | 154.1235 | 159.4589 | 5.3354 | 3.46% |
| **2023** | 183.8175 | 163.4908 | 166.4667 | 2.9759 | 1.82% |
| **2024** | 190.1025 | 168.8758 | 174.1001 | 5.2243 | 3.09% |
| **2025** | 194.4500 | 173.1204 | 179.3803 | 6.2598 | 3.62% |

> **Conclusão sobre a precisão:** O modelo produziu estimativas muito próximas da realidade, com um **erro percentual médio de apenas ~2,99%**.

---

## 💡 6. Dificuldades Encontradas e Soluções Adotadas

1. **Cabeçalhos e Metadados nos Arquivos Brutos:**
   - *Problema:* As planilhas do SIDRA e da ABCR continham textos introdutórios e notas nas primeiras linhas.
   - *Solução:* Foi utilizado o `pandas` com fatiamento posicional (`iloc`) e expressões regulares (`re`) para extrair os anos, trimestres e valores numéricos com segurança.
2. **Frequências Temporais Diferentes:**
   - *Problema:* PIB trimestral versus ABCR mensal.
   - *Solução:* Agrupamento anual calculando a média aritmética dos períodos de cada indicador.
3. **Divisão Cronológica de Dados:**
   - *Problema:* O uso do `train_test_split` padrão embaralharia os anos, o que não faz sentido em problemas econômicos de séries temporais.
   - *Solução:* Separação manual e cronológica entre os anos de 2006 a 2021 (treino) e 2022 a 2025 (teste).

---

## 🧠 7. Discussão Crítica: Correlação vs. Causalidade

- **Uma correlação alta ($r \approx 0.9641$) indica associação estatística, mas não necessariamente uma relação de causa e efeito direta.**
- O fluxo de veículos reflete o transporte de insumos agropecuários, produtos industriais e o deslocamento de passageiros para trabalho e turismo.
- Trata-se de um **termômetro da economia**: ambos os indicadores reagem em conjunto aos ciclos de aquecimento e desaceleração.
- Outros fatores exógenos afetam o tráfego rodoviário independentemente do PIB agregado (ex: preços dos combustíveis, tarifas de pedágio, extensão da malha concedida e choques de mobilidade, como na pandemia de 2020).

---

## 📁 8. Estrutura do Repositório

```text
├── abcr_0826 (1).xlsx    # Base bruta original do Índice ABCR (1999-2026)
├── pib_original.xlsx      # Base bruta original do PIB IBGE Tabela 1620 (2005-2026)
├── analise.ipynb          # Jupyter Notebook com código, gráficos e explicações executadas
└── README.md              # Documentação completa do trabalho
```

---

## 🚀 9. Como Executar o Projeto

1. **Clone o repositório:**
   ```bash
   git clone <URL_DO_REPOSITORIO>
   cd checkpoint_02-Matematica-Linear
   ```

2. **Instale as dependências necessárias:**
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn openpyxl
   ```

3. **Abra e execute o notebook:**
   ```bash
   jupyter notebook analise.ipynb
   ```
