# Pronostico de Demanda de Taxis — Sweet Lift Taxi

> **Pronostico de demanda horaria de taxis en aeropuertos usando descomposicion de series de tiempo, ingenieria de lag features y comparacion de modelos (Linear Regression, Decision Tree, XGBoost, LightGBM).**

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

**Objetivo:** Predecir el numero de pedidos de taxi en la proxima hora para que Sweet Lift Taxi pueda atraer mas conductores durante las horas pico en aeropuertos.

**Contexto:** Sweet Lift Taxi necesita gestionar la oferta de conductores anticipandose a la demanda. Un pronostico preciso permite posicionar conductores en aeropuertos antes de los picos de demanda.

---

## Problema de Negocio

| Aspecto | Detalle |
|---------|---------|
| **Cliente** | Sweet Lift Taxi (empresa de taxis) |
| **Problema** | Desfase entre oferta de conductores y demanda en aeropuertos |
| **Objetivo** | Predecir demanda horaria con RMSE < 48 pedidos |
| **Metrica** | RMSE en test set |
| **Impacto** | Optimizar asignacion de conductores y reducir tiempos de espera |

---

## Datos

| Propiedad | Valor |
|-----------|-------|
| **Archivo** | `taxi.csv` |
| **Registros** | ~26,000 (resampleados a horas) |
| **Periodo** | Marzo - Agosto 2018 |
| **Granularidad** | Pedidos por hora |
| **Target** | Numero de pedidos en la proxima hora |

---

## Metodologia

```
1. Resampleo y Exploracion
   |-- Conversion a serie de tiempo horaria
   |-- Visualizacion de tendencia y estacionalidad
   |
2. Descomposicion de Serie de Tiempo
   |-- seasonal_decompose (tendencia, estacionalidad, residuo)
   |
3. Feature Engineering
   |-- Lag features (1h, 2h, 3h, 6h, 12h, 24h)
   |-- Rolling mean y rolling std (6h, 24h)
   |-- Features de calendario (hora, dia de semana, mes)
   |
4. Modelado y Comparacion
   |-- Linear Regression, Decision Tree, XGBoost, LightGBM
   |-- TimeSeriesSplit para validacion cruzada
   |
5. Optimizacion
   |-- GridSearchCV con TimeSeriesSplit
```

---

## Resultados

| Modelo | RMSE (Test) |
|--------|-------------|
| Linear Regression | ~44 |
| Decision Tree | ~48 |
| XGBoost | ~43 |
| **LightGBM** | **~41** |

**Modelo final:** LightGBM — RMSE de ~41, bien por debajo del umbral de 48 pedidos.

---

## Stack Tecnologico

| Categoria | Tecnologias |
|-----------|-------------|
| **Lenguaje** | Python 3.x |
| **Datos** | Pandas, NumPy |
| **Visualizacion** | Matplotlib, Seaborn |
| **Series de Tiempo** | Statsmodels (seasonal_decompose) |
| **ML** | Scikit-learn, XGBoost, LightGBM |
| **Validacion** | TimeSeriesSplit |

---

## Como Ejecutar

```bash
git clone https://github.com/Michael-Coaguila/Portafolio_DataScience.git
cd Portafolio_DataScience/12-taxi-demand-forecasting
pip install -r requirements.txt
jupyter notebook taxi_demand_forecasting.ipynb
```

---

## Estructura del Proyecto

```
12-taxi-demand-forecasting/
|-- README.md
|-- taxi_demand_forecasting.ipynb
|-- requirements.txt
|-- data/
|   |-- raw/
|   |   |-- taxi.csv
|   |-- README.md
|-- reports/
|   |-- figures/
```

---

<p align="center">
  <a href="../README.md">Volver al Portafolio</a>
</p>
