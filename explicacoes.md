# Explicações do notebook: previsão diária de MP2,5

## Objetivo

O notebook trabalha a Parte A do [desafio](https://github.com/oukawa/desafio-ev): prever a concentração diária de MP2,5 (`mp25`) a partir de `pm25_diário.csv`. O repositório descreve a série diária de 17/07/2018 a 21/04/2022 e pede R², RMSE e MAPE. Também reportamos MAE, que expressa o erro absoluto médio em µg/m³. A reconstrução dos poluentes horários da Parte B não faz parte desta análise.

A comparação mantém somente dois modelos: **Regressão Linear** e **HistGradientBoosting**. A escolha final é a Regressão Linear com alvo transformado em log, pela transparência de seus coeficientes e por produzir previsões positivas neste dataset.

## Dados e preparação

O arquivo contém 1.375 dias entre 17/07/2018 e 21/04/2022. Há 78 alvos `mp25` ausentes, além de 106 ausências nas colunas de vento. O calendário é completado com frequência diária, sem preencher o alvo. Alvos ausentes não entram no ajuste nem nas métricas. A imputação pela mediana das variáveis explicativas acontece dentro dos pipelines; cada fold aprende a mediana somente com seu trecho de treino.

A exploração mostra a distribuição e a série temporal de MP2,5 e as correlações de Pearson. Correlações são associações descritivas, não evidência causal.

## Atributos e hipótese de previsão

O modelo usa 26 atributos: variáveis meteorológicas, chuva transformada com `log1p`, seno/cosseno para direção do vento e calendários cíclicos, tendência temporal, atrasos de MP2,5 dos dias 1, 2, 3, 7, 14 e 30, médias móveis deslocadas e desvio-padrão móvel. As estatísticas históricas usam `shift(1)`, então não contêm o alvo do próprio dia.

A avaliação é *walk-forward*: supõe que a meteorologia do dia e as medidas reais de MP2,5 de dias anteriores estejam disponíveis. O resultado não necessariamente representa várias previsões futuras sem receber novas observações intermediárias.

## Transformação do alvo da Regressão Linear

Os 1.297 valores observados de `mp25` são estritamente positivos (mínimo de 3,208 µg/m³). Por isso, o ajuste da Regressão Linear usa `log(mp25)`. A transformação é aplicada pelo `TransformedTargetRegressor` apenas quando o modelo é ajustado em cada fold ou no conjunto de desenvolvimento. Ao prever, o mesmo componente aplica `exp` para retornar o resultado à escala original, em µg/m³.

A coluna `mp25` no dataset permanece inalterada; a transformação ocorre internamente no alvo de treino. Como `exp` de qualquer número real é positivo, as previsões reconvertidas não podem ser negativas. Se o dataset passar a conter alvos iguais a zero ou negativos, `log` deixa de ser aplicável e a transformação terá de ser revista.

## Validação e teste

A divisão é cronológica: os primeiros 85% (1.168 dias) formam o desenvolvimento e os 15% mais recentes (207 dias, de 27/09/2021 a 21/04/2022) formam o teste final. Há 1.101 alvos conhecidos no desenvolvimento e 196 no teste.

A validação usa cinco janelas expansivas, cada uma com 90 dias. Os dois modelos usam os mesmos atributos e as mesmas janelas. O HistGradientBoosting escolhe parâmetros por RMSE médio numa grade de 12 combinações; venceu `learning_rate=0.07`, `max_leaf_nodes=7`, `l2_regularization=1`, com `random_state=42`. Como a grade é escolhida e comparada nas mesmas janelas, o RMSE CV desse modelo pode ser otimista. O teste final permanece separado e não participa da seleção.

| Modelo | RMSE médio CV | MAE médio CV | R² médio CV | MAPE médio CV |
|---|---:|---:|---:|---:|
| Regressão Linear com alvo log | 6,344 | 4,553 | 0,654 | 26,02% |
| HistGradientBoosting | **5,982** | **4,531** | **0,686** | **27,51%** |

No teste final:

| Modelo | R² | RMSE (µg/m³) | MAE (µg/m³) | MAPE | Previsões negativas |
|---|---:|---:|---:|---:|---:|
| Regressão Linear com alvo log | 0,677 | 3,702 | **2,811** | **20,54%** | **0** |
| HistGradientBoosting | **0,678** | **3,694** | 3,004 | 27,28% | 0 |

No teste, o R² da Regressão Linear com alvo log indica que o modelo explica cerca de 67,7% da variação observada. O RMSE de 3,70 µg/m³ e o MAE de 2,81 µg/m³ resumem os erros absolutos; o MAPE de 20,54% resume o erro relativo médio. O HistGradientBoosting obteve RMSE ligeiramente menor e R² ligeiramente maior, enquanto a Regressão Linear obteve MAE e MAPE menores nesse período.

## Por que a Regressão Linear foi escolhida

A Regressão Linear com alvo log foi escolhida pela interpretabilidade de seus coeficientes. Como o alvo é modelado em escala logarítmica, um coeficiente padronizado `β` corresponde a um fator `exp(β)` na previsão reconvertida. A variação percentual associada a um aumento de um desvio-padrão em um atributo é `100 × (exp(β) − 1)`, mantendo os outros atributos constantes.

No ajuste com o conjunto de desenvolvimento, entre os coeficientes de maior magnitude estão `ur` (aproximadamente −18,4% por desvio-padrão), `ano_cos` (−17,6%) e `temp` (+17,4%). Por exemplo, no modelo ajustado, um aumento de um desvio-padrão na umidade relativa está associado a uma previsão reconvertida cerca de 18,4% menor, mantendo os outros atributos constantes. A tabela e o gráfico no notebook mostram outros coeficientes. São associações condicionais, não relações causais; a interpretação percentual também deve considerar as relações entre os atributos.

A escolha não significa que a Regressão Linear teve o menor erro em todas as métricas. No teste os modelos ficaram muito próximos em RMSE; a regressão foi escolhida por permitir explicar como os atributos entram na estimativa e por garantir saída positiva com a transformação logarítmica.

## Limitações

A transformação logarítmica garante previsões positivas porque os alvos observados deste dataset são positivos. Se novos dados incluírem valores nulos ou negativos, será necessário adaptar a transformação. A avaliação também depende da hipótese *walk-forward*, da estabilidade das relações entre variáveis ao longo do tempo e da disponibilidade das medições recentes de MP2,5.

## Organização do notebook

1. **Título e escopo:** define a previsão diária e apresenta os dois modelos.
2. **Bibliotecas e carregamento:** lê `pm25_diário.csv`, valida datas e completa a frequência diária.
3. **Qualidade dos dados:** resume valores ausentes e preserva os dias sem alvo.
4. **Exploração:** mostra distribuição, série temporal e correlações.
5. **Engenharia e separação:** cria 26 atributos, mantém `mp25` na escala original e reserva o teste cronológico final.
6. **Modelos e métricas:** documenta `log(mp25)` no treino da Regressão Linear e `exp` nas previsões; define também a busca do HistGradientBoosting.
7. **Validação cronológica:** compara os dois modelos em cinco janelas de 90 dias.
8. **Teste final:** compara previsões no período reservado e conta valores negativos.
9. **Interpretabilidade:** mostra coeficientes em log e suas variações percentuais associadas.
10. **Diagnóstico e conclusão:** plota previsões e resíduos e justifica a escolha da Regressão Linear com alvo log.
