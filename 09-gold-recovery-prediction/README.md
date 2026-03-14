# Prediccion de Recuperacion de Oro — Zyfra

> **Modelo de ML para predecir la cantidad de oro recuperado durante el proceso de extraccion minera (flotacion y purificacion), utilizando una metrica personalizada sMAPE.**

---

## Tabla de Contenidos
- [Descripcion General](#descripcion-general)
- [Problema de Negocio](#problema-de-negocio)
- [Datos](#datos)
- [Metodologia](#metodologia)
- [Hallazgos Clave](#hallazgos-clave)
- [Resultados](#resultados)
- [Stack Tecnologico](#stack-tecnologico)
- [Como Ejecutar](#como-ejecutar)
- [Estructura del Proyecto](#estructura-del-proyecto)

---

## Descripcion General

**Objetivo:** Desarrollar un modelo que prediga la recuperacion de oro en dos etapas del proceso minero (rougher y final), permitiendo optimizar la produccion y reducir costos operativos.

**Contexto:** Zyfra desarrolla soluciones de eficiencia para la industria pesada. Este modelo optimiza el proceso de purificacion de oro prediciendo la recuperacion en cada etapa de flotacion.

---

## Problema de Negocio

| Aspecto | Detalle |
|---------|---------|
| **Cliente** | Zyfra (soluciones industriales) |
| **Problema** | Ineficiencias en el proceso de extraccion de oro |
| **Objetivo** | Predecir la tasa de recuperacion de oro en flotacion y purificacion |
| **Metrica** | sMAPE (symmetric Mean Absolute Percentage Error) |
| **Impacto** | Optimizar parametros de produccion para maximizar recuperacion |

---

## Datos

| Propiedad | Valor |
|-----------|-------|
| **Archivos** | `gold_recovery_train.csv`, `gold_recovery_test.csv`, `gold_recovery_full.csv` |
| **Registros** | ~16,000 (train), ~5,000 (test) |
| **Features** | Parametros de proceso (concentraciones de metales, caudales, temperaturas) |
| **Target** | Recuperacion de oro en etapa rougher y final |

---

## Metodologia

```
1. Verificacion de Formula de Recuperacion
   |-- Calculo manual vs columna existente (MAE)
   |
2. EDA
   |-- Concentraciones de metales por etapa (Au, Ag, Pb)
   |-- Distribucion de tamano de particulas (train vs test)
   |-- Concentraciones anomalas (valores cero)
   |
3. Modelado
   |-- Evaluacion con sMAPE personalizado
   |-- Multiples modelos probados
   |
4. Evaluacion Final
   |-- sMAPE en test set
   |-- Comparacion vs baseline constante
```

---

## Hallazgos Clave

- Las **concentraciones de Au** aumentan progresivamente entre las etapas de flotacion, purificacion y final
- Las **concentraciones de Ag y Pb** disminuyen en cada etapa sucesiva, indicando purificacion efectiva
- La distribucion de **tamano de particulas** es consistente entre train y test, validando la calidad del split
- Algunas etapas presentan **concentraciones totales iguales a cero**, indicando anomalias de proceso

---

## Resultados

| Modelo | sMAPE (CV) | sMAPE (CV tuned) | sMAPE (Test) |
|--------|-----------|------------------|--------------|
| Linear Regression | 15.65 | — | — |
| Decision Tree | 13.49 | — | — |
| **Random Forest** | 12.55 | **11.49** | **9.87** |
| Gradient Boosting | 12.36 | 11.09 | 10.27 |

**Modelo final:** Random Forest — sMAPE de 9.87 en test set, el mejor rendimiento entre los modelos evaluados.
**Hiperparametros optimizados:** `n_estimators=50`, `max_depth=5`, `min_samples_split=2`

---

## Stack Tecnologico

| Categoria | Tecnologias |
|-----------|-------------|
| **Lenguaje** | Python 3.x |
| **Datos** | Pandas, NumPy |
| **Visualizacion** | Matplotlib, Seaborn |
| **ML** | Scikit-learn |
| **Metrica** | sMAPE personalizado |

---

## Como Ejecutar

```bash
git clone https://github.com/Michael-Coaguila/Portafolio_DataScience.git
cd Portafolio_DataScience/09-gold-recovery-prediction
pip install -r requirements.txt
jupyter notebook gold_recovery_prediction.ipynb
```

---

## Estructura del Proyecto

```
09-gold-recovery-prediction/
|-- README.md
|-- gold_recovery_prediction.ipynb
|-- requirements.txt
|-- data/
|   |-- raw/
|   |   |-- gold_recovery_train.csv
|   |   |-- gold_recovery_test.csv
|   |   |-- gold_recovery_full.csv
|   |-- README.md
|-- reports/
|   |-- figures/
```

---

<p align="center">
  <a href="../README.md">Volver al Portafolio</a>
</p>
