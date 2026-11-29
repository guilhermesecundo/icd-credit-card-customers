# Credit Card Customers: EDA e redução de dimensionalidade

Parte do trabalho final: análise exploratória, pré-processamento e redução de dimensionalidade (PCA + seleção de características) no dataset [Credit Card Customers (Kaggle)](https://www.kaggle.com/datasets/sakshigoyal7/credit-card-customers).

Alvo: `Attrition_Flag` (cliente cancelou o cartão = 1).

## Estrutura

```
├── data/
│   ├── raw/BankChurners.csv                  #dataset original
│   └── processed/
│       ├── processed.csv                     #20 características + alvo
│       ├── pca.csv                           #13 PCs + alvo
│       └── selected.csv                      #13 características selecionadas + alvo
├── notebooks/
│   ├── eda.ipynb                             #análise exploratória
│   └── preprocess.ipynb                      #pré-processamento, PCA e seleção
├── figures/                                  #gráficos (eda_* e red_*)
├── results/                                  #tabelas do PCA, da seleção e do resumo
└── requirements.txt
```

## Como rodar

```bash
pip install -r requirements.txt
cd notebooks
jupyter notebook
```

Rode `eda.ipynb` e depois `preprocess.ipynb`. Os notebooks usam caminhos relativos à pasta `notebooks/`.



**Dataset (antes → depois)**

| | antes | depois |
|---|---|---|
| instâncias | 10.127 | 10.127 |
| características | 19 (2 nominais, 3 ordinais, 0 intervalares, 14 racionais) | 20 |
| classes | 83,9% Existing / 16,1% Attrited | igual |

Pré-processamento: remoção de `CLIENTNUM` e das 2 colunas `Naive_Bayes_*`; alvo binário; `Unknown` → moda; codificação ordinal (`Education_Level`, `Income_Category`, `Card_Category`); `Gender` binário; one-hot de `Marital_Status` (drop_first); padronização z-score.

Mapa de correlação: `figures/red_01_correlacao_pos.png` (média |r| = 0,09).

**PCA (matriz de correlação)**: `figures/red_02_pca_variancia.png`
- 13 PCs → 92,7% da variância (critério >= 90%); Kaiser indicaria 8.
- Redução de apenas 35%, coerente com a baixa correlação geral entre as características.

**Seleção de características**: `figures/red_06_rfecv.png`
- RFECV com RandomForest (`n_estimators=100`, `step=1`, `StratifiedKFold(5)`, `scoring="f1"`) → **13 características** (F1 ≈ 0,88).
- Versão enxuta pela regra de 1 desvio padrão: 8 características (`results/caracteristicas_selecionadas_enxuta.txt`).
- Informação mútua usada como filtro complementar (`figures/red_05_info_mutua.png`).

> Nos classificadores, coloque o `StandardScaler` e o PCA/seleção dentro de um `Pipeline`, para que sejam ajustados só nos dados de treino de cada fold.
