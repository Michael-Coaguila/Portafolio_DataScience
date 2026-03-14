# Prediccion de Cancelacion de Clientes — Interconnect Telecom (Capstone)

> **Pipeline completo de ML para predecir churn en telecomunicaciones: integracion de 4 datasets, EDA, comparacion de 5 modelos y optimizacion de hiperparametros, alcanzando AUC-ROC de 0.98.**

---

## Tabla de Contenidos
- [Descripcion General](#descripcion-general)
- [Problema de Negocio](#problema-de-negocio)
- [Datos](#datos)
- [Metodologia](#metodologia)
- [Hallazgos Clave](#hallazgos-clave)
- [Resultados](#resultados)
- [Recomendaciones de Negocio](#recomendaciones-de-negocio)
- [Stack Tecnologico](#stack-tecnologico)
- [Lecciones Aprendidas](#lecciones-aprendidas)
- [Como Ejecutar](#como-ejecutar)
- [Estructura del Proyecto](#estructura-del-proyecto)

---

## Descripcion General

**Objetivo:** Desarrollar un modelo predictivo end-to-end que identifique clientes en riesgo de cancelar su servicio de telecomunicaciones, permitiendo al equipo de marketing lanzar campanas de retencion proactivas.

**Contexto:** Interconnect, un operador de telecomunicaciones, pierde clientes ante la competencia. Adquirir un cliente nuevo cuesta 5-7x mas que retener uno existente. Un modelo de prediccion de churn puede generar un impacto significativo en la rentabilidad.

---

## Problema de Negocio

| Aspecto | Detalle |
|---------|---------|
| **Cliente** | Interconnect (Operador de Telecomunicaciones) |
| **Problema** | Perdida de clientes sin sistema de alerta temprana |
| **Objetivo** | Predecir cancelacion con AUC-ROC >= 0.85 |
| **Metrica Principal** | AUC-ROC |
| **Metricas Secundarias** | Precision, Recall, F1 Score |
| **Impacto** | Habilitar campanas de retencion que reduzcan la tasa de cancelacion |

---

## Datos

| Propiedad | Valor |
|-----------|-------|
| **Fuentes** | 4 datasets internos |
| **Registros** | 7,043 clientes |
| **Periodo** | Desde febrero 2020 |
| **Target** | EndDate != "No" (cliente ha cancelado) |

| Archivo | Contenido |
|---------|-----------|
| `contract.csv` | Tipo de contrato, metodo de pago, cargos mensuales/totales |
| `personal.csv` | Genero, senior citizen, pareja, dependientes |
| `internet.csv` | Tipo de servicio, seguridad, backup, streaming |
| `phone.csv` | Lineas multiples |

---

## Metodologia

```
1. Integracion de Datos
   |-- Merge de 4 datasets via customerID (left joins)
   |-- Resolucion de discrepancias y registros faltantes
   |
2. Preprocesamiento
   |-- KNN Imputation para valores faltantes numericos
   |-- Imputacion categorica basada en logica de negocio
   |-- One-Hot Encoding de variables categoricas
   |-- StandardScaler (ajustado solo en train)
   |
3. EDA
   |-- Distribucion de cargos mensuales y totales
   |-- Analisis de tipos de contrato y servicios
   |-- Mapa de calor de datos faltantes
   |
4. Desarrollo de Modelos (5 algoritmos)
   |-- Logistic Regression (baseline)
   |-- Support Vector Machine (kernel lineal)
   |-- Random Forest
   |-- Gradient Boosting
   |-- XGBoost
   |
5. Optimizacion
   |-- Validacion cruzada (5-fold)
   |-- GridSearchCV para hiperparametros
   |
6. Evaluacion Final
   |-- AUC-ROC, Precision, Recall, F1 Score
```

---

## Hallazgos Clave

- Los **contratos mes a mes** tienen la tasa de cancelacion mas alta vs contratos anuales
- Los clientes de **fibra optica** cancelan mas que los de DSL, sugiriendo posibles problemas de calidad de servicio
- Los primeros **6 meses** son el periodo de mayor riesgo de cancelacion
- **Cargos mensuales altos** estan correlacionados con mayor probabilidad de churn

---

## Resultados

| Modelo | AUC-ROC | Precision | Recall | F1 Score |
|--------|---------|-----------|--------|----------|
| Logistic Regression | 0.9723 | 0.9429 | 0.9875 | 0.9646 |
| Support Vector Machine | 0.9776 | 0.9392 | 0.9846 | 0.9614 |
| Random Forest | 0.9741 | 0.9350 | 1.0000 | 0.9664 |
| **Gradient Boosting** | **0.9801** | **0.9583** | **0.9990** | **0.9783** |
| XGBoost | 0.9740 | 0.9597 | 0.9894 | 0.9743 |

**Modelo final:** Gradient Boosting Classifier  
**Hiperparametros optimizados:** learning_rate=0.1, max_depth=5, n_estimators=200  
**Validacion cruzada:** AUC-ROC promedio de 0.9740 (rango: 0.9643 - 0.9806)

---

## Recomendaciones de Negocio

1. **Desplegar el modelo** en produccion para generar scores de riesgo diarios por cliente
2. **Priorizar retencion** de clientes con contratos mes a mes y cargos altos en los primeros 6 meses
3. **Investigar calidad** del servicio de fibra optica — la tasa de churn superior sugiere problemas
4. **Monitorear y reentrenar** el modelo trimestralmente para mantener su efectividad
5. **Enriquecer datos** con interacciones de servicio al cliente y NPS para mejorar predicciones

---

## Stack Tecnologico

| Categoria | Tecnologias |
|-----------|-------------|
| **Lenguaje** | Python 3.x |
| **Datos** | Pandas, NumPy |
| **Visualizacion** | Matplotlib, Seaborn |
| **ML** | Scikit-learn, XGBoost |
| **Preprocesamiento** | KNNImputer, StandardScaler, One-Hot Encoding |
| **Optimizacion** | GridSearchCV, cross_val_score |
| **Metricas** | AUC-ROC, F1, Precision, Recall, Confusion Matrix |

---

## Lecciones Aprendidas

- **La integracion de datos es el reto real:** Merge de 4 datasets con granularidades diferentes requirio manejo cuidadoso de claves
- **KNN Imputation > mediana/media:** Preservo mejor las distribuciones originales de los datos
- **El escalado independiente es critico:** Escalar train y test juntos introduce data leakage
- **Feature engineering importa mas que el modelo:** La codificacion y las features derivadas mejoraron todos los modelos ~5%
- **Con mas tiempo:** Desplegaria el modelo como API REST, implementaria monitoreo de drift, y disenaria A/B tests para campanas de retencion

---

## Como Ejecutar

```bash
git clone https://github.com/Michael-Coaguila/Portafolio_DataScience.git
cd Portafolio_DataScience/15-telecom-churn-capstone
pip install -r requirements.txt
jupyter notebook telecom_churn_capstone.ipynb
```

---

## Estructura del Proyecto

```
15-telecom-churn-capstone/
|-- README.md
|-- telecom_churn_capstone.ipynb
|-- requirements.txt
|-- data/
|   |-- raw/
|   |   |-- contract.csv
|   |   |-- personal.csv
|   |   |-- internet.csv
|   |   |-- phone.csv
|   |-- README.md
|-- reports/
|   |-- figures/
```

---

<p align="center">
  <a href="../README.md">Volver al Portafolio</a>
</p>
