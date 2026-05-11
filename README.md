# Demand Forecasting with Time Series

Projeto de Ciência de Dados para previsão de demanda utilizando séries temporais.

## Objetivo do projeto

O objetivo deste projeto é analisar uma série temporal de demanda diária e construir modelos simples de previsão para comparar seus resultados.

Este projeto faz parte da minha evolução prática em Ciência de Dados, avançando de problemas de classificação e regressão para análise temporal e forecasting.

## Tipo de problema

Este é um problema de **séries temporais**, pois o objetivo é prever valores futuros com base em dados históricos organizados por data.

## Tecnologias utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Etapas do projeto

- Criação de um dataset temporal com demanda diária
- Salvamento e carregamento dos dados
- Análise da demanda ao longo do tempo
- Identificação de tendência de crescimento
- Análise de sazonalidade semanal
- Criação de médias móveis
- Separação entre treino e teste respeitando a ordem temporal
- Criação de modelo baseline com média móvel de 7 dias
- Treinamento de modelo Random Forest Regressor
- Avaliação com MAE, RMSE e MAPE
- Comparação final entre os modelos
- Salvamento dos resultados em CSV e PNG

## Análise temporal

A série apresentou:

- tendência de crescimento ao longo do tempo
- oscilações recorrentes de curto prazo
- padrão de sazonalidade semanal
- maior demanda média no meio da semana
- menor demanda média no fim de semana

## Modelos utilizados

Foram comparados dois modelos:

- Baseline com média móvel de 7 dias
- Random Forest Regressor

## Resultados

| Modelo | MAE | RMSE | MAPE (%) |
|---|---:|---:|---:|
| Baseline - Média Móvel 7 dias | 13.05 | 15.99 | 5.62 |
| Random Forest Regressor | 14.35 | 17.32 | 6.11 |

## Interpretação dos resultados

O modelo baseline baseado em média móvel de 7 dias apresentou o melhor desempenho neste dataset inicial.

Esse resultado mostra que modelos simples podem ser bastante eficientes em problemas de séries temporais, principalmente quando a série possui padrões claros de tendência e sazonalidade.

O Random Forest conseguiu capturar parte do padrão semanal da demanda, mas teve mais dificuldade para acompanhar a tendência crescente e alguns picos da série.

Esse resultado reforça uma prática importante em Ciência de Dados: sempre comparar modelos mais complexos com um baseline simples antes de escolher a solução final.

## Estrutura do projeto

```text
demand-forecasting-time-series/
│
├── data/
│   └── demand_data.csv
│
├── models/
│
├── notebooks/
│   └── 03_demand_forecasting_time_series.ipynb
│
├── outputs/
│   ├── comparacao_modelos.csv
│   └── comparacao_modelos.png
│
├── .gitignore
└── README.md