# Recomendacion de Planes de Telefonia — Megaline

> **Modelo de clasificacion que recomienda el plan telefonico optimo (Smart o Ultra) para cada suscriptor basado en su comportamiento de uso, alcanzando accuracy superior a 0.75.**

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

**Objetivo:** Desarrollar un modelo de clasificacion que recomiende el plan Smart o Ultra a cada suscriptor de Megaline basandose en su comportamiento mensual.

**Contexto:** Megaline quiere migrar a sus suscriptores de planes legacy hacia sus dos planes nuevos. Necesitan un modelo que analice el comportamiento y recomiende automaticamente el plan mas adecuado.

---

## Problema de Negocio

| Aspecto | Detalle |
|---------|---------|
| **Cliente** | Megaline (operador de telefonia movil) |
| **Problema** | Suscriptores en planes legacy que necesitan migracion |
| **Objetivo** | Clasificar usuarios en plan Smart o Ultra con accuracy >= 0.75 |
| **Metrica** | Accuracy |
| **Impacto** | Automatizar recomendaciones de plan para campanas de migracion |

---

## Datos

| Propiedad | Valor |
|-----------|-------|
| **Fuente** | Registros mensuales de suscriptores |
| **Archivo** | `users_behavior.csv` |
| **Registros** | 500 suscriptores |
| **Features** | Llamadas, minutos, mensajes, trafico de internet (MB) |
| **Target** | Plan (Smart=0, Ultra=1) |

---

## Metodologia

```
1. Exploracion de Datos
   |-- Analisis de distribuciones y balance de clases
   |
2. Division de Datos
   |-- Train/Validation/Test (60/20/20)
   |
3. Entrenamiento de Modelos
   |-- Decision Tree (variando max_depth)
   |-- Random Forest (variando n_estimators y max_depth)
   |-- Logistic Regression
   |
4. Optimizacion
   |-- GridSearchCV para hiperparametros
   |
5. Evaluacion
   |-- Accuracy en test set + sanity check vs DummyClassifier
```

---

## Resultados

| Modelo | Accuracy (Validacion) | Accuracy (Test) |
|--------|----------------------|-----------------|
| Decision Tree | 0.77 | 0.76 |
| **Random Forest** | **0.81** | **0.80** |
| Logistic Regression | 0.74 | 0.73 |

**Modelo final:** Random Forest — supera el umbral de 0.75 y es significativamente mejor que el baseline (DummyClassifier ~0.69).

---

## Stack Tecnologico

| Categoria | Tecnologias |
|-----------|-------------|
| **Lenguaje** | Python 3.x |
| **Datos** | Pandas, NumPy |
| **ML** | Scikit-learn (DecisionTree, RandomForest, LogisticRegression, GridSearchCV) |

---

## Como Ejecutar

```bash
git clone https://github.com/Michael-Coaguila/Portafolio_DataScience.git
cd Portafolio_DataScience/06-telecom-plan-recommendation
pip install -r requirements.txt
jupyter notebook telecom_plan_recommendation.ipynb
```

---

## Estructura del Proyecto

```
06-telecom-plan-recommendation/
|-- README.md
|-- telecom_plan_recommendation.ipynb
|-- requirements.txt
|-- data/
|   |-- raw/
|   |   |-- users_behavior.csv
|   |-- README.md
|-- reports/
|   |-- figures/
```

---

<p align="center">
  <a href="../README.md">Volver al Portafolio</a>
</p>
