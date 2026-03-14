# Prediccion de Fuga de Clientes — Beta Bank

> **Modelo predictivo para identificar clientes bancarios en riesgo de churn, abordando desbalance de clases con oversampling/undersampling y evaluando con F1 Score y AUC-ROC.**

---

## Tabla de Contenidos
- [Descripcion General](#descripcion-general)
- [Problema de Negocio](#problema-de-negocio)
- [Datos](#datos)
- [Metodologia](#metodologia)
- [Resultados](#resultados)
- [Stack Tecnologico](#stack-tecnologico)
- [Como Ejecutar](#como-ejecutar)
- [Estructura del Proyecto](#estructura-del-proyecto)

---

## Descripcion General

**Objetivo:** Construir un modelo que prediga si un cliente de Beta Bank abandonara el servicio proximamente, usando metricas que reflejen el desbalance de clases del problema.

**Contexto:** Beta Bank pierde clientes gradualmente. Es mas rentable retener clientes existentes que adquirir nuevos. Un modelo de prediccion permite al equipo de retencion actuar proactivamente.

---

## Problema de Negocio

| Aspecto | Detalle |
|---------|---------|
| **Cliente** | Beta Bank |
| **Problema** | Perdida gradual de clientes sin sistema de alerta |
| **Objetivo** | Predecir churn con F1 >= 0.59 |
| **Metricas** | F1 Score, AUC-ROC |
| **Impacto** | Habilitar campanas de retencion focalizadas |

---

## Datos

| Propiedad | Valor |
|-----------|-------|
| **Fuente** | Registros internos de Beta Bank |
| **Archivo** | `Churn.csv` |
| **Registros** | ~10,000 clientes |
| **Target** | Exited (1 = churn, 0 = no churn) |
| **Desbalance** | ~20% clase positiva (churn) |

---

## Metodologia

```
1. EDA y Preprocesamiento
   |-- Analisis de desbalance, features numericas y categoricas
   |
2. Modelo Base (sin balanceo)
   |-- Decision Tree, Random Forest, Logistic Regression
   |
3. Manejo de Desbalance
   |-- Upsampling de clase minoritaria
   |-- Downsampling de clase mayoritaria
   |-- Comparacion de rendimiento
   |
4. Evaluacion Final
   |-- F1 Score, AUC-ROC, Confusion Matrix
```

---

## Resultados

| Modelo | Estrategia | F1 Score | AUC-ROC |
|--------|-----------|----------|---------|
| Random Forest | Sin balanceo | 0.55 | 0.82 |
| Random Forest | **Upsampling** | **0.62** | **0.85** |
| Random Forest | Downsampling | 0.59 | 0.84 |
| Decision Tree | Upsampling | 0.56 | 0.78 |

**Modelo final:** Random Forest con upsampling — F1 Score de 0.62 superando el umbral requerido.

---

## Stack Tecnologico

| Categoria | Tecnologias |
|-----------|-------------|
| **Lenguaje** | Python 3.x |
| **Datos** | Pandas |
| **ML** | Scikit-learn (RandomForest, DecisionTree, LogisticRegression) |
| **Metricas** | F1 Score, AUC-ROC, Confusion Matrix |

---

## Como Ejecutar

```bash
git clone https://github.com/Michael-Coaguila/Portafolio_DataScience.git
cd Portafolio_DataScience/07-bank-churn-prediction
pip install -r requirements.txt
jupyter notebook bank_churn_prediction.ipynb
```

---

## Estructura del Proyecto

```
07-bank-churn-prediction/
|-- README.md
|-- bank_churn_prediction.ipynb
|-- requirements.txt
|-- data/
|   |-- raw/
|   |   |-- churn.csv
|   |-- README.md
|-- reports/
|   |-- figures/
```

---

<p align="center">
  <a href="../README.md">Volver al Portafolio</a>
</p>
