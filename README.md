# Credit Card Customers: previsão de cancelamento

Trabalho final de ICD com o dataset [Credit Card Customers (Kaggle)](https://www.kaggle.com/datasets/sakshigoyal7/credit-card-customers).

Alvo: `Attrition_Flag` (cliente cancelou o cartão = 1).

## Estrutura

```
├── data/
│   ├── raw/BankChurners.csv                  #dataset original
│   └── processed/
│       ├── processed.csv                     #37 características, sem escala
│       ├── treino.csv / teste.csv            #37 características, z-score do treino (80/20)
│       ├── pca_treino.csv / pca_teste.csv    #8 PCs + 23 one-hot (31)
│       └── selecao_treino.csv / selecao_teste.csv  #12 características selecionadas
├── notebooks/
│   ├── eda.ipynb                             #análise exploratória
│   ├── preprocess.ipynb                      #pré-processamento
│   ├── reduction.ipynb                       #PCA e seleção de características
│   └── classifiers.ipynb                     #classificadores nas três versões
├── figures/                                  #gráficos (eda_*, pre_*, pca_*, fs_*, clf_*, slide_*)
├── results/                                  #tabelas do resumo, do PCA, da seleção e dos classificadores
├── docs/roteiro_slide_descricao.md           #roteiro de fala do slide de descrição
└── requirements.txt
```

## Como rodar

```bash
pip install -r requirements.txt
cd notebooks
jupyter notebook
```

Rode na ordem: `eda.ipynb` → `preprocess.ipynb` → `reduction.ipynb` → `classifiers.ipynb`. Os notebooks usam caminhos relativos à pasta `notebooks/`.

## Descrição do dataset

| | antes | depois |
|---|---|---|
| instâncias | 10.127 | 10.127 |
| características | 19 (3 nominais, 2 ordinais, 0 intervalares, 14 racionais) | 37 |
| classes | 83,9% Existing / 16,1% Attrited | igual |

Pré-processamento: remoção de `CLIENTNUM` e das 2 colunas `Naive_Bayes_*`; alvo binário; `Unknown` mantido como categoria (sem imputar); one-hot nas 5 categóricas; split 80/20 estratificado (`random_state=42`); z-score nas 14 numéricas ajustado só no treino; peso de classe no modelo (sem SMOTE).

- Mapa de correlação: `figures/pre_corr.png` (média |r| = 0,06; 12 de 666 pares com |r| > 0,5)
- Slide de descrição e roteiro de fala: `figures/slide_descricao_dataset.png` e [`docs/roteiro_slide_descricao.md`](docs/roteiro_slide_descricao.md)

<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/ef9cb947-ae33-404e-a430-e9374bfd66b3" />

## Redução de dimensionalidade

Tudo ajustado só no treino e aplicado no teste.

**PCA das 14 numéricas (matriz de correlação)**: `figures/pca_variance.png`
- 8 PCs → 85,6% da variância (critério >= 80%); Kaiser indicaria 6.
- Total de características: 37 → 31 (8 PCs + 23 colunas do one-hot).
- O PC14 tem autovalor 0 por causa da redundância exata `Avg_Open_To_Buy` = `Credit_Limit` - `Total_Revolving_Bal`.

**Seleção de características nas 37**: `figures/fs_rfecv.png`
- RFECV com RandomForest (`n_estimators=100`, `class_weight="balanced"`, `step=1`, `StratifiedKFold(5)`, `scoring="f1"`) → **12 características** (F1 ≈ 0,89), todas numéricas.
- Versão enxuta pela regra de 1 desvio padrão: 9 características (`results/selected_features_enxuta.txt`).
- Informação mútua usada como filtro complementar (`figures/fs_mutual_info.png`).

## Classificadores

`notebooks/classifiers.ipynb`: 6 modelos comparados nas três versões dos dados: completa (37), PCA (31) e seleção (12).

- Parte de `processed.csv` (sem escala) e refaz a mesma divisão 80/20. O z-score, o PCA (8 PCs) e a seleção (RFE com Random Forest, 12 características) ficam **dentro de um `Pipeline`**, então são reajustados em cada rodada da validação cruzada, sem vazamento.
- `StratifiedKFold(5)`, `GridSearchCV` com `scoring="f1"`, `class_weight="balanced"` (o KNN não tem esse parâmetro). O teste só é usado na avaliação final.

F1 na validação cruzada (treino): `figures/clf_f1_comparacao.png`

| modelo | completa (37) | PCA (31) | seleção (12) |
|---|---|---|---|
| Regressão Logística | 0,648 | 0,520 | 0,633 |
| KNN | 0,671 | 0,584 | 0,751 |
| SVM (RBF) | 0,794 | 0,667 | 0,796 |
| Árvore de Decisão | 0,802 | 0,545 | 0,804 |
| Random Forest | 0,873 | 0,647 | 0,898 |
| Gradient Boosting | **0,920** | 0,672 | 0,917 |

- **Melhor modelo:** Gradient Boosting na versão completa. No teste: F1 0,907, recall 0,889, precisão 0,926, ROC-AUC 0,993 (289 de 325 cancelamentos identificados, 23 alarmes falsos). Matriz de confusão em `figures/clf_confusao.png`.
- Completa e seleção são equivalentes: com 12 características o Gradient Boosting chega a F1 0,898 no teste.
- A versão PCA é a pior em todos os modelos (queda de 0,09 a 0,26 no F1): os 8 PCs guardam 85,6% da variância, mas não a informação que separa as classes.
- Linha de base (chute estratificado): F1 0,155.
- Tabelas completas: `results/classifiers_cv.csv` e `results/classifiers_test.csv`. Curvas ROC e precisão-recall: `figures/clf_roc_pr.png`.
