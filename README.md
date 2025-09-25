# Análise de Estresse Estudantil com PySpark e Machine Learning

Autor: Jean Souza Santiago  

Instituição: Instituto Infnet - Pós-Graduação MIT em Engenharia de Dados

## Sumário

- [1. Visão Geral do Projeto](#1-visão-geral-do-projeto)
- [2. Fonte de Dados](#2-fonte-de-dados)
- [3. Infraestrutura e Tecnologias Utilizadas](#3-infraestrutura-e-tecnologias-utilizadas)
- [4. Análise Exploratória de Dados (EDA)](#4-análise-exploratória-de-dados-eda)
- [5. Modelo de Machine Learning: Previsão de Nível de Estresse](#5-modelo-de-machine-learning-previsão-de-nível-de-estresse)
  - [5.1. Desempenho do Modelo](#51-desempenho-do-modelo)
  - [5.2. Análise de Importância das Features](#52-análise-de-importância-das-features)
- [6. Conclusões](#6-conclusões)
- [7. Como Executar o Projeto](#7-como-executar-o-projeto)

## 1. Visão Geral do Projeto
Este projeto tem como objetivo analisar os fatores associados ao estresse em estudantes a partir de um conjunto de dados que engloba informações acadêmicas, psicológicas e sociais. Utilizando o ecossistema de Big Data com Apache Spark (PySpark), o trabalho se divide em duas frentes principais:

Análise Exploratória de Dados (EDA): Investigar e quantificar as correlações entre diversas variáveis e os níveis de estresse reportados pelos estudantes.

Machine Learning: Desenvolver e avaliar um modelo de classificação capaz de prever o nível de estresse de um estudante com base em seus atributos.

O projeto evolui de uma análise inicial realizada com Hadoop/Hive, aplicando agora o poder do processamento em memória do Spark para análises mais aprofundadas e construção de modelos preditivos.

## 2. Fonte de Dados
O dataset utilizado foi obtido na plataforma Kaggle, intitulado 

Student Stress Monitoring Datasets. Ele é uma compilação de outros dois datasets que reúnem informações sobre fatores ambientais, fisiológicos e psicossociais de aproximadamente 1.100 estudantes. O arquivo principal para esta análise foi o 




StressLevelDataset.csv.

## 3. Infraestrutura e Tecnologias Utilizadas
Para garantir a reprodutibilidade e escalabilidade do projeto, as seguintes tecnologias foram empregadas:

Apache Spark (PySpark): Engine de processamento distribuído para a manipulação e agregação dos dados em larga escala.

PySpark MLlib: Biblioteca de Machine Learning do Spark, utilizada para o treinamento e avaliação do modelo de classificação.

Pandas: Utilizado para a manipulação final e visualização da análise de importância das features do modelo.

Docker & Docker Compose: Utilizados para criar um ambiente de desenvolvimento conteinerizado e reprodutível, contendo o Jupyter Notebook e o PySpark.

Jupyter Notebook: Interface interativa para desenvolvimento do código, análises e documentação.

## 4. Análise Exploratória de Dados (EDA)
A análise exploratória buscou responder a perguntas-chave sobre os dados, validando hipóteses e descobrindo padrões.

Principais Achados:
Distribuição dos Níveis de Estresse: A amostra de estudantes mostrou-se bem distribuída entre os três níveis, sem desbalanceamento severo de classes:

Nível 0 (Baixo): 373 estudantes

Nível 1 (Médio): 358 estudantes

Nível 2 (Alto): 369 estudantes

Impacto no Desempenho Acadêmico e Sono: Foi observada uma forte correlação negativa entre o estresse e indicadores de bem-estar:

Desempenho Acadêmico: A média de performance cai drasticamente com o aumento do estresse (Nível 0: 4.14, Nível 1: 2.49, Nível 2: 1.66). A correlação numérica direta é de -0.7209.

Qualidade do Sono: Padrão similar ocorre com a qualidade do sono, cujas médias também diminuem (Nível 0: 4.12, Nível 1: 2.53, Nível 2: 1.30). A correlação é de -0.7491, a mais forte entre as variáveis analisadas.

Saúde Mental:

Estudantes com histórico de problemas de saúde mental (mental_health_history=1) apresentam níveis médios de ansiedade (15.0) e depressão (17.38) muito superiores aos de estudantes sem histórico (7.24 e 7.86, respectivamente).

A autoestima (self_esteem) possui uma forte correlação negativa com a depressão (-0.6996).

## 5. Modelo de Machine Learning: Previsão de Nível de Estresse
Foi desenvolvido um modelo para classificar o nível de estresse (stress_level) de um estudante em uma das três categorias (0, 1 ou 2).

Algoritmo: Random Forest Classifier (Classificador de Floresta Aleatória). Foi escolhido por sua robustez, capacidade de lidar com interações complexas entre as features e por não exigir a normalização dos dados de entrada.

Preparação: Os dados foram divididos em 80% para treinamento (915 registros) e 20% para teste (185 registros).

### 5.1. Desempenho do Modelo
O modelo foi avaliado com as métricas de Acurácia e F1-Score na base de teste (dados não vistos durante o treinamento).

Métricas na Base de Teste:

Acurácia: 85.41%

F1-Score (ponderado): 85.36%

O desempenho na base de treinamento foi de 97.27%, o que indica um certo grau de overfitting, mas o resultado na base de teste ainda demonstra um modelo com alta capacidade de generalização e utilidade prática.

### 5.2. Análise de Importância das Features
A análise das variáveis mais influentes para as previsões do modelo revelou os seguintes fatores como os mais importantes:

| Rank | Feature (Variável)          | Importância |
|------|-----------------------------|-------------|
| 1    | social_support             | 0.1650     |
| 2    | headache                   | 0.1271     |
| 3    | blood_pressure             | 0.1058     |
| 4    | teacher_student_relationship | 0.0722     |
| 5    | basic_needs                | 0.0675     |

Fonte: `jean_santiago_machine_learning_pyspark.ipynb`

Este resultado sugere que o apoio social percebido pelo estudante é o fator mais decisivo para prever seu nível de estresse, seguido por indicadores de saúde física (headache, blood_pressure) e fatores do ambiente acadêmico e de necessidades básicas.

## 6. Conclusões
O projeto demonstrou com sucesso a aplicação de PySpark para realizar uma análise de dados aprofundada e construir um modelo de machine learning eficaz.

As conclusões reforçam que o estresse estudantil é um fenômeno multifatorial, com forte impacto no desempenho acadêmico e na qualidade do sono. O modelo preditivo alcançou uma acurácia de 


85.41%, provando ser uma ferramenta viável para identificar estudantes em potencial risco.

De forma mais impactante, a análise de feature importance revelou que fatores sociais e de bem-estar físico são os preditores mais fortes, fornecendo um direcionamento claro para possíveis intervenções institucionais focadas em fortalecer a rede de apoio social e monitorar a saúde dos estudantes.

## 7. Como Executar o Projeto

### Pré-requisitos
- Docker
- Docker Compose

### Passos para Execução

1. **Clone o repositório:**
   ```bash
   git clone [URL_REPOSITORIO_GITHUB]
   cd [NOME_DA_PASTA_DO_PROJETO]
   ```

2. **Estrutura de Pastas:**
   Certifique-se de que os arquivos CSV estejam dentro de uma pasta `data/` na raiz do projeto.

3. **Inicie o ambiente:**
   Execute o seguinte comando na raiz do projeto para iniciar o contêiner com Jupyter e PySpark:
   ```bash
   docker-compose up -d
   ```

4. **Acesse o Jupyter Notebook:**
   Abra seu navegador e acesse `http://localhost:8888`.

5. **Execute as análises:**
   Navegue até os arquivos `.ipynb` e execute as células para replicar as análises e o treinamento do modelo.