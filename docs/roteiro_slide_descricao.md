# Roteiro: slide "Descrição do Dataset: Antes × Depois"

Vale para o pré-processamento (`notebooks/preprocess.ipynb`). Slide: `figures/slide_descricao_dataset.png`. Tempo: cerca de 3 min.

Números para decorar: **10.127** clientes · **19** características antes · **37** depois · **83,9% / 16,1%** · **30%** com Unknown.

## Roteiro falado

O texto entre aspas é o que se fala. O que está entre colchetes é para onde apontar no slide.

### 1. Abertura (10 s)

"Neste slide a gente resume a base de dados antes e depois do pré-processamento."

### 2. Antes (40 s) [card Antes]

"A base é a Credit Card Customers, do Kaggle. Cada linha é um cliente de cartão de crédito, e o objetivo é prever se ele cancelou o cartão.

São **10.127 clientes** e **19 características**. Dessas, **3 são nominais**, categorias sem ordem, como gênero e estado civil. **2 são ordinais**, categorias com ordem, que são escolaridade e faixa de renda. E **14 são racionais**, números com zero absoluto, como idade e limite de crédito. Não temos nenhuma intervalar.

As classes são desbalanceadas: **83,9%** continuam clientes e só **16,1%** cancelaram."

### 3. Pré-processamento (75 s) [card Pré-processamento, um item por vez]

"Fizemos cinco coisas.

Primeiro, tiramos o **CLIENTNUM**, que é só um número de identificação e não ajuda a prever nada. Também tiramos duas colunas **Naive Bayes** que já vieram na base: elas foram calculadas usando a própria resposta, então usá-las seria como colar na prova.

Segundo, os valores ausentes. Não tinha célula vazia, mas três colunas tinham o valor **Unknown**. Cerca de **30%** dos clientes têm pelo menos um Unknown, então apagar essas linhas jogaria fora muita coisa, e preencher seria inventar dado. Por isso deixamos o Unknown como mais uma categoria.

Terceiro, o **one-hot**. O modelo só entende número, então cada coluna de texto virou várias colunas de 0 e 1, uma para cada categoria.

Quarto, a **normalização**. O limite de crédito vai até 34 mil, e a taxa de utilização vai de 0 a 1. Usamos o **z-score**, que deixa todas as numéricas na mesma escala, para nenhuma dominar só por ter números grandes. Calculamos isso só com os dados de treino.

Quinto, o **desbalanceamento**. Não criamos dados artificiais. Dividimos treino e teste mantendo a mesma proporção de classes, e demos mais peso para os clientes que cancelaram."

### 4. Depois (25 s) [card Depois]

"Depois disso continuamos com os mesmos **10.127 clientes**, porque não apagamos nenhuma linha. Passamos de 19 para **37 características** por causa do one-hot: as 5 colunas de texto viraram 23 colunas, mais as 14 numéricas. A proporção das classes não mudou."

### 5. Mapa de correlação (20 s) [mapa]

"Por fim, o mapa de correlação depois do pré-processamento. Quanto mais forte a cor, mais as duas características andam juntas: azul é correlação positiva e vermelho é negativa. Quase tudo está escuro, perto de zero. Só **12 de 666 pares** passam de 0,5. Ou seja, no geral as características são pouco correlacionadas, e isso vai aparecer no PCA, que é o próximo slide."

## Glossário rápido

| Termo | O que é, em uma frase |
| --- | --- |
| Instância | Uma linha da base. Aqui, um cliente. |
| Característica | Uma coluna usada para prever. Idade, limite, gênero etc. |
| Classe | O que queremos prever: Attrition_Flag (cancelou ou não). |
| Churn | Cliente que cancelou o serviço. É a classe "Attrited". |
| Nominal | Categoria sem ordem. Ex.: gênero, estado civil. |
| Ordinal | Categoria com ordem. Ex.: escolaridade, faixa de renda. |
| Intervalar | Número cujo zero não significa "nada". Ex.: temperatura em °C. Não temos. |
| Racional | Número com zero de verdade, dá para dizer "o dobro". Ex.: idade, limite. |
| Valor ausente | Informação que falta. Aqui aparece como "Unknown". |
| Imputação | Preencher o ausente com um valor (ex.: o mais comum). Não fizemos. |
| One-hot | Transformar uma coluna de texto em várias colunas de 0 e 1. |
| Normalização | Colocar as numéricas na mesma escala. |
| Z-score | (valor − média) ÷ desvio-padrão. Fica com média 0 e desvio 1. |
| Vazamento | O modelo ver, sem querer, informação da resposta ou do teste. Resultado fica bom demais e falso. |
| Treino / teste | Parte dos dados para o modelo aprender / parte guardada para avaliar. |
| Estratificado | Dividir treino e teste mantendo 84% / 16% nos dois. |
| Peso de classe | Fazer o erro em quem cancelou "custar mais" para o modelo. |
| SMOTE | Técnica que cria clientes falsos da classe menor. Não usamos. |
| Correlação | Quanto duas colunas andam juntas, de −1 a 1. Perto de 0 = não andam juntas. |

## Perguntas prováveis e respostas

Responder curto. Se travar, voltar para a ideia central: **não perder dados, não inventar dados e não deixar o modelo ver a resposta.**

### Tipos de característica

1. **Por que 19 características, se o CSV tem 23 colunas?** Tiramos 4: o CLIENTNUM (ID), a Attrition_Flag (é a classe, não característica) e as 2 colunas Naive Bayes.
2. **Por que idade é racional e não intervalar?** Porque o zero é de verdade e dá para dizer "o dobro": 40 anos é o dobro de 20. Intervalar seria algo como temperatura em °C.
3. **Card_Category (Blue, Silver, Gold, Platinum) não tem ordem? Por que nominal?** Dá para argumentar que é ordinal. Mas, como usamos one-hot, a ordem não é usada de qualquer jeito, então na prática não muda o resultado.
4. **Escolaridade e renda são ordinais. Por que one-hot e não 1, 2, 3?** Por causa do Unknown: não dá para dizer em que posição da ordem ele fica. Com one-hot o Unknown vira só mais uma coluna.

### Valores ausentes

5. **Por que não apagaram as linhas com Unknown?** Seriam 3.046 clientes, cerca de 30% da base. E a taxa de cancelamento entre eles (16,9%) é quase igual à geral (16,1%), então o Unknown não esconde nenhum padrão estranho.
6. **Por que não preencheram com o valor mais comum?** Seria inventar informação. Só em escolaridade são 1.519 clientes; jogar todos na categoria mais comum distorceria a base.
7. **Tinha valor vazio (NaN) ou linha duplicada?** Não. Os ausentes só aparecem como "Unknown".

### One-hot e as 37 colunas

8. **Por que o número de características aumentou?** Pelo one-hot: Gender virou 2 colunas, Education 7, Marital 4, Income 6 e Card 4. São 23, mais as 14 numéricas = 37.
9. **Por que precisa de one-hot?** O modelo só trabalha com números. Se trocássemos texto por 1, 2, 3, o modelo acharia que existe ordem e distância entre categorias que não têm.

### Normalização

10. **O que o z-score faz?** Subtrai a média e divide pelo desvio-padrão. Toda numérica fica com média 0 e desvio 1.
11. **Por que normalizar?** O limite de crédito vai até 34 mil e a taxa de utilização vai de 0 a 1. Sem normalizar, no PCA e em modelos como KNN, a coluna com números grandes domina só por causa da escala.
12. **Por que z-score e não Min-Max (0 a 1)?** O Min-Max sofre com valores extremos: o limite de crédito tem cerca de 1.000 outliers, que espremeriam o resto perto de zero. E o PCA trabalha com variância, que é o que o z-score padroniza.
13. **Por que calcular só no treino?** Se usarmos a média da base inteira, o modelo "vê" um pouco do teste e o resultado fica melhor do que seria na vida real. Isso é vazamento.

### Desbalanceamento

14. **83,9% contra 16,1% é um problema?** É moderado (cerca de 5 para 1). O perigo é a acurácia: um modelo que sempre diz "não cancelou" acerta 84% e não serve para nada. Por isso olhamos recall, precisão e F1.
15. **Por que não usaram SMOTE?** O desbalanceamento não é extremo e o peso de classe já resolveu. Num teste rápido, a regressão logística foi de 54% para 82% de recall dos cancelamentos só com peso de classe.
16. **Por que a proporção das classes não mudou depois?** Porque não reamostramos: não criamos nem apagamos linhas.

### Remoções e anonimização

17. **Por que as colunas Naive Bayes vazam?** Elas são a saída de um classificador que já usou a Attrition_Flag. É como ter o gabarito na prova.
18. **Precisou anonimizar?** Pouco. A base não tem nome, CPF nem endereço; só tiramos o CLIENTNUM. Mas 51,8% dos clientes são únicos pela combinação idade + gênero + escolaridade + estado civil + renda + dependentes + cartão. Como é base pública e uso acadêmico, não generalizamos mais. Se fosse divulgar, agrupar idade em faixas de 10 anos derruba isso para 14,8%.

### Mapa de correlação

19. **Que correlação é essa?** Pearson, entre cada par de colunas. Vai de −1 a 1.
20. **Por que a diagonal é toda clara?** É cada coluna com ela mesma, que sempre dá 1.
21. **Quais são os pares mais fortes?** Gender_F com Gender_M (−1, uma é o contrário da outra). Credit_Limit com Avg_Open_To_Buy (0,996, porque o disponível é o limite menos o saldo devedor). Valor e quantidade de transações (0,81). Idade e tempo de banco (0,79).
22. **Por que tem quadradinhos avermelhados dentro de cada grupo do one-hot?** Dentro da mesma variável, se uma coluna é 1 as outras são 0, então elas têm correlação negativa entre si. É esperado.
23. **O que isso tem a ver com o PCA?** Como quase tudo é pouco correlacionado, dá para "juntar" pouca coisa. Por isso o PCA só reduziu de 14 para 8 componentes.
