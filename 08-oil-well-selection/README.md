# Seleccion Optima de Pozos Petroliferos

> **Analisis de tres regiones geologicas para seleccionar la ubicacion optima de nuevos pozos petroliferos, usando regresion lineal y bootstrapping para maximizar ganancias y minimizar riesgo de perdidas.**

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

**Objetivo:** Determinar la region mas rentable para desarrollar 200 nuevos pozos petroliferos, maximizando la ganancia esperada y manteniendo el riesgo de perdidas por debajo del 2.5%.

**Contexto:** La empresa petrolera OilyGiant necesita decidir en cual de tres regiones geograficas invertir. Con un presupuesto de $100M para 200 pozos, la decision incorrecta puede resultar en perdidas millonarias.

---

## Problema de Negocio

| Aspecto | Detalle |
|---------|---------|
| **Cliente** | OilyGiant (empresa petrolera) |
| **Problema** | Seleccionar la region optima para desarrollo de pozos |
| **Objetivo** | Maximizar ganancia con riesgo de perdida < 2.5% |
| **Presupuesto** | $100M para 200 pozos |
| **Impacto** | Decision de inversion multimillonaria |

---

## Datos

| Propiedad | Valor |
|-----------|-------|
| **Archivos** | `geo_data_0.csv`, `geo_data_1.csv`, `geo_data_2.csv` |
| **Registros** | 100,000 puntos por region |
| **Features** | 3 caracteristicas geologicas sinteticas |
| **Target** | Volumen de reservas de petroleo (barriles) |

---

## Metodologia

```
1. Exploracion por Region
   |-- Distribucion de reservas, correlaciones entre features
   |
2. Modelado (Regresion Lineal por region)
   |-- Train/Test split, entrenamiento, RMSE por region
   |
3. Calculo de Ganancias
   |-- Seleccion de top 200 pozos por prediccion
   |-- Calculo de ganancia real vs presupuesto
   |
4. Analisis de Riesgo (Bootstrapping)
   |-- 1000 muestras bootstrap por region
   |-- Intervalos de confianza al 95%
   |-- Probabilidad de perdida por region
```

---

## Resultados

| Region | Ganancia Media (M$) | IC 95% (M$) | Riesgo de Perdida |
|--------|--------------------|-----------|--------------------|
| Region 0 | 4.15 | [-0.9, 9.2] | 6.0% |
| **Region 1** | **4.68** | **[1.2, 8.1]** | **1.0%** |
| Region 2 | 4.02 | [-1.3, 9.3] | 6.4% |

**Region seleccionada:** Region 1 — la unica con riesgo de perdida inferior al 2.5% y con la ganancia media mas alta.

---

## Stack Tecnologico

| Categoria | Tecnologias |
|-----------|-------------|
| **Lenguaje** | Python 3.x |
| **Datos** | Pandas, NumPy |
| **ML** | Scikit-learn (LinearRegression, RMSE) |
| **Riesgo** | Bootstrapping (1000 muestras), Intervalos de confianza |

---

## Como Ejecutar

```bash
git clone https://github.com/Michael-Coaguila/Portafolio_DataScience.git
cd Portafolio_DataScience/08-oil-well-selection
pip install -r requirements.txt
jupyter notebook oil_well_selection.ipynb
```

---

## Estructura del Proyecto

```
08-oil-well-selection/
|-- README.md
|-- oil_well_selection.ipynb
|-- requirements.txt
|-- data/
|   |-- raw/
|   |   |-- geo_data_0.csv
|   |   |-- geo_data_1.csv
|   |   |-- geo_data_2.csv
|   |-- README.md
|-- reports/
|   |-- figures/
```

---

<p align="center">
  <a href="../README.md">Volver al Portafolio</a>
</p>
