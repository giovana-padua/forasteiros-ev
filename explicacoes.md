# Explicações do notebook: previsão diária de MP2,5

## Objetivo e situação

O desafio define a Parte A como predição temporal diária de MP2,5 e pede exploração dos dados, separação de treino e validação, ajuste de modelo e avaliação por R², RMSE e MAPE ([README do desafio](https://github.com/oukawa/desafio-ev/blob/main/README.md)). O notebook cobre esses passos. A Parte B, de reconstrução das medições horárias faltantes, não está implementada aqui: o arquivo horário é carregado e seus nulos são contados, mas não são imputados/reconstruídos.

A avaliação final usa uma **Regressão Linear ajustada em log(MP2,5)**, escolhida entre três formas de prever com o mesmo estimador: sem restrição, com previsões limitadas a zero, e com transformação logarítmica do alvo. O HistGradientBoosting continua sendo um comparador e teve RMSE médio CV menor que todas as versões lineares.

## Resultado da comparação e avaliação final

As três variantes foram avaliadas nos mesmos cinco folds cronológicos e no mesmo teste final. A escolha foi feita pelo RMSE médio nos folds, sem usar o teste para selecionar o método.

| Variante linear | RMSE médio CV | MAE médio CV | MAPE médio CV | RMSE no teste | MAE no teste | MAPE no teste | Previsões negativas no teste |
|---|---:|---:|---:|---:|---:|---:|---:|
| Sem restrição | 6,356 | 4,763 | 30,75% | 4,185 | 3,380 | 30,81% | 8 |
| Limite mínimo zero | 6,356 | 4,763 | 30,75% | 4,004 | 3,271 | 28,46% | 0 |
| Alvo em log | **6,344** | **4,553** | **26,02%** | **3,702** | **2,811** | **20,54%** | **0** |

A versão em log teve o menor RMSE médio CV, por margem pequena sobre o corte em zero (0,012 µg/m³), e também menor MAE e MAPE médios. Na validação obteve R² médio **0,654**; no teste final, R² **0,677**. No teste, R² foi 0,587 sem restrição e 0,622 com corte em zero. Como a escolha veio dos folds, os números do teste são uma checagem independente, não o critério usado para escolher.

O desenvolvimento tem 1.101 alvos observados em 1.168 dias; o teste tem 196 alvos em 207 dias. O RMSE da versão em log variou entre folds (desvio-padrão 2,873); o fold 5 foi o mais difícil, com RMSE 10,730. O HistGradientBoosting teve RMSE médio CV **5,982**, ainda melhor que a versão linear selecionada.

A versão sem restrição produziu oito previsões negativas no teste. O corte a zero resolveu essa restrição física; a transformação `log` com inversão `exp` também garantiu previsões positivas e teve melhores métricas nesta comparação. Como os valores observados de MP2,5 são todos positivos neste conjunto, `log(y)` é definido para todos eles.


## Decisões principais

- Os 78 valores ausentes do alvo não são preenchidos. Esses dias continuam no calendário, mas não entram no ajuste ou nas métricas.
- Valores meteorológicos faltantes são imputados pela mediana dentro do pipeline, ajustada somente no trecho de treino de cada fold.
- A separação é cronológica. O teste final corresponde aos 15% dias mais recentes; a validação usa janelas expansivas de 90 dias.
- Ângulos e calendários cíclicos são codificados com seno e cosseno, para que valores como 359° e 1° fiquem próximos.
- Chuva recebe `log1p`, reduzindo a influência de valores muito grandes. A Regressão Linear usa imputação e padronização no mesmo pipeline. Também comparamos alvo linear bruto, corte das previsões em zero e `log(MP2,5)` com inversão por `exp`; a variante log foi selecionada pelo menor RMSE médio CV.
- Para estimar o valor de hoje, foram incluídos lags de MP2,5 e médias/desvio móveis calculados com `shift(1)`, portanto usando apenas dias anteriores.
- Nenhuma célula grava CSV. Tabelas e figuras ficam nas saídas do notebook; arquivos CSV existentes na pasta não são apagados.

## Explicação célula a célula

### Contexto, carga e qualidade dos dados

- **Célula 0 — Markdown:** título do trabalho e indicação de que o alvo é a concentração diária de MP2,5.
- **Célula 1 — Markdown:** abre a seção de bibliotecas e carregamento.
- **Célula 2 — Código:** importa bibliotecas, carrega o CSV diário obrigatório e o horário opcional, e mostra dimensões e primeiras linhas.
- **Célula 3 — Markdown:** abre a seção de qualidade e valores ausentes.
- **Célula 4 — Código:** copia e tipa os dados diários, remove datas inválidas, interrompe diante de datas duplicadas e quantifica nulos e perda potencial com `dropna`.
- **Célula 5 — Código:** se o CSV horário existir, conta os valores ausentes por coluna. É inspeção da Parte B, não reconstrução dos dados faltantes.
- **Célula 6 — Markdown:** abre a seção de regularização do calendário.
- **Célula 7 — Markdown:** explica por que uma posição no `TimeSeriesSplit` deve corresponder a um dia corrido.
- **Célula 8 — Código:** reindexa o conjunto diário para todos os dias entre início e fim, preservando dias sem alvo e verificando o intervalo diário.

### Exploração e atributos da primeira configuração

- **Célula 9 — Markdown:** abre a análise exploratória.
- **Célula 10 — Markdown:** avisa que os gráficos ignoram nulos somente quando necessário.
- **Célula 11 — Código:** plota a distribuição de MP2,5 em histograma com densidade.
- **Célula 12 — Código:** plota um boxplot do alvo para visualizar dispersão e valores extremos.
- **Célula 13 — Código:** calcula correlações de Pearson por pares disponíveis, desenha o mapa de calor e ordena correlações com MP2,5.
- **Célula 14 — Código:** desenha a série temporal diária do alvo para inspecionar tendência e mudanças entre períodos.
- **Célula 15 — Markdown:** abre a engenharia de atributos da primeira configuração.
- **Célula 16 — Markdown:** explica a representação cíclica de vento e calendário.
- **Célula 17 — Código:** cria atributos de seno/cosseno para direção do vento e calendários semanal/anual, inclui tendência temporal e monta `X` e `y`. Nesta configuração ainda não há lags do alvo.

### Separação temporal, validação e modelos iniciais

- **Célula 18 — Markdown:** abre a separação cronológica entre desenvolvimento e teste final.
- **Célula 19 — Markdown:** justifica reservar os 15% dias mais recentes para teste e usar os primeiros 85% para seleção.
- **Célula 20 — Código:** faz a divisão pelo calendário antes de filtrar alvos ausentes e imprime os intervalos e contagens.
- **Célula 21 — Markdown:** abre a configuração de validação temporal.
- **Célula 22 — Markdown:** descreve cinco folds expansivos, cada um com 90 dias de validação.
- **Célula 23 — Código:** configura `TimeSeriesSplit` com cinco folds e blocos de 90 dias.
- **Célula 24 — Código:** visualiza no tempo quais datas entram em treino e validação em cada fold.
- **Célula 25 — Markdown:** abre a seção de modelos e métricas.
- **Célula 26 — Código:** importa pipelines, imputação, escala, modelos e métricas; define o cálculo de R², RMSE, MAE e MAPE, ignorando alvos nulos e zeros no MAPE.
- **Célula 27 — Código:** define o baseline `DummyRegressor` que prevê a média do treino; serve de referência simples.
- **Célula 28 — Markdown:** identifica a subseção Ridge.
- **Célula 29 — Código:** cria pipeline Ridge com imputação, padronização e `alpha=1` para a comparação inicial.
- **Célula 30 — Markdown:** identifica a subseção Lasso.
- **Célula 31 — Código:** cria pipeline Lasso com imputação, padronização e regularização `alpha=1`.
- **Célula 32 — Markdown:** identifica a subseção Random Forest.
- **Célula 33 — Código:** configura Random Forest com 400 árvores e limites para tamanho mínimo das folhas e atributos por divisão.
- **Célula 34 — Código:** cria uma função que clona os pipelines para começar cada fold com um estimador novo.
- **Célula 35 — Markdown:** abre o treinamento e a avaliação por fold.
- **Célula 36 — Markdown:** explica que apenas os alvos conhecidos ajustam e pontuam os modelos, mas os dias nulos continuam contando no calendário.
- **Célula 37 — Código:** percorre os folds, filtra alvos conhecidos, ajusta baseline, Regressão Linear, Ridge, Lasso e Random Forest, calcula métricas e guarda resultados por período.
- **Célula 38 — Markdown:** abre a comparação da média e estabilidade.
- **Célula 39 — Markdown:** explica que RMSE menor é melhor e desvio-padrão menor entre folds representa maior estabilidade.
- **Célula 40 — Código:** resume métricas por modelo, plota RMSE por fold para a comparação inicial e seleciona a Regressão Linear pelo menor RMSE médio dessa primeira configuração.

### Avaliação inicial, resíduos e resultados

- **Célula 41 — Markdown:** abre a avaliação no período reservado.
- **Célula 42 — Markdown:** registra que o teste não deve participar da escolha e que o ajuste usa apenas desenvolvimento.
- **Célula 43 — Código:** ajusta a Regressão Linear selecionada na configuração inicial e calcula métricas nos 15% finais. Esses resultados usam os atributos antigos, sem os lags da seção 16.
- **Célula 44 — Markdown:** abre a visualização de previsões e erros da avaliação inicial.
- **Célula 45 — Código:** monta uma tabela real versus previsto e plota série real/prevista e distribuição dos resíduos da configuração inicial.
- **Célula 46 — Markdown:** abre a investigação de mudança de distribuição.
- **Célula 47 — Markdown:** explica que a distribuição de MP2,5 será comparada entre desenvolvimento e teste.
- **Célula 48 — Código:** mostra estatísticas do alvo por período e plota a média móvel de 30 dias com o início do teste marcado.
- **Célula 49 — Markdown:** título da seção de resultados.
- **Célula 50 — Markdown:** informa que os resultados ficam no notebook e que nenhuma célula grava CSV.
- **Célula 51 — Markdown:** contextualiza os resultados da configuração inicial e distingue esses números da avaliação final com atributos transformados.

### Atributos transformados, ajuste e avaliação final

- **Célula 52 — Markdown:** apresenta a avaliação reformulada para estimar o valor do dia atual. Declara a hipótese walk-forward: meteorologia do dia e MP2,5 dos dias anteriores estão disponíveis.
- **Célula 53 — Código:** cria 26 atributos para a nova análise: meteorologia, chuva em `log1p`, direções e ciclos em seno/cosseno, tendência, lags 1/2/3/7/14/30 e estatísticas móveis de MP2,5 deslocadas em um dia. Divide novamente pelo calendário em desenvolvimento e teste.
- **Célula 54 — Código:** compara e ajusta hiperparâmetros cronologicamente para Regressão Linear, Ridge, Lasso, ElasticNet, Huber, Random Forest, GradientBoosting e HistGradientBoosting. Compara configurações pela média de RMSE nos folds e também calcula a referência “hoje igual a ontem”. HistGradientBoosting vence a busca CV, mas a avaliação final abaixo é da Regressão Linear por solicitação.
- **Célula 55 — Markdown:** apresenta a comparação de três variantes da Regressão Linear e informa que a escolha é feita na validação cronológica, não no teste.
- **Célula 56 — Código:** compara em cada fold e no teste a Regressão Linear bruta, a versão com corte em zero e a versão com alvo em log. Seleciona pela média de RMSE dos folds, ajusta a versão escolhida e desenha seis diagnósticos só dela: série real/prevista, previsto versus real, resíduos por data, histograma dos resíduos, RMSE por fold e resíduos versus previsto. Não grava arquivos.
- **Célula 57 — Markdown:** registra os resultados comparativos e finais, explica que o HistGradientBoosting ainda venceu em RMSE CV e ressalta a pequena diferença entre log e corte, além da hipótese walk-forward.

## O que funcionou e o que ficou limitado

**Funcionou:** calendário diário regular, separação temporal, preservação dos dias sem alvo, imputação dentro dos pipelines, ciclos sazonais/angulares e atributos históricos sem usar o MP2,5 do próprio dia. A variante linear em log eliminou previsões negativas e superou as duas outras variantes lineares no RMSE médio CV, MAE e MAPE.

**Ficou limitado:** o desempenho varia por período, a vantagem de RMSE CV do alvo em log sobre o corte é pequena e o HistGradientBoosting tem melhor RMSE CV. Além disso, a validação/teste walk-forward depende da disponibilidade do MP2,5 do dia anterior e da meteorologia observada do dia. As previsões negativas aparecem apenas na variante linear sem restrição, não na implementação final em log.

**Escopo:** a Parte A está avaliada. A Parte B continua pendente no notebook: é necessário reconstruir os nulos horários e avaliar a reconstrução, não apenas contar os nulos.
