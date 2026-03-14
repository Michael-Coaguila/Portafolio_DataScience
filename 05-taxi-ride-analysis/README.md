# Analisis de Viajes en Taxi — Chicago (SQL + Python)

> **Analisis de datos de taxis de Chicago para Zuber (ride-sharing), explorando patrones de viaje, barrios populares y el impacto del clima en la demanda, combinando SQL y Python.**

---

## Tabla de Contenidos
- [Descripcion General](#descripcion-general)
- [Problema de Negocio](#problema-de-negocio)
- [Datos](#datos)
- [Metodologia](#metodologia)
- [Hallazgos Clave](#hallazgos-clave)
- [Resultados de Hipotesis](#resultados-de-hipotesis)
- [Stack Tecnologico](#stack-tecnologico)
- [Como Ejecutar](#como-ejecutar)
- [Estructura del Proyecto](#estructura-del-proyecto)

---

## Descripcion General

**Objetivo:** Entender los patrones de viaje en taxi de Chicago para Zuber, una nueva empresa de ride-sharing, analizando volumenes de viajes, barrios populares y el efecto del clima.

**Contexto:** Zuber necesita comprender el mercado de transporte de Chicago antes de su lanzamiento. Los datos fueron extraidos mediante consultas SQL y analizados en Python.

---

## Problema de Negocio

| Aspecto | Detalle |
|---------|---------|
| **Cliente** | Zuber (startup de ride-sharing) |
| **Problema** | Falta de inteligencia de mercado sobre transporte en Chicago |
| **Objetivo** | Identificar patrones de viaje, competidores principales y efecto del clima |
| **Impacto** | Informar la estrategia de lanzamiento y posicionamiento de mercado |

---

## Datos

| Propiedad | Valor |
|-----------|-------|
| **Fuente** | Base de datos de taxis de Chicago (extraido via SQL) |
| **Archivos** | `company_trips.csv`, `neighborhood_dropoffs.csv`, `weather_trips.csv` |
| **Periodo** | Noviembre 2017 |
| **Contenido** | Viajes por empresa, drop-offs por barrio, viajes con condiciones climaticas |

---

## Metodologia

```
1. Extraccion de Datos (SQL)
   |-- Consultas para volumenes por empresa, barrios y clima
   |
2. Analisis Exploratorio (Python)
   |-- Empresas con mas viajes (15-16 de noviembre)
   |-- Top 10 barrios por drop-offs
   |-- Distribucion de viajes por condiciones climaticas
   |
3. Prueba de Hipotesis
   |-- H0: La duracion de viajes los sabados lluviosos = sabados no lluviosos
   |-- Test estadistico con SciPy
```

---

## Hallazgos Clave

- **Flash Cab** y **Taxi Affiliation Services** dominan el mercado con el mayor numero de viajes
- **Loop** es el barrio con mayor cantidad de drop-offs, seguido por River North y Streeterville
- Las condiciones climaticas **si afectan** la duracion de los viajes significativamente
- En dias lluviosos, los viajes tienden a ser **mas largos** en promedio

---

## Resultados de Hipotesis

| Hipotesis | Resultado |
|-----------|-----------|
| La duracion promedio de viajes en sabados lluviosos es igual a sabados sin lluvia | **Se rechaza** H0 — la duracion difiere significativamente |

---

## Stack Tecnologico

| Categoria | Tecnologias |
|-----------|-------------|
| **Lenguaje** | Python 3.x, SQL |
| **Datos** | Pandas, NumPy |
| **Visualizacion** | Matplotlib, Seaborn |
| **Estadistica** | SciPy |

---

## Como Ejecutar

```bash
git clone https://github.com/Michael-Coaguila/Portafolio_DataScience.git
cd Portafolio_DataScience/05-taxi-ride-analysis
pip install -r requirements.txt
jupyter notebook taxi_ride_analysis.ipynb
```

---

## Estructura del Proyecto

```
05-taxi-ride-analysis/
|-- README.md
|-- taxi_ride_analysis.ipynb
|-- requirements.txt
|-- data/
|   |-- raw/
|   |   |-- company_trips.csv
|   |   |-- neighborhood_dropoffs.csv
|   |   |-- weather_trips.csv
|   |-- README.md
|-- reports/
|   |-- figures/
```

---

<p align="center">
  <a href="../README.md">Volver al Portafolio</a>
</p>
