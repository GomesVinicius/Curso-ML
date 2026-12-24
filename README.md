# Curso de Machine Learning: tratamento de dados e comparação de classificadores

Notebooks feitos durante um curso de Machine Learning, no Google Colab, com bases de saúde.

## Notebooks

- **`Tratamento.ipynb`:** base de doença cardíaca (`heart.csv`). Procura valores nulos, analisa estatísticas descritivas, troca colesterol zero pela média e analisa outliers. Gera o `heart_tratado.csv`.
- **`PreProcessamento.ipynb`:** codificação (LabelEncoder, OneHotEncoder, ColumnTransformer), padronização, divisão treino e teste, e comparação de 9 classificadores com validação cruzada (KFold). Depois, busca de hiperparâmetros do XGBoost com GridSearchCV.
- **`Desafio.ipynb`:** base de câncer de mama, com tratamento de outliers e KNN em três versões (com poucos, com todos e sem outliers).

## Resultado da comparação (doença cardíaca)

| Modelo | Acurácia |
| --- | --- |
| CatBoost | 86,95% |
| Random Forest | 86,59% |
| Regressão Logística | 86,23% |
| KNN | 85,86% |
| XGBoost | 85,86% |
| SVM | 85,57% |
| LightGBM | 85,50% |
| Naive Bayes | 85,42% |
| Árvore de Decisão | 83,69% |

## Como rodar

O `PreProcessamento.ipynb` e o `Desafio.ipynb` abrem direto no Colab pelo botão no topo. Os caminhos dos arquivos apontam para o Google Drive, então ajuste o `read_csv` para o `heart.csv` ou o `heart_tratado.csv` deste repositório. A base de câncer de mama do `Desafio.ipynb` não está no repositório.

## Tecnologias

Python, pandas, scikit-learn, XGBoost, LightGBM, CatBoost, Plotly, seaborn.
