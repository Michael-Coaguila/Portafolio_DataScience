# Analisis de Preferencias Musicales — Springfield vs Shelbyville

> **Analisis exploratorio del comportamiento de usuarios en una plataforma de streaming musical, comparando habitos de escucha entre dos ciudades y evaluando tres hipotesis sobre patrones de actividad.**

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

**Objetivo:** Comparar el comportamiento de los usuarios de una plataforma de streaming musical en dos ciudades (Springfield y Shelbyville) para validar tres hipotesis sobre preferencias y patrones de escucha.

**Contexto:** La plataforma busca entender si las diferencias geograficas impactan el consumo musical, para personalizar recomendaciones y estrategias de marketing por region.

---

## Problema de Negocio

| Aspecto | Detalle |
|---------|---------|
| **Cliente** | Plataforma de streaming musical |
| **Problema** | Desconocimiento de diferencias de consumo entre ciudades |
| **Objetivo** | Validar 3 hipotesis sobre comportamiento musical por ciudad |
| **Impacto** | Personalizar recomendaciones y campanas de marketing regionales |

---

## Datos

| Propiedad | Valor |
|-----------|-------|
| **Fuente** | Plataforma de streaming musical |
| **Archivo** | `music_project_en.csv` |
| **Registros** | ~65,000 reproducciones |
| **Columnas** | ciudad, dia, hora, artista, genero, pista |

---

## Metodologia

```
1. Descripcion de los Datos
   |-- Inspeccion inicial, tipos, valores faltantes
   |
2. Preprocesamiento
   |-- Limpieza de columnas, valores ausentes, duplicados
   |-- Correccion de inconsistencias en generos musicales
   |
3. Prueba de Hipotesis
   |-- H1: Actividad por dia de la semana y ciudad
   |-- H2: Preferencias de genero por hora y ciudad
   |-- H3: Genero dominante por ciudad
```

---

## Hallazgos Clave

- **Hipotesis 1 (Confirmada):** Los patrones de actividad difieren entre ciudades — Springfield tiene picos los lunes y viernes, Shelbyville es mas constante entre semana
- **Hipotesis 2 (Parcialmente confirmada):** Las preferencias por hora varian ligeramente, pero las diferencias entre ciudades no son tan marcadas como se esperaba
- **Hipotesis 3 (No confirmada):** No hay un genero unico dominante distinto por ciudad — el pop lidera en ambas

---

## Conclusiones

Aunque existen diferencias en patrones de actividad horaria entre Springfield y Shelbyville, las preferencias de genero son mas similares de lo esperado. El pop domina en ambas ciudades. Las estrategias de contenido pueden ser compartidas, pero los horarios de promocion deben ajustarse por ciudad.

---

## Stack Tecnologico

| Categoria | Tecnologias |
|-----------|-------------|
| **Lenguaje** | Python 3.x |
| **Datos** | Pandas |

---

## Como Ejecutar

```bash
git clone https://github.com/Michael-Coaguila/Portafolio_DataScience.git
cd Portafolio_DataScience/01-music-streaming-analysis
pip install -r requirements.txt
jupyter notebook music_streaming_analysis.ipynb
```

---

## Estructura del Proyecto

```
01-music-streaming-analysis/
|-- README.md
|-- music_streaming_analysis.ipynb
|-- requirements.txt
|-- data/
|   |-- raw/
|   |   |-- music_project_en.csv
|   |-- README.md
|-- reports/
|   |-- figures/
```

---

<p align="center">
  <a href="../README.md">Volver al Portafolio</a>
</p>
