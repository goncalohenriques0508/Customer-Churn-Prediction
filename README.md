# 📊 Customer Churn Prediction  

Projeto desenvolvido no âmbito da unidade curricular **Projeto Aplicado em Ciência de Dados I (2024/2025)**, com o objetivo de prever o abandono de clientes (churn) numa empresa de telecomunicações, tendo sido avaliado em **19 valores**.

A abordagem segue a metodologia **CRISP-DM**, cobrindo todas as fases desde a compreensão do problema até à avaliação final do modelo preditivo.

---

## 🎯 Problema de Negócio

No setor das telecomunicações, a retenção de clientes é crítica para a sustentabilidade da empresa.  

A taxa de churn impacta diretamente:
- Receita
- Crescimento sustentável
- Estratégias comerciais

O objetivo do projeto foi desenvolver um modelo capaz de identificar, com elevada precisão, os clientes com maior probabilidade de cancelar o serviço, permitindo a implementação de ações preventivas de retenção.

---

## 📂 Dataset

Dataset utilizado:

```
ISCTE_PACDI_2025_Customer-Churn.csv
```

Total de registos: **7043 clientes**

Variável alvo:
- `Churn` → Yes / No

Principais grupos de variáveis:
- Demográficas (Gender, SeniorCitizen)
- Relacionais (Partner, Dependents)
- Contratuais (Contract)
- Serviços (InternetService, OnlineSecurity, StreamingTV, etc.)
- Financeiras (MonthlyCharges, TotalCharges)
- Temporais (Tenure)

---

## 🧠 Metodologia – CRISP-DM

### 1️⃣ Business Understanding

Definição do problema e enquadramento estratégico:
- Identificar perfis vulneráveis a churn
- Apoiar estratégias de retenção
- Minimizar perda de receita

---

### 2️⃣ Data Understanding

Análise exploratória realizada em:

```
Churn Project.ipynb
```

Principais ações:
- Identificação e remoção de 27 registos duplicados
- Correção do tipo da variável `TotalCharges`
- Reinterpretação de variáveis categóricas
- Identificação de desbalanceamento da variável alvo
- Análise de correlações entre variáveis categóricas

---

### 3️⃣ Data Preparation

Etapas realizadas:

- Conversão de variáveis categóricas em variáveis dummy
- Normalização (Min-Max Scaling)
- Balanceamento de classes com SMOTE e SMOTE-ENN
- Redução de dimensionalidade com MCA (Multiple Correspondence Analysis)
- Seleção de variáveis com Random Forest

Variáveis finais consideradas mais relevantes:
- Tenure
- TotalCharges
- MonthlyCharges
- Contract
- Internet_vs_NoInternet
- FiberOptic_vs_DSL

---

### 4️⃣ Modeling

Modelos implementados:

- Random Forest
- Gradient Boosting (XGBoost)
- Support Vector Machine (SVM)
- Decision Tree

Divisão dos dados:
- 80% Treino
- 20% Teste

Implementação principal:

```
Churn Rate.Rmd
```

Análises estatísticas complementares:

```
qui-quadrado.Rmd
```

---

### 5️⃣ Evaluation

Melhor modelo identificado: **Support Vector Machine (SVM)**

Resultados principais:

- Accuracy: 77%
- Recall: 75%
- AUC: 83%
- F1-Score: 0.64

O modelo apresentou melhor equilíbrio entre capacidade de deteção de churn e estabilidade global.

---

## 🔎 Principais Perfis Identificados

Perfis com maior probabilidade de churn:

- Clientes com Internet por Fibra Ótica
- Contratos mensais (Month-to-Month)
- Tenure reduzido
- TotalCharges baixos

Perfis com menor probabilidade de churn:

- Clientes com DSL ou sem Internet
- Tenure elevado
- Contratos anuais ou de dois anos

---

## 📊 Estrutura do Repositório

```
README.md

ISCTE_PACDI_2025_Customer-Churn.csv

Churn Project.ipynb
Churn Rate.Rmd
qui-quadrado.Rmd

Pitch_PACD.pptx
Relatorio_Final.pdf
```

---

## 🛠 Tecnologias Utilizadas

- Python (Pandas, Scikit-learn)
- R / RStudio
- SMOTE / SMOTE-ENN
- MCA
- Random Forest
- XGBoost
- Support Vector Machine

---

## 📈 Aplicabilidade

O modelo desenvolvido pode apoiar:

- Estratégias de retenção de clientes
- Segmentação de clientes de risco
- Campanhas direcionadas
- Migração para contratos de maior duração
- Otimização da receita

---

## 📌 Conclusão

O projeto demonstra a aplicação estruturada da metodologia CRISP-DM na resolução de um problema empresarial real, evidenciando competências técnicas em análise exploratória, preparação de dados, modelação supervisionada e avaliação de desempenho.
