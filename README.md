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

### Avaliação do baseline por categoria

**Configuração experimental**

- Separação temporal: treino de 01/01/2019 a 31/03/2020; teste de 01/04/2020 a 21/06/2020.
- Foram utilizadas somente transações legítimas (`is_fraud == 0`) em ambos os conjuntos.
- Treino: 1.091.350 transações.
- Teste: 197.819 transações.
- As medianas por categoria foram calculadas exclusivamente no conjunto de treino.

**Resultados gerais**

- MAE geral: 43,54.
- O MAE geral corresponde à média dos erros absolutos de todas as transações, sendo ponderado implicitamente pela quantidade de registros de cada categoria.
- O MAE ponderado calculado a partir dos resultados por categoria também foi 43,54.

**Perspectiva 1 — Erro absoluto**

- As categorias multimodais apresentaram os maiores MAEs.
- `gas_transport` apresentou o menor MAE absoluto.
- `grocery_pos` apresentou MAE de 36,37.

**Perspectiva 2 — Erro relativo à mediana**

- Foi calculada a razão entre o MAE de cada categoria e sua mediana de `amt` no treino.
- As categorias multimodais continuaram apresentando os maiores erros relativos.
- `grocery_pos`, que apresentava MAE absoluto próximo da média geral, passou a ocupar a terceira menor posição em MAE relativo.
- `gas_transport` continuou apresentando o menor erro relativo.

**Limitação da segunda perspectiva**

- A divisão do MAE pela mediana pode favorecer categorias com medianas maiores e inflar a razão em categorias com medianas pequenas.
- Como as categorias multimodais apresentam medianas relativamente baixas, seus erros relativos devem ser interpretados com cautela.

**Perspectiva 3 — Erro em relação à dispersão dos valores**

- Foi calculada a razão entre o MAE do baseline e o desvio absoluto médio dos valores de `amt` em torno da mediana de cada categoria no conjunto de teste.
- A razão apresentou valores próximos de 1 em todas as categorias.

**Interpretação e limitação**

- A mediana é o valor constante que minimiza o erro absoluto médio de um conjunto de observações.
- Portanto, ao comparar o MAE do baseline, baseado na mediana do treino, com o desvio absoluto médio em torno da mediana do teste, estamos comparando o erro de uma previsão constante com o menor erro possível para uma previsão constante no próprio conjunto de teste.
- Se as medianas de treino e teste forem próximas, é esperado que essas medidas também apresentem valores semelhantes.
- Assim, a razão próxima de 1 sugere que a mediana do treino está próxima do ótimo para uma previsão constante no teste, mas não permite distinguir adequadamente o desempenho entre categorias multimodais e unimodais.
- Essa comparação é exclusivamente descritiva e não representa uma métrica independente de desempenho ou uma comparação com outro modelo preditivo.

**Interpretação geral do baseline**

- As categorias multimodais apresentaram os maiores erros absolutos e permaneceram entre as categorias com maiores erros relativos à mediana do treino.
- A comparação com a dispersão em torno da mediana do teste não acrescentou evidências suficientes para diferenciar o comportamento das categorias.
- Os resultados reforçam a hipótese de que uma única mediana pode não representar adequadamente diferentes concentrações de valores dentro de uma mesma categoria.

**Próxima investigação**

- Investigar se outras variáveis conseguem explicar as diferentes concentrações de valores dentro das categorias multimodais.
- A avaliação do erro em `log(amt)` será realizada posteriormente, durante a comparação do baseline com os modelos de regressão, permitindo analisar também o comportamento dos erros em uma escala multiplicativa.

**Hipótese**

- Outras variáveis podem ajudar a distinguir essas concentrações e reduzir os erros de previsão.

### Investigação: resíduos por hora

**Metodologia**

- Utilizamos uma divisão temporal interna: janeiro a dezembro de 2019 para calcular as medianas e janeiro a março de 2020 para validação.
- Calculamos os resíduos como amt - amt_pred.
- Investigamos as cinco categorias multimodais.
- Agrupamos os resíduos por categoria e hora, utilizando a mediana e registrando a quantidade de observações.

**Observações**

- `misc_net`: resíduos próximos de zero durante a madrugada e manhã, com oscilações positivas expressivas em determinados horários posteriores.
- `misc_pos`: mudança bastante evidente de resíduos positivos para negativos a partir das 12h.
- `shopping_net`: algumas oscilações, mas sem mudanças tão abruptas.
- `shopping_pos`: medianas próximas de zero durante todo o período.
- `travel: medianas` próximas de zero nos horários observados (12h–23h). Não existem observações entre 0h e 11h.

**Interpretações**

- `hour` parece conter informação potencialmente útil para explicar os valores de `misc_net` e `misc_pos`.
- Sua contribuição pode variar conforme a categoria.
- As medianas próximas de zero em `shopping_pos` e `travel` indicam ausência de viés direcional expressivo por horário, mas não necessariamente erros individuais pequenos.

**Hipóteses e limitações**

- As oscilações podem indicar padrões temporais ainda não capturados pelo baseline.
- Mudanças entre janeiro, fevereiro e março podem estar influenciando os resultados.
- Os padrões ainda precisam ser testados em dados não utilizados na investigação.
- A ausência de horários em `travel` limita nossas conclusões sobre essa categoria.

### Investigação: resíduos por dia da semana (`day_of_week`)

**Metodologia**

- Utilizamos a mesma divisão temporal interna: 2019 para calcular as medianas do baseline e janeiro a março de 2020 para validação.
- Agrupamos os resíduos por categoria e dia da semana, utilizando a mediana e registrando a quantidade de observações.
- Para verificar a consistência dos padrões observados, repetimos a análise separadamente para janeiro, fevereiro e março.
- Mantivemos o foco nas cinco categorias multimodais.

**Observações**

- `misc_net`: não apresentou um padrão semanal consistente. As medianas mudaram de direção entre os meses, com predominância de resíduos negativos em fevereiro e positivos em março.
- `misc_pos`: apresentou as diferenças mais expressivas. Quarta-feira teve resíduos positivos nos três meses, enquanto sexta-feira apresentou resíduos negativos nos três meses.
- `shopping_net`: medianas próximas de zero, sem padrões semanais expressivos.
- `shopping_pos`: medianas próximas de zero, com pequenas oscilações entre os meses.
- `travel`: medianas próximas de zero, embora algumas oscilações tenham sido observadas. Possui contagens menores em comparação com as demais categorias.

**Interpretações**

- `day_of_week` apresenta informação potencialmente útil para explicar parte dos resíduos de `misc_pos`.
- Nas demais categorias, não encontramos evidências tão expressivas de um padrão semanal consistente.
- A contribuição de `day_of_week` pode depender da categoria, sugerindo uma possível interação entre essas variáveis.

**Hipóteses e limitações**

- O comportamento observado em `misc_pos` pode indicar diferenças sistemáticas entre determinados dias da semana.
- As mudanças entre os meses, especialmente em `misc_net`, podem indicar influência de variações temporais não capturadas pelo baseline.
- Os padrões identificados ainda precisam ser testados em modelos preditivos para verificar se realmente contribuem para melhorar as previsões.
- As medianas dos resíduos não representam a magnitude dos erros individuais, portanto valores próximos de zero não garantem erros pequenos.

### Investigação: resíduos por idade (`age`)

**Metodologia**

- Calculamos a idade do titular no momento da transação, considerando mês e dia de nascimento.
- Utilizamos a mesma divisão temporal interna: 2019 para calcular as medianas do baseline e janeiro a março de 2020 para validação.
- Agrupamos os resíduos por categoria e idade, utilizando a mediana e registrando a quantidade de transações.
- Para reduzir oscilações decorrentes de grupos com poucas observações, aplicamos *binning*, agrupando as idades em intervalos de dez anos.
- Repetimos a análise separadamente para janeiro, fevereiro e março, verificando a consistência dos padrões observados.
- Mantivemos o foco nas cinco categorias multimodais.

**Observações**

- `misc_net`: apresentou resíduos positivos nas faixas etárias mais jovens e predominantemente negativos a partir dos 50 anos. A transição foi observada nos três meses, embora algumas faixas apresentassem pequenas inversões.
- `misc_pos`: apresentou o padrão mais consistente e expressivo. Os resíduos foram positivos até a faixa de 40–49 anos e negativos a partir dos 50 anos, com magnitudes relativamente estáveis entre os meses.
- `shopping_pos`: apresentou resíduos fortemente positivos na faixa de 10–19 anos nos três meses. Nas faixas de 20–49 anos, as medianas ficaram próximas de zero, enquanto a partir dos 50 anos predominaram resíduos negativos.
- `shopping_net`: apresentou uma transição semelhante à de `misc_net` e `misc_pos`, mas com resíduos de menor magnitude.
- `travel`: apresentou oscilações entre resíduos positivos e negativos. Embora exista uma tendência de transição por volta dos 50 anos, ela é menos consistente e algumas faixas possuem contagens menores.

**Interpretações**

- `age` apresenta informação potencialmente útil para explicar parte dos resíduos de quatro das cinco categorias investigadas.
- A mudança de direção dos resíduos ocorre aproximadamente na transição entre as faixas de 40–49 e 50–59 anos em `misc_net`, `misc_pos`, `shopping_pos` e `shopping_net`.
- A magnitude dessa associação varia conforme a categoria. `misc_net` e `misc_pos` apresentam diferenças mais expressivas, enquanto `shopping_net` apresenta diferenças menores.
- Os resultados sugerem uma possível interação entre `age` e `category`, pois a relação entre idade e resíduos não apresenta a mesma magnitude em todas as categorias.

**Hipóteses e limitações**

- `age` pode contribuir para melhorar as previsões, especialmente quando combinada com `category`. Essa hipótese ainda precisa ser testada em modelos preditivos.
- As medianas dos resíduos representam o viés direcional dos erros, não sua magnitude individual. Valores próximos de zero não garantem erros pequenos.
- As contagens representam transações, não titulares únicos. Um mesmo titular pode aparecer diversas vezes.
- Faixas com menos observações podem apresentar medianas menos estáveis.
- O dataset utilizado é sintético. Portanto, os padrões identificados descrevem este conjunto de dados e não devem ser interpretados automaticamente como comportamentos de consumidores reais.
- As associações observadas não demonstram causalidade nem garantem generalização para outros conjuntos de dados.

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