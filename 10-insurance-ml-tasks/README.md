# Tareas de ML para Sure Tomorrow Insurance

> **Resolucion de cuatro tareas de machine learning para una aseguradora: similitud de clientes (KNN), prediccion de beneficios, regresion lineal y ofuscacion de datos con demostracion algebraica.**

---

## Tabla de Contenidos
- [Descripcion General](#descripcion-general)
- [Problema de Negocio](#problema-de-negocio)
- [Datos](#datos)
- [Las Cuatro Tareas](#las-cuatro-tareas)
- [Hallazgos Clave](#hallazgos-clave)
- [Stack Tecnologico](#stack-tecnologico)
- [Como Ejecutar](#como-ejecutar)
- [Estructura del Proyecto](#estructura-del-proyecto)

---

## Descripcion General

**Objetivo:** Resolver cuatro tareas de ML independientes para la aseguradora Sure Tomorrow, demostrando versatilidad tecnica desde KNN hasta algebra lineal aplicada.

**Contexto:** Sure Tomorrow busca usar ML para optimizar su marketing, predecir beneficios y proteger datos personales de sus clientes sin comprometer la calidad de los modelos.

---

## Problema de Negocio

| Tarea | Objetivo |
|-------|----------|
| **1. Clientes similares** | Encontrar clientes similares para campanas de marketing dirigidas |
| **2. Prediccion de beneficio** | Predecir si un nuevo cliente recibira un beneficio de seguro |
| **3. Regresion** | Predecir el numero de beneficios usando regresion lineal |
| **4. Ofuscacion de datos** | Proteger datos personales sin degradar el modelo |

---

## Datos

| Propiedad | Valor |
|-----------|-------|
| **Archivo** | `insurance_us.csv` |
| **Registros** | ~5,000 clientes |
| **Features** | Genero, edad, ingresos, numero de familiares |
| **Target** | Numero de beneficios de seguro recibidos |

---

## Las Cuatro Tareas

### Tarea 1: Clientes Similares (KNN)
- Implementacion de KNN con distancia euclidiana/Manhattan
- Escalado con MaxAbsScaler para comparacion justa
- Identificacion de los k clientes mas similares a uno dado

### Tarea 2: Prediccion de Beneficio (Clasificacion)
- KNeighborsClassifier vs DummyClassifier
- Evaluacion con F1 Score
- Demostracion de que el modelo supera al baseline aleatorio

### Tarea 3: Prediccion de Beneficios (Regresion Lineal)
- Regresion lineal para predecir cantidad de beneficios
- Evaluacion con R2 y RMSE

### Tarea 4: Ofuscacion de Datos (Algebra Lineal)
- **Demostracion matematica:** multiplicar la matriz de features por una matriz invertible no cambia las predicciones de regresion lineal
- Prueba: `R2(X) == R2(X * P)` donde P es una matriz invertible aleatoria
- Los datos quedan protegidos pero el modelo mantiene su calidad

---

## Hallazgos Clave

- KNN con k=5 identifica efectivamente clientes similares para segmentacion de marketing
- El clasificador KNN supera al DummyClassifier, validando que los datos tienen poder predictivo
- **La ofuscacion por multiplicacion matricial protege datos personales sin afectar R2** — demostrado tanto teorica como empiricamente
- La demostracion algebraica prueba que `w_P = P^(-1) * w`, donde las predicciones se mantienen identicas

---

## Stack Tecnologico

| Categoria | Tecnologias |
|-----------|-------------|
| **Lenguaje** | Python 3.x |
| **Datos** | Pandas, NumPy |
| **Visualizacion** | Matplotlib, Seaborn |
| **ML** | Scikit-learn (KNN, LinearRegression, DummyClassifier) |
| **Algebra Lineal** | NumPy (inversas matriciales, multiplicacion) |

---

## Como Ejecutar

```bash
git clone https://github.com/Michael-Coaguila/Portafolio_DataScience.git
cd Portafolio_DataScience/10-insurance-ml-tasks
pip install -r requirements.txt
jupyter notebook insurance_ml_tasks.ipynb
```

---

## Estructura del Proyecto

```
10-insurance-ml-tasks/
|-- README.md
|-- insurance_ml_tasks.ipynb
|-- requirements.txt
|-- data/
|   |-- raw/
|   |   |-- insurance_us.csv
|   |-- README.md
|-- reports/
|   |-- figures/
```

---

<p align="center">
  <a href="../README.md">Volver al Portafolio</a>
</p>
