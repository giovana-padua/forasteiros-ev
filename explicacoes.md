# Explicações do notebook: comparação OLS e Ridge para MP2,5

## Objetivo

O notebook aborda a Parte A do [desafio](https://github.com/oukawa/desafio-ev): prever MP2,5 diário. Ele compara **OLS** (`LinearRegression`, sem penalização) e **Ridge** (regressão linear com penalização L2), além de manter HistGradientBoosting como referência não linear. Persistência e média móvel de sete dias são baselines simples, não modelos de aprendizado adicionais.

## Dados, EDA e divisão temporal

O calendário diário é completado antes da engenharia de atributos. A divisão reserva os últimos 365 dias para teste: desenvolvimento de 17/07/2018 a 21/04/2021, teste de 22/04/2021 a 21/04/2022. O desenvolvimento tem 960 alvos observados; o teste tem 337 em 365 dias.

A EDA e as correlações usam somente o desenvolvimento. Correlações de Pearson excluem direção do vento e calendários cíclicos como variáveis numéricas brutas. A série é marcada em 11/03/2020 e resumida antes/depois dessa data para inspeção descritiva de mudança de regime; isso não é teste causal nem análise formal de quebra estrutural.

## Atributos e prevenção de redundâncias

Há 29 atributos, incluindo meteorologia, vento em componentes vetoriais `u` e `v`, índice de ventilação, interação umidade-temperatura, chuva acumulada nos três dias anteriores, dias desde a última chuva, calendários cíclicos em seno/cosseno, lags meteorológicos e lags/médias de MP2,5.

Lags e médias de MP2,5 usam preenchimento causal limitado a dois dias e entram em escala logarítmica. Foram removidos a média móvel de três dias e o delta redundante. A tendência temporal bruta foi removida porque árvores não extrapolam tendências além do treino.

## Comparação justa entre OLS e Ridge

OLS e Ridge usam os mesmos atributos, `SimpleImputer(strategy="median", add_indicator=True)`, `StandardScaler`, transformação `log(mp25)` e correção de retransformação. A única diferença estrutural é a penalização L2 de Ridge. `alpha` foi selecionado entre 0,01 e 10.000 por RMSE médio nos cinco folds; o melhor foi 100.

O HistGradientBoosting também aprende `log(mp25)` e usa a mesma smearing correction, mas recebe os valores `NaN` diretamente, sem imputador. Seus parâmetros foram selecionados numa grade de 12 combinações. Todos os modelos são pontuados na escala original de µg/m³.

A smearing correction de Duan aplica `exp(previsão_log) × média(exp(resíduo_log_treino))`. O fator é estimado apenas no treino de cada fold ou no desenvolvimento completo antes do teste, sem usar os alvos de validação/teste. Como usa resíduos ajustados no próprio treino, pode subestimar o fator em caso de sobreajuste.

## Validação cronológica

A validação usa cinco janelas expansivas de 90 dias. As mesmas janelas comparam OLS, Ridge, HistGradientBoosting e dois baselines. Como `alpha` e os parâmetros do HistGradientBoosting são selecionados nessas mesmas janelas, as médias de CV participam da seleção e podem ser otimistas; o teste anual permanece separado.

| Método | RMSE médio CV | MAE médio CV | R² médio CV | MAPE médio CV |
|---|---:|---:|---:|---:|
| HistGradientBoosting | **4,395** | **3,324** | **0,673** | **22,43%** |
| Ridge (`alpha=100`) | 4,684 | 3,557 | 0,612 | 25,18% |
| OLS | 4,803 | 3,680 | 0,603 | 24,75% |
| Persistência | 7,640 | 5,699 | 0,143 | 41,27% |
| Média móvel 7 dias | 8,597 | 7,074 | −0,113 | 55,99% |

Ridge teve RMSE médio 0,119 µg/m³ menor que OLS na validação. HistGradientBoosting foi o melhor modelo treinado nessa média.

## Teste anual e temporada seca

O teste final contém um ciclo anual, com 337 alvos observados. Junho a setembro tem 105 observações; outubro a maio tem 232.

| Método | R² | RMSE (µg/m³) | MAE (µg/m³) | MAPE |
|---|---:|---:|---:|---:|
| HistGradientBoosting | **0,651** | **7,337** | **4,676** | **24,26%** |
| OLS | 0,633 | 7,524 | **4,544** | **23,86%** |
| Ridge (`alpha=100`) | 0,578 | 8,070 | 4,852 | 25,41% |
| Persistência | 0,437 | 9,319 | 6,344 | 45,13% |
| Média móvel 7 dias | 0,100 | 11,780 | 8,407 | 63,83% |

| Junho a setembro | R² | RMSE (µg/m³) | MAE (µg/m³) | MAPE |
|---|---:|---:|---:|---:|
| HistGradientBoosting | **0,562** | **11,168** | 7,660 | **28,43%** |
| OLS | 0,554 | 11,268 | **7,247** | 27,56% |
| Ridge | 0,476 | 12,218 | 8,015 | 30,32% |
| Persistência | 0,412 | 12,945 | 9,228 | 54,63% |
| Média móvel 7 dias | −0,087 | 17,594 | 13,498 | 88,97% |

![Comparação de OLS, Ridge e HistGradientBoosting na validação, no teste anual e na temporada seca](comparacao_tres_modelos.png)

*Cada linha representa um dos três modelos; baselines foram omitidos do gráfico. R² é melhor quando aumenta; RMSE, MAE e MAPE são melhores quando diminuem.*

O OLS foi melhor que Ridge no teste anual e em junho-setembro, apesar de Ridge ter sido ligeiramente melhor em RMSE médio CV. O HistGradientBoosting teve menor RMSE no teste anual e na temporada seca. A diferença entre períodos confirma que uma métrica agregada esconde a maior dificuldade dos meses secos.

## Estabilidade e interpretação dos coeficientes

Para comparar estabilidade, o notebook ajusta OLS e Ridge em cada fold e calcula o desvio-padrão dos coeficientes padronizados entre os cinco trechos de treino. Entre atributos não cíclicos e sem indicadores de ausência:

| Medida entre folds | OLS | Ridge |
|---|---:|---:|
| Mediana do desvio-padrão dos coeficientes | 0,0067 | **0,0036** |
| Maior desvio-padrão de coeficiente | 0,0683 | **0,0127** |
| Atributos que trocaram de sinal | 2 | 3 |

Ridge reduziu a dispersão dos coeficientes. A contagem de inversões de sinal, sozinha, não favoreceu Ridge: as inversões dos dois modelos ocorreram em coeficientes pequenos, próximos de zero. A variabilidade também pode refletir mudança temporal dos dados, além de multicolinearidade.

Os coeficientes cíclicos são avaliados em pares. No ajuste final, por exemplo, a amplitude anual foi 0,232 em log para OLS e 0,148 para Ridge, com pico aproximado em agosto em ambos. Não se interpreta `ano_sen` ou `ano_cos` isoladamente.

Entre as associações não cíclicas do ajuste final, a umidade relativa (`ur`) teve coeficiente de −0,338 em log para OLS (variação associada de −28,7% por desvio-padrão) e −0,135 para Ridge (−12,6%). Essa diferença ilustra que a leitura individual dos efeitos depende da regularização. Os coeficientes descrevem associações condicionais do modelo e não efeitos causais.

## Minha avaliação

- **Escolha final: OLS.** Entre OLS e Ridge, teve menores erros no teste anual e em junho-setembro e mantém uma forma linear direta, coerente com o objetivo de explicar a previsão.
- **Ridge como alternativa:** teve RMSE médio de validação ligeiramente menor e coeficientes menos dispersos entre folds. Se o cliente priorizar estabilidade dos coeficientes entre períodos, Ridge é uma opção defensável, embora tenha maior erro no teste anual.
- **HistGradientBoosting:** teve o menor RMSE médio CV e o menor RMSE no teste anual. É a escolha quando precisão preditiva tem prioridade sobre explicações por coeficientes lineares.

O teste cobre um único ciclo anual; esses resultados não garantem que OLS será superior em anos futuros. Reavalie a escolha quando houver dados de outro ano.

## Organização do notebook

1. **Dados e qualidade:** completa o calendário, reserva um ciclo anual e resume nulos no desenvolvimento.
2. **EDA:** explora somente o desenvolvimento, evita correlações circulares brutas e inspeciona março de 2020.
3. **Engenharia:** cria vetores de vento, atributos físicos, ciclos e lags em log sem redundâncias exatas.
4. **Modelos:** define OLS, Ridge, HistGradientBoosting, smearing e métricas comuns.
5. **Validação:** compara folds, seleciona `alpha` e parâmetros do HistGradientBoosting, avalia baselines e estabilidade de coeficientes.
6. **Teste anual:** calcula métricas gerais e por temporada.
7. **Interpretação:** compara coeficientes OLS/Ridge e pares sazonais.
8. **Conclusão:** apresenta os resultados e a recomendação condicionada ao objetivo.
