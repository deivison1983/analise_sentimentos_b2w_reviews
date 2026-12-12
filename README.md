# Análise de Sentimentos em Avaliações de Produtos — B2W

## Visão geral

Este notebook explora técnicas de análise de sentimentos e tem como objetivo estudar e comparar diferentes abordagens computacionais para análise de sentimentos em textos escritos em português brasileiro.

A partir de avaliações reais de consumidores, o notebook explora a classificação de opiniões como positivas ou negativas, percorrendo desde métodos baseados em léxico até técnicas tradicionais de *Machine Learning* e representações semânticas obtidas com modelos pré-treinados de linguagem.

O trabalho foi desenvolvido como prática acadêmica na especialização em Inteligência Artificial e Machine Learning, com foco no entendimento dos conceitos e na implementação de protótipos em Python.

## Dados utilizados

Foi utilizado o conjunto **B2W-Reviews01**, disponibilizado no dataset [Brazilian Portuguese Sentiment Analysis Datasets (Kaggle)](https://www.kaggle.com/datasets/fredericods/ptbr-sentiment-analysis-datasets). O corpus contém avaliações de produtos realizadas por consumidores.

A variável de avaliação (*rating*, de 1 a 5 estrelas) foi convertida em rótulos de sentimento:
- **Positivo:** avaliações de 4 e 5 estrelas;
- **Negativo:** avaliações de 1 e 2 estrelas;

Após essa preparação, foram consideradas 116.058 avaliações: 80.300 positivas e 35.758 negativas.

## Abordagens estudadas

### 1. Análise baseada em léxico

Estudo de uma estratégia orientada por regras, na qual palavras e modificadores linguísticos contribuem para uma pontuação de polaridade. Foi utilizada a biblioteca **LeIA**, adaptada ao português e inspirada no VADER.

O experimento considera a pontuação *compound* para determinar a polaridade e permite observar limitações típicas de métodos lexicais, como dependência da cobertura do dicionário e dificuldade em interpretar contexto, ironia e construções linguísticas complexas.

**Resultado observado:** acurácia de **82,66%** no conjunto avaliado.

### 2. Machine Learning tradicional

Formulação da análise de sentimentos como um problema de classificação supervisionada. O texto é convertido em representações numéricas e utilizado no treinamento de diferentes classificadores.

Foram exploradas representações **Bag-of-Words (BoW)**, **TF-IDF** e **N-Grams**, combinadas com algoritmos como Regressão Logística, Naive Bayes e Linear SVC entre outros.

A avaliação utilizou validação cruzada estratificada em 9 folds, preservando o fold 10 como conjunto *holdout*, separado para a avaliação final. Essa estratégia permite comparar a estabilidade dos modelos e estimar seu desempenho em dados não utilizados no treinamento.

**Resultado de destaque:** o modelo **TF-IDF + LinearSVC** obteve **95,54% de acurácia** no holdout, com **F1-macro de 0,95**.

### 3. Embeddings de sentenças e classificadores

Exploração de representações densas de texto (*sentence embeddings*) geradas pelo modelo pré-treinado **paraphrase-multilingual-MiniLM-L12-v2**, da família Sentence Transformers. Os vetores de 384 dimensões são utilizados como entrada para classificadores supervisionados.

Foram comparados Regressão Logística e LinearSVC, também com validação cruzada em 9 folds. Nessa etapa, o **MiniLM + LinearSVC** alcançou F1-macro médio de **0,9196** na validação cruzada. Na avaliação holdout, obteve **92,91% de acurácia** e **F1-macro de 0,9195**.

## Principais conceitos e competências trabalhados

- Fundamentos de Processamento de Linguagem Natural (PLN) e análise de sentimentos.
- Abordagens lexicais e classificação baseada em regras.
- Aprendizado supervisionado aplicado à classificação de textos.
- Representação textual com Bag-of-Words, TF-IDF, N-Grams e embeddings.
- Comparação de Regressão Logística, Naive Bayes e SVC.
- Construção de pipelines de pré-processamento e classificação.
- Validação cruzada, conjunto holdout e prevenção de sobreposição entre treino e validação.
- Avaliação por acurácia, precisão, *recall*, F1-score, F1-macro e matriz de confusão.
- Análise comparativa de representações esparsas e embeddings semânticos.

## Tecnologias e bibliotecas

**Python**, **Pandas**, **NumPy**, **Matplotlib**, **Seaborn**, **Scikit-learn**, **LeIA** e **Sentence Transformers**.

## Contexto e aprendizado

Este notebook reúne experimentos para compreender as diferenças entre abordagens lexicais, métodos tradicionais de aprendizado de máquina e classificadores apoiados por embeddings de modelos pré-treinados. Mais do que apresentar um único classificador, o trabalho evidencia o processo de preparação dos dados, escolha de representações, avaliação experimental e comparação crítica de alternativas para um problema real de PLN em português brasileiro.

## Autor

Deivison Morais. Visite o meu portfólio de projetos [aqui.](https://deivison1983.github.io/portfolio_projetos/)

Pós-Graduação em Inteligência Artificial e Aprendizado de Máquina - PUC Minas

Professor Orientador: Humberto Mossri

### Contatos

<div>
  <a href = "https://www.linkedin.com/in/deivisonmorais/"><img src = "https://img.shields.io/badge/-deivisonmorais-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"></a>
  <a href = "mailto:deivison1983@gmail.com"><img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white"></a>
</div>

