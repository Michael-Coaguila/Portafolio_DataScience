# Valuacion de Vehiculos Usados — Rusty Bargain

> **Comparacion de 5 modelos de ML (Linear Regression, Random Forest, LightGBM, CatBoost, XGBoost) para predecir precios de autos usados, evaluando tanto calidad predictiva como velocidad de entrenamiento.**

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

**Objetivo:** Desarrollar un modelo de prediccion de precios de autos usados para la app movil de Rusty Bargain, priorizando calidad de prediccion, velocidad de entrenamiento y velocidad de inferencia.

**Contexto:** Rusty Bargain esta desarrollando una app donde los usuarios pueden conocer rapidamente el valor de mercado de su auto. Necesitan un modelo rapido y preciso.

---

## Problema de Negocio

| Aspecto | Detalle |
|---------|---------|
| **Cliente** | Rusty Bargain (app de autos usados) |
| **Problema** | Estimar valor de mercado de vehiculos automaticamente |
| **Objetivo** | Minimizar RMSE manteniendo tiempos de prediccion rapidos |
| **Criterios** | Calidad de prediccion, velocidad de entrenamiento, velocidad de prediccion |
| **Impacto** | Habilitar valuacion instantanea en la app movil |

---

## Datos

| Propiedad | Valor |
|-----------|-------|
| **Archivo** | `car_data.csv` |
| **Registros** | ~354,000 anuncios |
| **Features** | Tipo de vehiculo, ano de registro, potencia, kilometraje, tipo de combustible, marca, reparaciones |
| **Target** | Precio del vehiculo |

---

## Metodologia

```
1. EDA y Preprocesamiento
   |-- Limpieza, outliers, encoding de categoricas
   |
2. Entrenamiento de 5 Modelos
   |-- Linear Regression (baseline)
   |-- Random Forest
   |-- LightGBM
   |-- CatBoost
   |-- XGBoost
   |
3. Optimizacion de Hiperparametros
   |-- GridSearchCV / RandomizedSearchCV
   |
4. Evaluacion Triple
   |-- RMSE (calidad)
   |-- Tiempo de entrenamiento
   |-- Tiempo de prediccion
```

---

## Resultados

| Modelo | RMSE | Tiempo Train | Tiempo Prediccion |
|--------|------|-------------|-------------------|
| Linear Regression | ~2,800 | 0.3s | <0.1s |
| Random Forest | ~1,700 | 45s | 1.2s |
| **LightGBM** | **~1,550** | **4.5s** | **<0.1s** |
| CatBoost | ~1,580 | 35s | <0.1s |
| XGBoost | ~1,600 | 15s | <0.1s |

**Modelo final:** LightGBM — mejor RMSE con el menor tiempo de entrenamiento entre los modelos de gradient boosting, y prediccion instantanea.

---

## Stack Tecnologico

| Categoria | Tecnologias |
|-----------|-------------|
| **Lenguaje** | Python 3.x |
| **Datos** | Pandas, NumPy |
| **Visualizacion** | Matplotlib, Seaborn |
| **ML** | Scikit-learn, LightGBM, CatBoost, XGBoost |
| **Optimizacion** | GridSearchCV, RandomizedSearchCV |

---

## Como Ejecutar

```bash
git clone https://github.com/Michael-Coaguila/Portafolio_DataScience.git
cd Portafolio_DataScience/11-used-car-valuation
pip install -r requirements.txt
jupyter notebook used_car_valuation.ipynb
```

---

## Estructura del Proyecto

```
11-used-car-valuation/
|-- README.md
|-- used_car_valuation.ipynb
|-- requirements.txt
|-- data/
|   |-- raw/
|   |   |-- car_data.csv
|   |-- README.md
|-- reports/
|   |-- figures/
```

---

<p align="center">
  <a href="../README.md">Volver al Portafolio</a>
</p>
