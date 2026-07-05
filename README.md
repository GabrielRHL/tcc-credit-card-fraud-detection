# Detecção de fraudes em transações de cartão de crédito: Uma análise experimental de algoritmos de Machine Learning para identificação de anomalias financeiras.

Trabalho de Conclusão de Curso (TCC) apresentado ao Instituto de Ciências Exatas e Informática (ICEI) da Pontifícia Universidade Católica de Minas Gerais (PUC Minas).

- Autor: Gabriel Rocha Lopes
- Orientador: Prof. Renato Moreira Hadad

# 📋 Sobre o projeto

A digitalização dos processos financeiros ampliou a ocorrência de fraudes online. Métodos tradicionais baseados em regras fixas geram altas taxas de falsos positivos, bloqueando clientes legítimos.

Este projeto aplica técnicas de Inteligência Artificial (IA) para identificar transações fraudulentas. O código compara o desempenho dos modelos Random Forest e XGBoost, focando no trade-off entre Precisão (preservar a experiência do cliente) e Sensibilidade (mitigar as perdas financeiras do banco).

# 🛠️ Tecnologias utilizadas

O experimento foi desenvolvido na linguagem Python através do Google Colab, utilizando as seguintes bibliotecas:

- **Pandas**: Manipulação e análise de dados.

- **Scikit-Learn**: Construção dos modelos preditivos (Random Forest) e métricas de avaliação.

- **XGBoost**: Implementação otimizada do algoritmo de gradient boosting.

- **Imbalanced-learn (SMOTE)**: Geração de dados sintéticos para tratar o extremo desbalanceamento da base de dados (onde apenas 0,17% eram fraudes).

- **Matplotlib / Seaborn**: Visualização de dados e matrizes de confusão.

# 📊 Resultados alcançados

Os modelos foram avaliados focando na detecção da classe 1 (fraudes). Ambos obtiveram F1-score (mostra se o algoritmo de ML está pendendo mais para a precisão ou sensibilidade) superior a 83%, demonstrando grande eficácia:

| Algoritmo | Precisão | Sensibilidade | F1-score | Acurácia global | 
| :--- | :---: | :---: | :---: | :---: | 
| **Random Forest** | **0.88** | 0.80 | **0.84** | 0.9995 | 
| **XGBoost** | 0.85 | **0.81** | 0.83 | 0.9994 |

**Conclusão obtida**: O Random Forest é ideal para focar na experiência do usuário (menor taxa de falsos positivos). O XGBoost é ideal para instituições com foco total em mitigação de risco financeiro (menor taxa de falsos negativos).

# 🗂️ Como executar este código

1. Devido ao tamanho do arquivo, o dataset não está neste repositório. Faça o download da base oficial [Credit Card Fraud Detection no Kaggle](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)
2. Salve o arquivo com o nome creditcard.csv na pasta /content/sample_data/ do seu Google Colab (ou altere o caminho da leitura no código).
3. Execute as células do notebook (.ipynb) sequencialmente.


**Este projeto tem fins estritamente acadêmicos.**
