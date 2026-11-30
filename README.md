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
│   └── reduction.ipynb                       #PCA e seleção de características
├── figures/                                  #gráficos (eda_*, pre_*, pca_*, fs_*, slide_*)
├── results/                                  #tabelas do resumo, do PCA e da seleção
├── docs/roteiro_slide_descricao.md           #roteiro de fala do slide de descrição
└── requirements.txt
```

## Como rodar

```bash
pip install -r requirements.txt
cd notebooks
jupyter notebook
```

Rode na ordem: `eda.ipynb` → `preprocess.ipynb` → `reduction.ipynb`. Os notebooks usam caminhos relativos à pasta `notebooks/`.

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

Use os pares de treino/teste de `data/processed/`. Vale comparar os modelos nas três versões: completa (37), PCA (31) e seleção (12).
