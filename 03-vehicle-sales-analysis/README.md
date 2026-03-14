# Que Factores Influyen en el Precio de un Vehiculo?

> **Analisis de miles de anuncios de vehiculos usados para identificar los factores clave que determinan el precio de venta, incluyendo tratamiento de outliers y analisis de duracion de publicacion.**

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

**Objetivo:** Determinar que factores influyen en el precio de un vehiculo usado en la plataforma de anuncios Crankshaft List.

**Contexto:** Como analista de la plataforma, se estudiaron datos recopilados durante varios anos para entender el mercado de vehiculos usados y ayudar a los vendedores a fijar precios competitivos.

---

## Problema de Negocio

| Aspecto | Detalle |
|---------|---------|
| **Cliente** | Crankshaft List (plataforma de anuncios de vehiculos) |
| **Problema** | Falta de informacion sobre factores de precio para orientar a vendedores |
| **Objetivo** | Identificar las variables mas influyentes en el precio de vehiculos |
| **Impacto** | Mejorar recomendaciones de precio y experiencia del usuario |

---

## Datos

| Propiedad | Valor |
|-----------|-------|
| **Fuente** | Plataforma Crankshaft List |
| **Archivo** | `vehicles_us.csv` |
| **Registros** | ~51,000 anuncios |
| **Columnas** | Precio, ano del modelo, kilometraje, condicion, tipo de vehiculo, color, transmision, entre otros |

---

## Metodologia

```
1. Exploracion y Limpieza de Datos
   |-- Valores faltantes, tipos de datos, enriquecimiento
   |
2. Tratamiento de Outliers
   |-- Identificacion y filtrado de valores anomalos en precio, kilometraje y ano
   |
3. Analisis de Duracion de Publicacion
   |-- Tiempo promedio de venta, distribucion de dias en plataforma
   |
4. Analisis de Factores de Precio
   |-- Precio vs ano, kilometraje, condicion, tipo de vehiculo
   |-- Comparacion de precios medios por categoria
```

---

## Hallazgos Clave

- **Ano del modelo** es el factor mas influyente — vehiculos mas nuevos se venden a precios significativamente mas altos
- **Kilometraje** tiene una relacion inversa clara con el precio
- **Tipo de vehiculo:** Los trucks y SUVs mantienen precios mas altos que sedans y hatchbacks
- **Duracion promedio** de publicacion: los vehiculos se venden en 30-60 dias tipicamente
- **Color** tiene un impacto minimo en el precio final

---

## Conclusiones

El ano del modelo, el kilometraje y el tipo de vehiculo son los tres factores mas determinantes del precio. La plataforma puede usar estos insights para generar estimaciones de precio automaticas y alertar a los vendedores cuando su precio esta fuera del rango de mercado.

---

## Stack Tecnologico

| Categoria | Tecnologias |
|-----------|-------------|
| **Lenguaje** | Python 3.x |
| **Datos** | Pandas |
| **Visualizacion** | Matplotlib |

---

## Como Ejecutar

```bash
git clone https://github.com/Michael-Coaguila/Portafolio_DataScience.git
cd Portafolio_DataScience/03-vehicle-sales-analysis
pip install -r requirements.txt
jupyter notebook vehicle_sales_analysis.ipynb
```

---

## Estructura del Proyecto

```
03-vehicle-sales-analysis/
|-- README.md
|-- vehicle_sales_analysis.ipynb
|-- requirements.txt
|-- data/
|   |-- raw/
|   |   |-- vehicles_us.csv
|   |-- README.md
|-- reports/
|   |-- figures/
```

---

<p align="center">
  <a href="../README.md">Volver al Portafolio</a>
</p>
