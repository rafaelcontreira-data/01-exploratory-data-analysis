# 🔍 Análise Exploratória de Dados (EDA) — Inadimplência de Cartão de Crédito

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

## 📌 Sobre o projeto

Este projeto tem como objetivo realizar uma Análise Exploratória de Dados (*Exploratory Data Analysis — EDA*) utilizando uma base de informações de clientes de cartão de crédito.

A análise busca compreender as características dos clientes, investigar o comportamento das variáveis financeiras e demográficas e identificar possíveis problemas de qualidade nos dados.

O estudo faz parte de uma coleção de projetos práticos baseada no livro **Data Science Projects with Python**, de Stephen Klosterman.

Nesta primeira etapa, o foco está na compreensão, inspeção, limpeza e preparação dos dados. Antes de aplicar algoritmos de Machine Learning, é fundamental conhecer a estrutura do conjunto de dados, identificar inconsistências e investigar suas principais características.

## 🎯 Objetivos

- Compreender a estrutura e as características da base de dados.
- Avaliar a qualidade e a integridade das informações.
- Identificar registros duplicados e valores ausentes.
- Investigar distribuições e características das variáveis.
- Analisar informações financeiras e demográficas dos clientes.
- Identificar inconsistências em variáveis categóricas.
- Aplicar técnicas de transformação de dados.
- Preparar o conjunto de dados para análises e modelagens posteriores.

## 🗂️ Base de dados

O estudo utiliza o conjunto de dados **Default of Credit Card Clients**, que contém informações de clientes de cartão de crédito e seu histórico de pagamentos.

A base apresenta variáveis relacionadas a:

| Categoria | Informações |
|---|---|
| Identificação | Identificador dos clientes |
| Informações demográficas | Sexo, escolaridade e estado civil |
| Informações financeiras | Limite de crédito concedido |
| Histórico de pagamentos | Situação dos pagamentos anteriores |
| Valores das faturas | Valores das faturas mensais |
| Valores pagos | Pagamentos realizados pelos clientes |
| Variável resposta | Indicador de inadimplência no período seguinte |

**Fonte dos dados:** [UCI Machine Learning Repository — Default of Credit Card Clients](https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients)

> A base deve ser utilizada para fins educacionais e analíticos. Os dados representam um conjunto histórico e não devem ser interpretados como uma descrição do comportamento atual de clientes de instituições financeiras.

## ❓ Perguntas que orientam a análise

Durante a exploração, serão investigadas questões como:

### Estrutura e qualidade dos dados

- Quantos registros e atributos existem na base?
- Quais são os tipos de dados de cada variável?
- Existem registros duplicados?
- Existem valores ausentes ou inconsistentes?
- Existem categorias desconhecidas ou codificações inesperadas?

### Perfil dos clientes

- Como está distribuído o limite de crédito?
- Quais são as características demográficas dos clientes?
- Como estão distribuídos os níveis de escolaridade?
- Qual é a distribuição dos clientes por estado civil?

### Comportamento financeiro

- Como estão distribuídos os valores das faturas?
- Qual é o comportamento dos pagamentos realizados?
- Existem diferenças relevantes entre os limites de crédito?
- Quais padrões podem ser identificados no histórico de pagamentos?

### Preparação dos dados

- Quais variáveis precisam de transformação?
- Como tratar categorias desconhecidas?
- Quais variáveis categóricas precisam ser codificadas?
- Como preparar os dados para futuras análises preditivas?

## 🔬 Etapas do projeto

### 1. Carregamento e inspeção dos dados

- Importação das bibliotecas necessárias.
- Carregamento do conjunto de dados utilizando Pandas.
- Inspeção das primeiras e últimas linhas.
- Verificação das dimensões da base.
- Análise dos tipos de dados.
- Identificação das colunas disponíveis.

### 2. Verificação da integridade

- Identificação de registros duplicados.
- Verificação de identificadores únicos.
- Inspeção de valores zerados.
- Utilização de máscaras booleanas para filtragem.
- Investigação de possíveis inconsistências.

### 3. Tratamento de dados ausentes

- Identificação de valores ausentes.
- Análise da distribuição dos dados ausentes.
- Avaliação das possíveis estratégias de tratamento.
- Verificação da consistência após a limpeza.

### 4. Análise exploratória das variáveis

- Estatísticas descritivas.
- Distribuição de variáveis numéricas.
- Exploração das características demográficas.
- Investigação do limite de crédito.
- Análise das variáveis financeiras.
- Inspeção do histórico de pagamentos.

### 5. Tratamento de variáveis categóricas

- Identificação de categorias desconhecidas.
- Interpretação dos códigos categóricos.
- Avaliação da consistência das categorias.
- Aplicação de técnicas de codificação.

### 6. Transformação e preparação dos dados

- Seleção das variáveis relevantes.
- Aplicação de One-Hot Encoding.
- Transformação de atributos categóricos.
- Verificação da estrutura final do conjunto de dados.

## 📊 Visualizações planejadas

As visualizações serão utilizadas para compreender melhor a distribuição e o comportamento das variáveis.

| Visualização | Objetivo |
|---|---|
| Histogramas | Investigar a distribuição de variáveis numéricas. |
| Boxplots | Identificar dispersão e possíveis valores extremos. |
| Gráficos de barras | Analisar frequências de categorias. |
| Gráficos de dispersão | Investigar relações entre variáveis numéricas. |
| Matriz de correlação | Explorar relações lineares entre atributos numéricos. |

## 🛠️ Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| Python | Linguagem de programação principal. |
| Pandas | Manipulação e análise de dados. |
| NumPy | Operações numéricas. |
| Matplotlib | Construção de visualizações. |
| Jupyter Notebook | Desenvolvimento e documentação das análises. |

## 📁 Estrutura do repositório

```text
01-exploratory-data-analysis/
│
├── data/
│   ├── raw/
│   │   └── README.md
│   │
│   └── processed/
│       └── README.md
│
├── notebooks/
│   └── 01-exploratory-data-analysis.ipynb
│
├── images/
│   └── README.md
│
├── README.md
└── requirements.txt
```

### Organização das pastas

- `data/raw/`: armazenamento dos dados originais.
- `data/processed/`: armazenamento dos dados após as etapas de preparação.
- `notebooks/`: notebooks com análises e experimentos.
- `images/`: gráficos e imagens utilizados na documentação.
- `requirements.txt`: dependências necessárias para executar o projeto.

## ▶️ Como executar o projeto

### 1. Clone o repositório

```bash
git clone https://github.com/rafabuilds/01-exploratory-data-analysis.git
```

### 2. Acesse a pasta

```bash
cd 01-exploratory-data-analysis
```

### 3. Crie um ambiente virtual

```bash
python -m venv .venv
```

### 4. Ative o ambiente virtual

Windows:

```powershell
.venv\Scripts\activate
```

Linux/macOS:

```bash
source .venv/bin/activate
```

### 5. Instale as dependências

```bash
pip install -r requirements.txt
```

### 6. Execute o Jupyter Notebook

```bash
jupyter notebook
```

Abra o arquivo localizado em `notebooks/`.

## 📈 Resultados esperados

Ao concluir este projeto, espera-se:

- Compreender a estrutura e as características da base.
- Identificar problemas de qualidade dos dados.
- Documentar as principais características das variáveis.
- Investigar padrões financeiros e demográficos.
- Aplicar técnicas de limpeza e transformação.
- Produzir visualizações que apoiem a interpretação dos dados.
- Disponibilizar uma base preparada para as próximas etapas do estudo.

Os resultados efetivos, gráficos e descobertas serão documentados após a execução das análises.

## 📚 Referência bibliográfica

**KLOSTERMAN, Stephen.** *Data Science Projects with Python.*

Projeto desenvolvido como estudo prático inspirado nos conteúdos da primeira lição do livro e de seu material de apoio.

## 🔗 Próximas etapas da coleção

Este repositório faz parte de uma sequência de estudos sobre Ciência de Dados e Machine Learning.

| Etapa | Tema |
|---|---|
| 01 | Análise Exploratória e Preparação de Dados |
| 02 | Classificação e Avaliação de Modelos |
| 03 | Regressão Logística e Seleção de Atributos |
| 04 | Otimização e Regularização |
| 05 | Árvores de Decisão e Random Forest |
| 06 | Imputação de Dados e Impacto no Negócio |

---

<div align="center">

**Desenvolvido por Rafael Contreira**

[GitHub](https://github.com/rafabuilds) · [LinkedIn](https://www.linkedin.com/in/SEU-LINKEDIN/)

*Explorando dados, identificando padrões e construindo conhecimento.*

</div>
