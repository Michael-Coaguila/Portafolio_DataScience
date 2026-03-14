<div align="center">

# Data Science Portfolio — Michael Coaguila

Data Scientist building end-to-end ML solutions across EDA, statistical analysis, machine learning, NLP, time series, and deep learning.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/michael-coaguila)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Michael-Coaguila)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:michael.coaguila.h@gmail.com)

*[Versión en Español](#portafolio-de-ciencia-de-datos)*

</div>

---

## About Me

Data Scientist with a background in machine learning, statistical analysis, and end-to-end ML pipelines. Passionate about solving real business problems through data — from exploratory analysis to production-ready models. Experienced across industries including finance, telecom, NLP, and computer vision.

---

## Tech Stack

**Languages & Core**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

**Data & Analysis**
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white)

**Visualization**
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square&logo=python&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=flat-square&logo=python&logoColor=white)

**Machine Learning**
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-189fdd?style=flat-square&logo=python&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-02A94C?style=flat-square&logo=python&logoColor=white)
![CatBoost](https://img.shields.io/badge/CatBoost-FFCC00?style=flat-square&logo=python&logoColor=black)

**Deep Learning & NLP**
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white)
![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![BERT](https://img.shields.io/badge/BERT-0052CC?style=flat-square&logo=python&logoColor=white)

---

## Projects

### Exploratory Data Analysis

| # | Project | Business Problem | Key Result |
|---|---------|-----------------|------------|
| 01 | [Music Streaming Analysis](01-music-streaming-analysis/) | Compare listening habits across 2 cities; test 3 hypotheses | H1 confirmed: Springfield peaks Mon/Fri, Shelbyville is steady |
| 02 | [Credit Risk Analysis](02-credit-risk-analysis/) | Identify factors driving loan default for credit scoring | Singles & purpose (car/education) → highest default rates (~9%) |
| 03 | [Vehicle Sales Analysis](03-vehicle-sales-analysis/) | Determine what makes used car prices go up or down | Year, mileage & vehicle type explain price variation |

### Statistical Analysis

| # | Project | Business Problem | Key Result |
|---|---------|-----------------|------------|
| 04 | [Video Game Sales](04-video-game-sales/) | Find patterns in global sales to plan ad campaigns | PS4/XOne dominate; Action leads NA/EU, RPG leads JP |
| 05 | [Taxi Ride Analysis](05-taxi-ride-analysis/) | Understand Chicago taxi market for a ride-sharing startup | Rain significantly increases ride duration (H0 rejected, p < 0.05) |

### Machine Learning — Classification

| # | Project | Business Problem | Key Result |
|---|---------|-----------------|------------|
| 06 | [Telecom Plan Recommendation](06-telecom-plan-recommendation/) | Recommend Smart vs Ultra plan based on usage behavior | **Accuracy: 80%** — Random Forest beats 0.75 threshold |
| 07 | [Bank Churn Prediction](07-bank-churn-prediction/) | Predict which customers will leave Beta Bank | **F1: 0.62 · AUC-ROC: 0.85** — RF with upsampling |

### Machine Learning — Regression & Optimization

| # | Project | Business Problem | Key Result |
|---|---------|-----------------|------------|
| 08 | [Oil Well Selection](08-oil-well-selection/) | Choose the best region to drill 200 new oil wells ($100M budget) | **Region 1: $4.68M profit · 1% loss risk** (below 2.5% threshold) |
| 09 | [Gold Recovery Prediction](09-gold-recovery-prediction/) | Predict gold recovery rate at each stage of mining | **sMAPE: 9.87** — Random Forest with custom metric |
| 10 | [Insurance ML Tasks](10-insurance-ml-tasks/) | 4 tasks: similarity, prediction, regression, data privacy | Data obfuscation via matrix multiplication preserves R² exactly |
| 11 | [Used Car Valuation](11-used-car-valuation/) | Predict market value for a used car marketplace app | **RMSE: 1,550 · LightGBM trains in 4.5s** vs 45s for RF |

### Time Series

| # | Project | Business Problem | Key Result |
|---|---------|-----------------|------------|
| 12 | [Taxi Demand Forecasting](12-taxi-demand-forecasting/) | Forecast hourly taxi demand at airports to position drivers | **RMSE: 41** — below 48 threshold · LightGBM + lag features |

### Natural Language Processing

| # | Project | Business Problem | Key Result |
|---|---------|-----------------|------------|
| 13 | [Movie Review Sentiment](13-movie-review-sentiment/) | Auto-classify IMDB reviews as positive/negative at scale | **F1: 0.88** (TF-IDF + LR) · **0.90** (BERT) — LR recommended for prod |

### Deep Learning & Computer Vision

| # | Project | Business Problem | Key Result |
|---|---------|-----------------|------------|
| 14 | [Age Verification (CV)](14-age-verification-cv/) | Estimate age from facial photos for retail compliance | **MAE: 6.8 years** — ResNet50 fine-tuned, below 8-year threshold |

### Capstone

| # | Project | Business Problem | Key Result |
|---|---------|-----------------|------------|
| 15 | [Telecom Churn Prediction](15-telecom-churn-capstone/) | Full end-to-end pipeline: predict churn from 4 merged datasets | **AUC-ROC: 0.9801** — Gradient Boosting, 5 models compared |

---

## Highlights

| Metric | Result | Project |
|--------|--------|---------|
| Best AUC-ROC | **0.9801** | Telecom Churn Capstone |
| Best NLP F1 | **0.90** (BERT) · **0.88** (TF-IDF) | Movie Review Sentiment |
| Age Estimation MAE | **6.8 years** | Age Verification CV |
| Forecast RMSE | **41** (threshold: 48) | Taxi Demand Forecasting |
| Oil Well Profit | **$4.68M · 1% loss risk** | Oil Well Selection |
| Boosting Speed | **LightGBM 4.5s** vs RF 45s | Used Car Valuation |

---

## How to Explore

1. **Browse the table above** — each project links to its own README with business context, methodology, and results
2. **Short on time?** Start with [Project 15](15-telecom-churn-capstone/) — it showcases the complete ML workflow
3. **Open any notebook** — all are documented with explanations, visualizations, and conclusions

## How to Run

```bash
git clone https://github.com/Michael-Coaguila/Portafolio_DataScience.git
cd Portafolio_DataScience

# Navigate to any project
cd 01-music-streaming-analysis
pip install -r requirements.txt
jupyter notebook
```

---
---

# Portafolio de Ciencia de Datos — Michael Coaguila

<div align="center">

Cientifico de Datos construyendo soluciones ML de extremo a extremo en EDA, analisis estadistico, machine learning, NLP, series de tiempo y deep learning.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/michael-coaguila)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Michael-Coaguila)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:michael.coaguila.h@gmail.com)

</div>

---

## Sobre Mi

Cientifico de Datos con experiencia en machine learning, analisis estadistico y pipelines de ML de extremo a extremo. Apasionado por resolver problemas de negocio reales a traves de los datos — desde analisis exploratorio hasta modelos listos para produccion. Con experiencia en industrias como finanzas, telecomunicaciones, NLP y vision por computadora.

---

## Proyectos

### Analisis Exploratorio de Datos

| # | Proyecto | Problema de Negocio | Resultado |
|---|----------|--------------------|-----------|
| 01 | [Analisis de Streaming Musical](01-music-streaming-analysis/) | Comparar habitos de escucha en 2 ciudades; probar 3 hipotesis | H1 confirmada: Springfield tiene picos lun/vie, Shelbyville es constante |
| 02 | [Analisis de Riesgo Crediticio](02-credit-risk-analysis/) | Identificar factores que generan incumplimiento de prestamos | Solteros + proposito (auto/educacion) → mayor tasa de default (~9%) |
| 03 | [Analisis de Venta de Vehiculos](03-vehicle-sales-analysis/) | Determinar que factores influyen en el precio de autos usados | Ano, kilometraje y tipo de vehiculo explican la variacion de precios |

### Analisis Estadistico

| # | Proyecto | Problema de Negocio | Resultado |
|---|----------|--------------------|-----------|
| 04 | [Ventas de Videojuegos](04-video-game-sales/) | Encontrar patrones en ventas globales para campanas publicitarias | PS4/XOne dominan; Action lidera NA/EU, RPG lidera JP |
| 05 | [Analisis de Viajes en Taxi](05-taxi-ride-analysis/) | Entender el mercado de taxis de Chicago para una startup | La lluvia aumenta significativamente la duracion de viajes (p < 0.05) |

### Machine Learning — Clasificacion

| # | Proyecto | Problema de Negocio | Resultado |
|---|----------|--------------------|-----------|
| 06 | [Recomendacion de Plan Telecom](06-telecom-plan-recommendation/) | Recomendar plan Smart o Ultra segun comportamiento del usuario | **Accuracy: 80%** — Random Forest supera umbral 0.75 |
| 07 | [Prediccion de Fuga Bancaria](07-bank-churn-prediction/) | Predecir que clientes abandonaran Beta Bank | **F1: 0.62 · AUC-ROC: 0.85** — RF con upsampling |

### Machine Learning — Regresion y Optimizacion

| # | Proyecto | Problema de Negocio | Resultado |
|---|----------|--------------------|-----------|
| 08 | [Seleccion de Pozos Petroliferos](08-oil-well-selection/) | Elegir la region optima para perforar 200 pozos (presupuesto $100M) | **Region 1: $4.68M ganancia · 1% riesgo de perdida** |
| 09 | [Prediccion de Recuperacion de Oro](09-gold-recovery-prediction/) | Predecir tasa de recuperacion de oro en cada etapa minera | **sMAPE: 9.87** — Random Forest con metrica personalizada |
| 10 | [Tareas ML de Seguros](10-insurance-ml-tasks/) | 4 tareas: similitud, prediccion, regresion y privacidad de datos | La ofuscacion matricial preserva el R² exactamente |
| 11 | [Valuacion de Autos Usados](11-used-car-valuation/) | Predecir valor de mercado de autos para una app movil | **RMSE: 1,550 · LightGBM entrena en 4.5s** vs 45s del RF |

### Series de Tiempo

| # | Proyecto | Problema de Negocio | Resultado |
|---|----------|--------------------|-----------|
| 12 | [Pronostico de Demanda de Taxis](12-taxi-demand-forecasting/) | Pronosticar demanda horaria en aeropuertos para posicionar conductores | **RMSE: 41** — bajo umbral 48 · LightGBM + lag features |

### Procesamiento de Lenguaje Natural

| # | Proyecto | Problema de Negocio | Resultado |
|---|----------|--------------------|-----------|
| 13 | [Sentimiento en Resenas de Peliculas](13-movie-review-sentiment/) | Clasificar resenas IMDB como positivas/negativas a escala | **F1: 0.88** (TF-IDF + LR) · **0.90** (BERT) — LR recomendado para prod |

### Deep Learning y Vision por Computadora

| # | Proyecto | Problema de Negocio | Resultado |
|---|----------|--------------------|-----------|
| 14 | [Verificacion de Edad (CV)](14-age-verification-cv/) | Estimar edad desde fotografias para verificacion en tiendas | **MAE: 6.8 anos** — ResNet50 fine-tuned, bajo umbral de 8 anos |

### Proyecto Final (Capstone)

| # | Proyecto | Problema de Negocio | Resultado |
|---|----------|--------------------|-----------|
| 15 | [Prediccion de Fuga Telecom](15-telecom-churn-capstone/) | Pipeline completo: predecir churn fusionando 4 datasets | **AUC-ROC: 0.9801** — Gradient Boosting, 5 modelos comparados |

---

## Como Explorar

1. **Navega la tabla** — cada proyecto enlaza a su README con contexto de negocio, metodologia y resultados
2. **Poco tiempo?** Empieza con el [Proyecto 15](15-telecom-churn-capstone/) — muestra el flujo ML completo
3. **Abre cualquier notebook** — completamente documentados con explicaciones, visualizaciones y conclusiones

## Como Ejecutar

```bash
git clone https://github.com/Michael-Coaguila/Portafolio_DataScience.git
cd Portafolio_DataScience

# Navega a cualquier proyecto
cd 01-music-streaming-analysis
pip install -r requirements.txt
jupyter notebook
```

---

<div align="center">
  Made with Python, curiosity, and a lot of coffee.
</div>
