# Projeto Gelato Mágico: Previsão de Vendas de Sorvete com Azure ML

## 🎯 Objetivo

Este projeto foi desenvolvido como parte do curso da DIO e tem como objetivo criar uma solução de Machine Learning para a sorveteria fictícia "Gelato Mágico". O desafio é prever a quantidade de sorvetes vendidos com base na temperatura do dia, otimizando a produção e evitando desperdícios ou perda de vendas.

Para isso, foram utilizadas as ferramentas do **Azure Machine Learning** para treinar, gerenciar e implantar um modelo de regressão preditiva.

## ✅ Objetivos Técnicos Cumpridos

- **Treinamento de Modelo:** Um modelo de regressão linear foi treinado para prever as vendas de sorvete com base na temperatura.
- **Gerenciamento com MLflow:** O MLflow foi integrado para rastrear experimentos, registrar métricas (como RMSE e R²) e versionar o modelo.
- **Implementação em Nuvem:** O modelo treinado foi registrado e preparado para ser implantado como um endpoint em tempo real no Azure.
- **Reprodutibilidade:** O processo foi documentado e estruturado em um notebook (`.ipynb`), garantindo que o treinamento e a avaliação possam ser reproduzidos.

## 🛠️ Tecnologias Utilizadas

- **Nuvem:** Microsoft Azure (Azure Machine Learning Studio)
- **Linguagem:** Python (em um ambiente Jupyter Notebook)
- **Bibliotecas Principais:**
  - `scikit-learn`: Para treinar o modelo de regressão.
  - `pandas`: Para manipulação e análise dos dados.
  - `mlflow`: Para gerenciamento do ciclo de vida do Machine Learning (MLOps).

## 📂 Estrutura do Repositório

```
/
├── inputs/
│   └── sorvetes.csv         # Dados de vendas e temperatura
├── Sorvetes.ipynb           # Notebook com todo o processo de ML
└── README.md                # Descrição do projeto
```

## 📈 Processo de Desenvolvimento

O projeto foi dividido nas seguintes etapas, executadas dentro do ambiente do Azure Machine Learning:

### 1. Configuração do Ambiente no Azure
O primeiro passo foi configurar um **Workspace** no Azure Machine Learning para centralizar todos os recursos do projeto. Em seguida, uma **Instância de Computação** foi provisionada para atuar como nosso ambiente de desenvolvimento, fornecendo um ambiente Jupyter totalmente gerenciado e pronto para uso.

### 2. Análise e Preparação dos Dados
Os dados, localizados no arquivo `inputs/sorvetes.csv`, foram carregados no notebook. Uma análise exploratória inicial confirmou uma forte correlação positiva entre a temperatura e as vendas, validando a escolha de um modelo de regressão linear como um bom ponto de partida.

### 3. Treinamento e Rastreamento com MLflow
O notebook `Sorvetes.ipynb` contém todo o código para o treinamento do modelo. Utilizando a integração nativa do **MLflow** no Azure ML, cada execução do treinamento (um "experimento") foi rastreada, registrando automaticamente:
- **Métricas:** O Erro Quadrático Médio (RMSE) e o Coeficiente de Determinação (R²) para avaliar a performance.
- **Artefatos:** O objeto do modelo treinado foi salvo, permitindo seu versionamento e reutilização.

### 4. Registro do Modelo
Após avaliar os resultados do treinamento, o modelo foi oficialmente registrado no **Registro de Modelos** do Azure ML. Este passo transforma o modelo em um artefato gerenciado, versionado e pronto para a implantação, desacoplando-o do código de treinamento.

### 5. Implantação (Deploy)
Com o modelo devidamente registrado, o passo final foi a sua implantação. Foi criado um **endpoint online gerenciado**, que expõe o modelo como uma API. Isso permite que sistemas externos possam fazer previsões em tempo real, enviando um valor de temperatura e recebendo como resposta a quantidade de vendas de sorvete estimada.

## 💡 Insights e Aprendizados

- **O Poder do MLOps:** Ferramentas como o MLflow são cruciais para a organização e reprodutibilidade em projetos de ML. Elas criam um histórico claro de cada experimento, facilitando a comparação de resultados e a colaboração entre equipes.
- **Facilidade da Nuvem:** O Azure ML abstrai grande parte da complexidade de infraestrutura. A capacidade de provisionar um ambiente completo, treinar, registrar e implantar um modelo em uma única plataforma acelera drasticamente o ciclo de desenvolvimento.
- **Impacto no Negócio:** Mesmo um modelo simples como este pode gerar um impacto financeiro real para a "Gelato Mágico". A capacidade de prever a demanda ajuda a otimizar o estoque, reduzir custos com desperdício e garantir que os clientes sempre encontrem seus produtos.

## 🚀 Possibilidades Futuras

- **Modelos Mais Complexos:** Testar algoritmos mais avançados (como Gradient Boosting ou Random Forest) para verificar se é possível obter uma precisão ainda maior no modelo.
- **Adicionar Novas Features:** Enriquecer o dataset com outras variáveis que podem influenciar as vendas, como dia da semana, feriados, eventos locais ou condições climáticas (chuvoso, ensolarado).
- **Criação de um Pipeline:** Automatizar todo o fluxo de trabalho (do carregamento dos dados ao deploy) utilizando os **Pipelines do Azure ML**. Isso permitiria o retreinamento automático do modelo à medida que novos dados de vendas fossem coletados.