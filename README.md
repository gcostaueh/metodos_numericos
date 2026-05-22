# Projeto Sprint 12 — Previsão de Preços de Carros Usados

## Descrição do Projeto

Este projeto foi desenvolvido durante a **Sprint 12** do Bootcamp de Ciência de Dados da TripleTen.

A empresa fictícia **Rusty Bargain**, especializada na venda de carros usados, deseja desenvolver um aplicativo capaz de estimar rapidamente o valor de mercado de veículos usados com base em informações técnicas e históricas.

O objetivo principal foi construir e comparar diferentes modelos de Machine Learning considerando:

* Qualidade das previsões
* Tempo de treinamento
* Velocidade de predição

---

## Objetivo

Desenvolver modelos de regressão capazes de prever o preço de carros usados utilizando métricas de desempenho e eficiência computacional.

A métrica principal utilizada foi:

* **RMSE (Root Mean Squared Error)**

---

## Dataset

O conjunto de dados contém informações sobre anúncios de carros usados, incluindo:

### Variáveis principais

* `VehicleType` — tipo de carroceria
* `RegistrationYear` — ano de registro
* `Gearbox` — tipo de transmissão
* `Power` — potência do veículo
* `Model` — modelo do carro
* `Mileage` — quilometragem
* `FuelType` — tipo de combustível
* `Brand` — marca
* `NotRepaired` — se o veículo já foi reparado

### Variável alvo

* `Price` — preço do veículo em euros

---

## Tecnologias Utilizadas

* Python
* Pandas
* NumPy
* Scikit-learn
* LightGBM
* Matplotlib
* Jupyter Notebook

---

## Etapas do Projeto

### 1. Preparação dos Dados

* Carregamento e inspeção inicial dos dados
* Tratamento de valores ausentes
* Conversão de variáveis categóricas
* Separação entre features e target
* Divisão dos dados em treino e validação

### 2. Treinamento dos Modelos

Foram treinados e comparados diferentes algoritmos de regressão:

* Regressão Linear
* Árvore de Decisão
* Random Forest
* LightGBM

Além da qualidade das previsões, também foram avaliados:

* Tempo de treinamento
* Tempo de predição

### 3. Avaliação

Os modelos foram comparados utilizando:

* RMSE
* Tempo de treinamento
* Velocidade de inferência

---

## Resultados

Durante os testes, os modelos baseados em árvores apresentaram desempenho significativamente superior à regressão linear.

O modelo **LightGBM** demonstrou excelente equilíbrio entre:

* Baixo RMSE
* Treinamento eficiente
* Predições rápidas

Isso o tornou a melhor alternativa para um cenário real de aplicação.

---

## Estrutura do Projeto

```bash
├── notebook.ipynb
├── descricao.txt
├── README.md
└── datasets/
    └── car_data.csv
```

---

## Aprendizados

Durante este projeto, foram praticados conceitos importantes de Machine Learning, como:

* Modelos de regressão
* Ajuste de hiperparâmetros
* Encoding de variáveis categóricas
* Comparação entre algoritmos
* Avaliação de performance
* Análise de custo computacional

---

## Conclusão

Este projeto permitiu comparar diferentes abordagens de Machine Learning para previsão de preços de veículos usados, considerando não apenas a qualidade das previsões, mas também a eficiência computacional dos modelos.

Os testes mostraram que algoritmos baseados em árvores, principalmente o **LightGBM**, entregaram resultados superiores em relação à regressão linear, apresentando melhor desempenho na métrica RMSE e tempos competitivos de treinamento e predição.

Além do desenvolvimento técnico, o projeto reforçou conhecimentos importantes sobre:

* Pré-processamento de dados
* Tratamento de variáveis categóricas
* Ajuste de hiperparâmetros
* Comparação entre modelos
* Avaliação de desempenho e custo computacional

A experiência também destacou a importância de equilibrar precisão e eficiência em aplicações reais de Machine Learning.