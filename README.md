# MVP Machine Learning & Analytics

Projeto final da disciplina **Machine Learning & Analytics** do MBA PUC-RJ em Ciência de Dados.

**Nome:** Lucas Dantas Matos Vidal  
**Matrícula:** 4052025002493  

**Dataset:** [Mental Health - Kaggle](https://www.kaggle.com/datasets/imtkaggleteam/mental-health/data)  
**Versão Google Colab:** [Abrir Notebook](https://colab.research.google.com/drive/1ujybgFp3ARJhLBa157sKAnIL-AeD0aDg#scrollTo=KFdSENyg0ezf)

---

## Mental Health – Predição da Prevalência de Depressão com Machine Learning

### 1. Descrição do Projeto

Este projeto representa o **Minimum Viable Product (MVP)** da disciplina de **Machine Learning & Analytics**. O objetivo principal é desenvolver e comparar modelos de Machine Learning capazes de prever a prevalência de transtornos depressivos a partir de informações sobre outros transtornos mentais e o ano de referência.

Utilizando um dataset público contendo informações sobre saúde mental (como ansiedade, esquizofrenia, transtorno bipolar e transtornos alimentares), o projeto contempla todas as etapas de um fluxo de Machine Learning, incluindo **análise exploratória dos dados (EDA)**, **pré-processamento**, **treinamento de modelos**, **otimização de hiperparâmetros** e **avaliação de desempenho**.

---

### 2. Tecnologias Utilizadas

- **Linguagem:** Python
- **Manipulação de Dados:** pandas, numpy
- **Visualização de Dados:** matplotlib, seaborn
- **Machine Learning:** scikit-learn
- **Modelos:** Dummy Regressor, Regressão Linear e Random Forest Regressor
- **Otimização:** GridSearchCV
- **Ambiente:** Google Colab

---

### 3. Objetivo do Modelo

O projeto foi desenvolvido como um problema de **regressão supervisionada**, tendo como objetivo prever a variável **Depression**, que representa a prevalência de transtornos depressivos na população.

Para isso, foram utilizadas como variáveis preditoras:

- Year
- Schizophrenia
- Anxiety
- Bipolar
- Eating

---

### 4. Principais Resultados

Durante o desenvolvimento do projeto foram comparados diferentes modelos de Machine Learning:

- **Dummy Regressor (Baseline)**
- **Regressão Linear**
- **Random Forest Regressor**
- **Random Forest otimizada com Grid Search**

Os modelos foram avaliados utilizando as métricas:

- MAE (Mean Absolute Error)
- RMSE (Root Mean Squared Error)
- R² (Coeficiente de Determinação)

O modelo **Random Forest otimizado** apresentou o melhor desempenho, alcançando aproximadamente:

- **MAE:** 0,0367
- **RMSE:** 0,0814
- **R²:** 0,9923

Além disso, a análise de importância das variáveis mostrou que **Schizophrenia** foi o atributo que mais contribuiu para as previsões do modelo, enquanto **Year** apresentou baixa influência na variável-alvo.

---

### 5. Estrutura do Notebook (.ipynb)

O projeto foi organizado de forma sequencial:

- **Definição do Problema:** Contextualização e objetivo do modelo
- **Carga de Dados:** Importação do dataset
- **Análise Exploratória (EDA):**
  - Estatísticas descritivas
  - Histogramas e boxplots
  - Matriz de correlação
  - Verificação de valores ausentes e duplicados
- **Preparação dos Dados:**
  - Remoção de atributos irrelevantes
  - Definição da variável-alvo
  - Divisão entre treino e teste
- **Modelagem:**
  - Dummy Regressor (Baseline)
  - Regressão Linear
  - Random Forest
- **Otimização:**
  - Ajuste de hiperparâmetros utilizando GridSearchCV
- **Avaliação:**
  - Comparação entre os modelos
  - Análise das métricas
  - Importância das variáveis
- **Conclusão**

---

### 6. Considerações Finais

O projeto permitiu aplicar todas as principais etapas de um fluxo de Machine Learning, desde a preparação dos dados até o treinamento, otimização e comparação de diferentes modelos preditivos.

Os resultados demonstraram que a **Random Forest Regressor** foi o modelo com melhor desempenho para o conjunto de dados analisado, apresentando elevada capacidade preditiva quando comparado aos demais modelos avaliados.

Embora o desempenho obtido tenha sido bastante elevado, recomenda-se validar o modelo em novos conjuntos de dados para confirmar sua capacidade de generalização e reduzir possíveis riscos de overfitting.

O MVP cumpriu seu objetivo ao desenvolver uma solução de regressão supervisionada para prever a prevalência de transtornos depressivos, consolidando os conceitos estudados na disciplina de Machine Learning & Analytics.
