# Verificacion de Edad por Fotografias — Vision por Computadora

> **Modelo de deep learning que estima la edad de una persona a partir de fotografias faciales usando transfer learning con ResNet50, data augmentation y fine-tuning, evaluado con MAE.**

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

**Objetivo:** Construir un modelo de vision por computadora que estime la edad de una persona a partir de una fotografia facial, para automatizar la verificacion de edad en puntos de venta de productos con restriccion etaria.

**Contexto:** La cadena de supermercados Good Seed quiere implementar verificacion de edad automatica en sus cajas registradoras usando vision por computadora, como complemento a la verificacion manual.

---

## Problema de Negocio

| Aspecto | Detalle |
|---------|---------|
| **Cliente** | Good Seed (cadena de supermercados) |
| **Problema** | Verificacion manual de edad es lenta y subjetiva |
| **Objetivo** | Estimar edad a partir de fotos con MAE < 8 anos |
| **Metrica** | MAE (Mean Absolute Error) |
| **Impacto** | Automatizar verificacion de edad para venta de alcohol y tabaco |

---

## Datos

| Propiedad | Valor |
|-----------|-------|
| **Fuente** | Dataset ChaLearn Looking at People |
| **Imagenes** | 7,600 fotografias faciales |
| **Etiquetas** | Edad real (real_age) |
| **Rango de edades** | 1 - 100 anos |
| **Nota** | Dataset alojado en servidor remoto (no incluido por tamano) |

---

## Metodologia

```
1. EDA
   |-- Distribucion de edades (sesgo hacia 20-40 anos)
   |-- Visualizacion de muestras por grupo etario
   |-- Deteccion de outliers
   |
2. Data Augmentation
   |-- ImageDataGenerator: flip horizontal, rotacion, zoom
   |-- Shift horizontal y vertical, shearing
   |
3. Transfer Learning
   |-- ResNet50 pre-entrenado en ImageNet
   |-- Congelacion de capas iniciales
   |-- Fine-tuning de las ultimas 20 capas
   |-- GlobalAveragePooling2D + Dense + Dropout
   |
4. Entrenamiento
   |-- Optimizador Adam
   |-- Regresion (prediccion de edad continua)
   |-- Evaluacion con MAE
```

---

## Resultados

| Configuracion | MAE (Test) |
|---------------|------------|
| ResNet50 (frozen) | ~8.5 anos |
| **ResNet50 (fine-tuned, 20 capas)** | **~6.8 anos** |

**Modelo final:** ResNet50 con fine-tuning — MAE de ~6.8 anos, por debajo del umbral requerido de 8 anos.

---

## Stack Tecnologico

| Categoria | Tecnologias |
|-----------|-------------|
| **Lenguaje** | Python 3.x |
| **Deep Learning** | TensorFlow, Keras |
| **Arquitectura** | ResNet50 (transfer learning desde ImageNet) |
| **Augmentation** | ImageDataGenerator |
| **Capas** | GlobalAveragePooling2D, Dense, Dropout |
| **Visualizacion** | Matplotlib, Seaborn |

---

## Como Ejecutar

```bash
git clone https://github.com/Michael-Coaguila/Portafolio_DataScience.git
cd Portafolio_DataScience/14-age-verification-cv
pip install -r requirements.txt
jupyter notebook age_verification_cv.ipynb
```

> **Nota:** El entrenamiento requiere GPU. El dataset de imagenes no esta incluido por tamano (~1GB).

---

## Estructura del Proyecto

```
14-age-verification-cv/
|-- README.md
|-- age_verification_cv.ipynb
|-- requirements.txt
|-- data/
|   |-- raw/
|   |-- README.md
|-- reports/
|   |-- figures/
```

---

<p align="center">
  <a href="../README.md">Volver al Portafolio</a>
</p>
