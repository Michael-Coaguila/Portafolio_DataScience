# Patrones en Ventas Globales de Videojuegos

> **Identificacion de patrones en ventas globales de videojuegos con perfilamiento de usuarios por region y pruebas de hipotesis estadisticas sobre calificaciones de plataformas y generos.**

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

**Objetivo:** Identificar patrones en ventas de videojuegos para planificar campanas publicitarias, considerando resenas de usuarios y expertos, generos, plataformas y datos historicos de ventas por region.

**Contexto:** La tienda online Ice vende videojuegos globalmente y necesita entender que hace exitoso a un juego para optimizar su estrategia comercial de cara al proximo ano.

---

## Problema de Negocio

| Aspecto | Detalle |
|---------|---------|
| **Cliente** | Tienda online Ice (venta global de videojuegos) |
| **Problema** | Necesidad de identificar productos con potencial de exito |
| **Objetivo** | Descubrir patrones de ventas por plataforma, genero y region |
| **Metrica** | Ventas globales, correlacion con scores de criticos/usuarios |
| **Impacto** | Optimizar seleccion de inventario y campanas publicitarias |

---

## Datos

| Propiedad | Valor |
|-----------|-------|
| **Fuente** | Datos historicos de ventas de videojuegos |
| **Archivo** | `games.csv` |
| **Periodo** | 1980 - 2016 |
| **Columnas** | Nombre, plataforma, ano, genero, ventas NA/EU/JP/global, scores critico/usuario, clasificacion ESRB |

---

## Metodologia

```
1. Exploracion y Preprocesamiento
   |-- Limpieza, tipos de datos, valores faltantes
   |
2. Analisis de Plataformas
   |-- Ciclos de vida, plataformas lideres actuales
   |
3. Perfilamiento por Region
   |-- Top plataformas y generos: NA, EU, JP
   |-- Impacto de clasificacion ESRB por region
   |
4. Pruebas de Hipotesis
   |-- H1: Calificaciones Xbox One vs PC (test de Levene + t-test)
   |-- H2: Calificaciones Action vs Sports (test de Levene + t-test)
```

---

## Hallazgos Clave

- Las plataformas tienen **ciclos de vida de 5-7 anos** antes de ser reemplazadas
- **PS4 y Xbox One** son las plataformas con mayor potencial en el periodo analizado
- Las preferencias varian drasticamente entre regiones: **Action domina en NA/EU**, mientras que **Role-Playing domina en JP**
- Los scores de criticos tienen **mayor correlacion con ventas** que los scores de usuarios

---

## Resultados de Hipotesis

| Hipotesis | Resultado | p-value |
|-----------|-----------|---------|
| Las calificaciones de usuarios de Xbox One y PC son iguales | **No se rechaza** H0 | > 0.05 |
| Las calificaciones de Action y Sports son iguales | **Se rechaza** H0 | < 0.05 |

---

## Stack Tecnologico

| Categoria | Tecnologias |
|-----------|-------------|
| **Lenguaje** | Python 3.x |
| **Datos** | Pandas |
| **Visualizacion** | Matplotlib, Seaborn |
| **Estadistica** | SciPy (t-test, Levene) |

---

## Como Ejecutar

```bash
git clone https://github.com/Michael-Coaguila/Portafolio_DataScience.git
cd Portafolio_DataScience/04-video-game-sales
pip install -r requirements.txt
jupyter notebook video_game_sales_analysis.ipynb
```

---

## Estructura del Proyecto

```
04-video-game-sales/
|-- README.md
|-- video_game_sales_analysis.ipynb
|-- requirements.txt
|-- data/
|   |-- raw/
|   |   |-- games.csv
|   |-- README.md
|-- reports/
|   |-- figures/
```

---

<p align="center">
  <a href="../README.md">Volver al Portafolio</a>
</p>
