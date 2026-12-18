# Transaction Value Regression Lab

## Sobre o projeto

Este projeto utiliza o conjunto de dados **Credit Card Transactions Fraud Detection** para desenvolver um modelo de regressão capaz de prever o valor (`amt`) de transações legítimas.

O objetivo é investigar o comportamento dos dados, construir modelos progressivamente e compreender seu desempenho por meio de métricas de avaliação, análise de resíduos e investigação dos erros.

O projeto também serve como aplicação prática de conceitos de Análise Exploratória de Dados (EDA), Model Evaluation e Feature Engineering.

## Análise Exploratória de Dados (EDA)

### 1. Distribuição dos valores das transações (`amt`)

**Observações:**

- A variável apresenta assimetria extremamente positiva (skewness = 42,28).
- Após a transformação logarítmica, a assimetria passou para -0,45.
- O boxplot identificou valores extremos, incluindo transações acima de 25 mil.

**Interpretações:**

- A distribuição original apresenta forte concentração de valores menores e uma cauda longa à direita.
- A transformação logarítmica comprimiu os valores elevados e reduziu significativamente a assimetria.
- A transformação foi utilizada apenas para investigação exploratória. Sua aplicação ao target durante a modelagem ainda será avaliada experimentalmente.

### 2. Distribuição dos valores por categoria (`category`)

**Observações:**

- `grocery_pos`, `gas_transport` e `grocery_net` apresentaram as maiores medianas.
- `travel`, `shopping_net` e `shopping_pos` apresentaram grandes dispersões.
- `travel` apresentou uma diferença expressiva entre média (111,50) e mediana (6,26).
- Todas as categorias apresentaram assimetria positiva, embora em intensidades diferentes.

**Comparação das medidas de dispersão:**

- O desvio-padrão (STD) e o intervalo interquartil (IQR) foram utilizados para investigar diferentes aspectos da dispersão.
- O STD considera todas as observações e é sensível a valores extremos.
- O IQR representa a amplitude dos 50% centrais da distribuição e é mais robusto a valores extremos.
- `travel` apresentou uma diferença particularmente expressiva entre essas medidas, sugerindo que valores distantes da região central influenciam significativamente sua dispersão global.

**Interpretações:**

- A diferença entre média e mediana de `travel` sugere forte influência de valores elevados.
- A comparação entre STD e IQR mostra que a dispersão central e a dispersão global podem apresentar comportamentos diferentes.
- A categoria parece ter relação relevante com a distribuição dos valores das transações.

### 3. Comparação entre transações legítimas e fraudulentas (`is_fraud`)

**Observações:**

- As transações fraudulentas representam aproximadamente 0,58% da base.
- A mediana das transações legítimas foi 47,28, enquanto a das fraudulentas foi 396,50.
- O IQR das legítimas foi 72,93, enquanto o das fraudulentas foi 520,40.
- Ambas as classes apresentam assimetria positiva.
- A metade superior do IQR das transações fraudulentas apresentou maior amplitude.
- Valores elevados não indicam necessariamente fraude.

**Interpretações:**

- Neste conjunto de dados, as transações fraudulentas apresentam valores centrais e dispersão interquartil consideravelmente maiores.
- A distribuição dos valores apresenta diferenças relevantes entre as duas classes.
- O valor da transação, isoladamente, não é suficiente para determinar se uma operação é fraudulenta.

### 4. Investigação complementar: multimodalidade de `log(amt)`

**Observações:**

- Cinco categorias apresentaram distribuições multimodais:
  - `misc_net`
  - `misc_pos`
  - `shopping_net`
  - `shopping_pos`
  - `travel`
- As demais categorias apresentaram distribuições unimodais.
- Alguns picos das distribuições individuais também aparecem no histograma geral de `log(amt)`.
- As distribuições individuais apresentam diferentes regiões de concentração e formatos.

**Interpretações:**

- A distribuição geral de `log(amt)` parece refletir a combinação de diferentes distribuições condicionadas às categorias.
- A sobreposição dessas distribuições pode contribuir para a formação dos picos observados no histograma geral.

**Hipótese:**

- A multimodalidade observada em determinadas categorias pode estar associada a outras características das transações, capazes de explicar diferenças entre os grupos de valores dentro de uma mesma categoria.

Essa hipótese ainda não foi comprovada. A investigação de possíveis variáveis explicativas será realizada antes da construção da regressão linear, considerando também os resultados do baseline.

## Plano de desenvolvimento

1. Construir um modelo baseline utilizando a mediana de `amt` por categoria.
2. Investigar possíveis variáveis explicativas para os diferentes padrões de distribuição encontrados nas categorias multimodais.
3. Implementar regressão linear.
4. Avaliar os modelos utilizando MAE, MSE, RMSE e R².
5. Investigar resíduos e erros, inclusive por segmentos.
6. Aplicar Feature Engineering experimentalmente, comparando os resultados.
7. Investigar os erros e limitações dos modelos antes de considerar abordagens mais complexas.

## Escopo e decisões metodológicas

- O objetivo da regressão é prever valores de transações legítimas.
- A variável `is_fraud` será utilizada para identificar e selecionar as transações legítimas durante o treinamento e para delimitar a população avaliada, mas não será utilizada como variável preditora.
- Essa seleção permite estudar o comportamento dos valores das transações legítimas, mas representa uma limitação em relação a um cenário real: não seria possível conhecer antecipadamente o rótulo de todas as transações. Fraudes não identificadas poderiam contaminar os dados utilizados no treinamento.
- As transformações e os novos atributos serão avaliados experimentalmente, evitando assumir antecipadamente que uma determinada abordagem produzirá melhores resultados.
- A avaliação dos modelos será utilizada para orientar as próximas etapas do desenvolvimento.