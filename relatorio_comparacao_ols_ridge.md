# Relatório: OLS versus Ridge para previsão diária de MP2,5

## Resumo executivo

OLS e Ridge foram comparados com os mesmos atributos e protocolo temporal. **OLS teve melhor erro no teste anual reservado** (RMSE 7,52 contra 8,07 µg/m³ para Ridge) e também em junho-setembro. **Ridge teve RMSE médio de validação ligeiramente menor** (4,68 contra 4,80) e seus coeficientes variaram menos entre folds.

A escolha final do notebook é **OLS**, que teve menores erros que Ridge no teste anual e em junho-setembro. Ridge permanece como alternativa se o cliente preferir coeficientes mais constantes entre períodos. HistGradientBoosting teve o menor RMSE geral no teste (7,34 µg/m³), se a prioridade for previsão em vez de explicabilidade linear.

## Como comparei

- Desenvolvimento: 1.010 dias, de 17/07/2018 a 21/04/2021, com 960 alvos conhecidos.
- Teste: 365 dias, de 22/04/2021 a 21/04/2022, com 337 alvos conhecidos.
- Teste seco: junho a setembro, 105 alvos observados.
- OLS: `LinearRegression`, sem penalização.
- Ridge: `Ridge`, com `alpha` escolhido por RMSE médio em cinco folds cronológicos de 90 dias. A busca testou 0,01, 0,1, 1, 10, 100, 1.000 e 10.000; o valor escolhido foi 100.
- Ambos usaram os mesmos 29 atributos, imputação por mediana com indicadores de ausência, padronização, `log(mp25)` e correção de retransformação de Duan. As métricas foram calculadas em µg/m³, após a retransformação.
- HistGradientBoosting recebeu os mesmos alvos logarítmicos e smearing, mas usou o tratamento nativo de valores ausentes. Persistência e média móvel de sete dias serviram como baselines.

A validação seleciona `alpha` e parâmetros do HistGradientBoosting usando os próprios folds reportados. Assim, as médias CV fazem parte da seleção e podem ser otimistas. O teste anual ficou fora dessa seleção.

## Validação cronológica

| Método | RMSE médio CV | MAE médio CV | R² médio CV | MAPE médio CV |
|---|---:|---:|---:|---:|
| HistGradientBoosting | **4,395** | **3,324** | **0,673** | **22,43%** |
| Ridge (`alpha=100`) | 4,684 | 3,557 | 0,612 | 25,18% |
| OLS | 4,803 | 3,680 | 0,603 | 24,75% |
| Persistência | 7,640 | 5,699 | 0,143 | 41,27% |
| Média móvel 7 dias | 8,597 | 7,074 | −0,113 | 55,99% |

Ridge ficou 0,119 µg/m³ abaixo de OLS em RMSE médio CV, uma diferença pequena.

## Teste anual

| Método | R² | RMSE (µg/m³) | MAE (µg/m³) | MAPE |
|---|---:|---:|---:|---:|
| HistGradientBoosting | **0,651** | **7,337** | 4,676 | 24,26% |
| OLS | 0,633 | 7,524 | **4,544** | **23,86%** |
| Ridge (`alpha=100`) | 0,578 | 8,070 | 4,852 | 25,41% |
| Persistência | 0,437 | 9,319 | 6,344 | 45,13% |
| Média móvel 7 dias | 0,100 | 11,780 | 8,407 | 63,83% |

OLS reduziu o RMSE do Ridge em 0,546 µg/m³ no teste. Isso corresponde a cerca de 6,8% do RMSE de Ridge. HistGradientBoosting continuou com o menor RMSE entre os métodos treinados.

## Temporada seca: junho a setembro

| Método | R² | RMSE (µg/m³) | MAE (µg/m³) | MAPE |
|---|---:|---:|---:|---:|
| HistGradientBoosting | **0,562** | **11,168** | 7,660 | 28,43% |
| OLS | 0,554 | 11,268 | **7,247** | **27,56%** |
| Ridge | 0,476 | 12,218 | 8,015 | 30,32% |
| Persistência | 0,412 | 12,945 | 9,228 | 54,63% |
| Média móvel 7 dias | −0,087 | 17,594 | 13,498 | 88,97% |

OLS também superou Ridge neste recorte; HistGradientBoosting teve RMSE ligeiramente menor. Os erros secos são bem maiores que os agregados do ano, então é importante não escolher pelo resultado em meses menos críticos.

## Estabilidade dos coeficientes

![Comparação de OLS, Ridge e HistGradientBoosting na validação, no teste anual e na temporada seca](comparacao_tres_modelos.png)

*Cada linha representa um dos três modelos; baselines foram omitidos do gráfico. R² é melhor quando aumenta; RMSE, MAE e MAPE são melhores quando diminuem.*

Os coeficientes padronizados foram ajustados nos cinco trechos de treino. Entre atributos não cíclicos e sem indicadores de ausência:

| Medida | OLS | Ridge |
|---|---:|---:|
| Mediana do desvio-padrão entre folds | 0,0067 | **0,0036** |
| Maior desvio-padrão de coeficiente | 0,0683 | **0,0127** |
| Número de atributos com inversão de sinal | 2 | 3 |

Ridge reduziu a dispersão dos coeficientes. A contagem de inversões de sinal não favorece automaticamente Ridge: os sinais que variaram envolveram coeficientes pequenos, próximos de zero, nos dois métodos. Essa variação também pode representar mudança temporal real, além de instabilidade por colinearidade.

Os valores finais ilustram a dependência da interpretação em relação à regularização. Para `ur`, OLS estimou −0,338 em escala log por desvio-padrão (cerca de −28,7% na previsão retransformada); Ridge estimou −0,135 (cerca de −12,6%). Em atributos correlacionados, essa diferença é material. Os coeficientes são associações condicionais e não devem ser tratados como efeitos causais.

## Minha opinião

A escolha final é **OLS**: entre as regressões lineares, teve menores RMSE, MAE e MAPE no teste anual e menor RMSE em junho-setembro. Isso mantém uma regressão linear simples para explicar o trabalho e corresponde ao desempenho observado no ciclo reservado.

Eu ofereceria **Ridge como alternativa ao cliente** se ele preferir coeficientes mais constantes entre períodos. Ridge teve menor dispersão dos coeficientes nos folds e RMSE CV ligeiramente menor, mas foi pior no teste anual. Essa estabilidade não transforma os coeficientes em efeitos causais.

Se a prioridade for apenas menor RMSE, escolheria HistGradientBoosting, que superou ambas as regressões no CV e no teste. Como há apenas um ciclo anual reservado, eu revisaria a decisão quando houver novos dados.

## Limitações

- Um único ciclo anual de teste é melhor que um holdout de seis meses, mas não prova generalização para vários anos ou extremos futuros.
- A busca de `alpha` e dos parâmetros de HistGradientBoosting usa as mesmas janelas reportadas; uma validação temporal aninhada daria estimativas menos otimistas.
- O fator de smearing usa resíduos ajustados no trecho de treino, que podem subestimar a dispersão fora da amostra.
- A estabilidade entre folds mistura sensibilidade da estimação e mudanças reais entre períodos.
