# Duelo de Modelos: Titanic (Kaggle Challenge)

Este repositório contém a resolução do exercício final do **Módulo 41 - Duelo de Modelos**, focado em construir e otimizar um classificador robusto para a competição clássica do Titanic no Kaggle.

---

## 🎯 Objetivo

Superar o modelo de base (baseline) desenvolvido em aula através de engenharia de features avançada e uma estratégia robusta de otimização de hiperparâmetros, utilizando o algoritmo **XGBoost**.

---

## 🛠️ Pipeline de Desenvolvimento

### 1. Preparação dos Dados e Limpeza
* **Imputação Inteligente de Idade (`Age`):** Passageiros com idade ausente foram preenchidos com a **mediana da idade** do seu grupo específico de classe (`Pclass`) e título social (`Title`), evitando distorções causadas por médias globais.
* **Tratamento de Tarifas (`Fare`):** O único valor ausente na base de teste foi preenchido com a mediana da sua respectiva classe.
* **Porto de Embarque (`Embarked`):** Valores nulos no treino foram preenchidos com a moda do porto (`'S'`).

### 2. Engenharia de Features
* **Extração de Títulos (`Title`):** Extraímos os tratamentos dos nomes (ex: *Mr, Mrs, Miss, Master*). Meninos jovens foram identificados pelo título *Master*, um forte indicador de prioridade de evacuação. Títulos raros e nobres foram agrupados sob `'Rare'`.
* **Variáveis de Família:**
  * `FamilySize`: Soma de `SibSp` (irmãos/cônjuges) + `Parch` (pais/filhos) + 1.
  * `IsAlone`: Variável binária identificando passageiros que viajavam sozinhos (1) ou com parentes (0).
* **Cabine Conhecida (`Cabin_known`):** Variável binária indicando se o passageiro possuía ou não um número de cabine registrado.
* **Tarifa Logarítmica (`Fare_log`):** Aplicação de $\log(x + 1)$ para suavizar a distribuição de tarifas altamente assimétrica e reduzir o impacto de outliers.

### 3. Pré-processamento
* Codificação binária da coluna `Sex` (Mapeado de forma segura contra re-execuções múltiplas).
* Codificação One-Hot (Dummies) para as variáveis categóricas `Embarked` e `Title`.
* Alinhamento exato de colunas entre treino e teste para garantir dimensões idênticas.

### 4. Modelagem e Otimização Avançada
* **Validação Cruzada Estratificada (`StratifiedKFold` de 5 folds):** Utilizada para simular de forma realista a acurácia do modelo em dados não vistos, mantendo a proporção de sobreviventes em cada partição.
* **Otimização de Hiperparâmetros em 2 Estágios:**
  1. `RandomizedSearchCV` (200 iterações): Varredura ampla do espaço de parâmetros (regularizadores L1/L2, taxas de aprendizado, profundidade, subsampling).
  2. `GridSearchCV` (Ajuste Fino): Sintonia fina localizada nos parâmetros mais críticos (`max_depth`, `n_estimators`, `learning_rate`) mantendo os regularizadores fixos para evitar sobreajuste.

---

## 📈 Resultados Finais

* **Melhor Acurácia de Validação Cruzada (CV):** `84.96%`
* **Acurácia no Conjunto de Treino Completo:** `88.55%`
* **Diferença (Treino - CV):** `3.59%` (Modelo altamente generalista e resistente a *overfitting*)
* **Score Oficial no Kaggle (Test Set):** **`0.75837`** (Acurácia real)
