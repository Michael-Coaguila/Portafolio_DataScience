# Analisis de Riesgo de Incumplimiento Crediticio

> **Informe para la division de prestamos de un banco que analiza como el estado civil y el numero de hijos impactan el pago de prestamos, alimentando un sistema de credit scoring.**

---

## Tabla de Contenidos
- [Descripcion General](#descripcion-general)
- [Problema de Negocio](#problema-de-negocio)
- [Datos](#datos)
- [Metodologia](#metodologia)
- [Hallazgos Clave](#hallazgos-clave)
- [Conclusiones](#conclusiones)
- [Stack Tecnologico](#stack-tecnologico)
- [Como Ejecutar](#como-ejecutar)
- [Estructura del Proyecto](#estructura-del-proyecto)

---

## Descripcion General

**Objetivo:** Determinar si el estado civil y el numero de hijos de un cliente influyen en la probabilidad de incumplimiento de pago de un prestamo.

**Contexto:** El banco necesita este analisis para mejorar su sistema de credit scoring y tomar decisiones mas informadas al evaluar solicitudes de prestamo.

---

## Problema de Negocio

| Aspecto | Detalle |
|---------|---------|
| **Cliente** | Division de prestamos de un banco |
| **Problema** | Necesidad de identificar factores de riesgo de incumplimiento |
| **Objetivo** | Evaluar el impacto del estado civil y numero de hijos en el default |
| **Impacto** | Mejorar el credit scoring para reducir prestamos riesgosos |

---

## Datos

| Propiedad | Valor |
|-----------|-------|
| **Fuente** | Registros internos del banco |
| **Archivo** | `credit_scoring_eng.csv` |
| **Registros** | ~21,500 clientes |
| **Columnas** | Ingresos, estado civil, hijos, educacion, proposito del prestamo, deuda |

---

## Metodologia

```
1. Exploracion Inicial
   |-- Inspeccion de datos, tipos, valores faltantes
   |
2. Preprocesamiento
   |-- Tratamiento de valores ausentes y anomalos
   |-- Categorizacion de ingresos y propositos de prestamo
   |-- Manejo de duplicados
   |
3. Analisis
   |-- Tasa de incumplimiento por estado civil
   |-- Tasa de incumplimiento por numero de hijos
   |-- Tasa de incumplimiento por proposito del prestamo
   |-- Tasa de incumplimiento por nivel de ingreso
```

---

## Hallazgos Clave

- **Estado civil:** Los clientes solteros y en union libre presentan tasas de incumplimiento mas altas (~9%) que los casados y viudos (~6-7%)
- **Hijos:** Los clientes con 1-2 hijos tienen ligeramente mayor riesgo de incumplimiento que los que no tienen hijos
- **Proposito del prestamo:** Los prestamos para automoviles y educacion tienen las tasas de incumplimiento mas altas
- **Ingresos:** No hay una correlacion lineal directa entre nivel de ingreso e incumplimiento

---

## Conclusiones

El estado civil y el proposito del prestamo son los factores mas relevantes para predecir el riesgo de incumplimiento. Se recomienda al banco ponderar estos factores en su sistema de credit scoring, aplicando evaluaciones mas rigurosas a clientes solteros que solicitan prestamos para automoviles o educacion.

---

## Stack Tecnologico

| Categoria | Tecnologias |
|-----------|-------------|
| **Lenguaje** | Python 3.x |
| **Datos** | Pandas, NumPy |

---

## Como Ejecutar

```bash
git clone https://github.com/Michael-Coaguila/Portafolio_DataScience.git
cd Portafolio_DataScience/02-credit-risk-analysis
pip install -r requirements.txt
jupyter notebook credit_risk_analysis.ipynb
```

---

## Estructura del Proyecto

```
02-credit-risk-analysis/
|-- README.md
|-- credit_risk_analysis.ipynb
|-- requirements.txt
|-- data/
|   |-- raw/
|   |   |-- credit_scoring_eng.csv
|   |-- README.md
|-- reports/
|   |-- figures/
```

---

<p align="center">
  <a href="../README.md">Volver al Portafolio</a>
</p>
