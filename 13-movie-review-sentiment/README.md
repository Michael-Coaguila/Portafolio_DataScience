# Deteccion de Sentimiento en Resenas de Peliculas

> **Sistema de clasificacion automatica de resenas IMDB como positivas o negativas, implementando TF-IDF con modelos clasicos (Logistic Regression, SVM, Gradient Boosting) y fine-tuning de BERT para comparacion.**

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

**Objetivo:** Construir un sistema que clasifique automaticamente resenas de peliculas como positivas o negativas con F1 >= 0.85, comparando enfoques clasicos (TF-IDF + ML) con deep learning (BERT).

**Contexto:** La plataforma Film Junky necesita un sistema automatizado para filtrar y clasificar resenas, permitiendo a los usuarios ver rapidamente la recepcion general de una pelicula.

---

## Problema de Negocio

| Aspecto | Detalle |
|---------|---------|
| **Cliente** | Film Junky Union (comunidad cinematografica) |
| **Problema** | Clasificacion manual de resenas es inviable a escala |
| **Objetivo** | Detectar resenas negativas automaticamente con F1 >= 0.85 |
| **Metrica** | F1 Score |
| **Impacto** | Automatizar moderacion y mejorar experiencia de usuario |

---

## Datos

| Propiedad | Valor |
|-----------|-------|
| **Archivo** | `imdb_reviews.tsv` |
| **Registros** | ~50,000 resenas |
| **Formato** | Texto libre (resenas en ingles) |
| **Target** | Positiva (1) / Negativa (0) |
| **Balance** | Aproximadamente balanceado (50/50) |

---

## Metodologia

```
1. Preprocesamiento de Texto
   |-- Limpieza (HTML, caracteres especiales, minusculas)
   |-- Tokenizacion y lematizacion (NLTK/spaCy)
   |-- Remocion de stopwords
   |
2. Vectorizacion
   |-- TF-IDF (unigrams y bigrams)
   |
3. Modelos Clasicos
   |-- Logistic Regression
   |-- SVM (kernels linear, RBF, polynomial)
   |-- Gradient Boosting
   |
4. Deep Learning
   |-- BERT (fine-tuning con Hugging Face Transformers)
   |
5. Evaluacion y Comparacion
   |-- F1 Score, accuracy, clasificacion de nuevas resenas
```

---

## Resultados

| Modelo | F1 Score | Tiempo Train |
|--------|----------|-------------|
| Logistic Regression (TF-IDF) | 0.88 | ~10s |
| SVM Linear (TF-IDF) | 0.87 | ~30s |
| Gradient Boosting (TF-IDF) | 0.85 | ~120s |
| **BERT (fine-tuned)** | **0.90** | **~45min** |

**Logistic Regression** ofrece el mejor equilibrio rendimiento/velocidad para produccion. **BERT** logra el F1 mas alto pero requiere GPU y mucho mas tiempo de entrenamiento.

---

## Stack Tecnologico

| Categoria | Tecnologias |
|-----------|-------------|
| **Lenguaje** | Python 3.x |
| **NLP** | NLTK, spaCy |
| **Vectorizacion** | Scikit-learn (TF-IDF) |
| **ML Clasico** | Scikit-learn (LogisticRegression, SVC, GradientBoosting) |
| **Deep Learning** | Hugging Face Transformers, PyTorch (BERT) |
| **Visualizacion** | Matplotlib, Seaborn |

---

## Como Ejecutar

```bash
git clone https://github.com/Michael-Coaguila/Portafolio_DataScience.git
cd Portafolio_DataScience/13-movie-review-sentiment
pip install -r requirements.txt
jupyter notebook movie_review_sentiment.ipynb
```

> **Nota:** El entrenamiento de BERT requiere GPU. Los modelos clasicos funcionan en CPU sin problema.

---

## Estructura del Proyecto

```
13-movie-review-sentiment/
|-- README.md
|-- movie_review_sentiment.ipynb
|-- requirements.txt
|-- data/
|   |-- raw/
|   |   |-- imdb_reviews.tsv
|   |-- README.md
|-- reports/
|   |-- figures/
```

---

<p align="center">
  <a href="../README.md">Volver al Portafolio</a>
</p>
