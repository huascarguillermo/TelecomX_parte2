# 📡 Telecom X – Predicción de Evasión de Clientes (Churn)

---

## 🎯 Propósito del Análisis

El objetivo principal del proyecto es:

- 📉 Comprender los factores asociados al churn
- 🔍 Identificar patrones relevantes en los datos
- 🤖 Construir modelos predictivos
- 💡 Apoyar decisiones estratégicas de retención

El análisis se desarrolló en dos etapas:

✅ **Parte 1 → Análisis Exploratorio (EDA)**  
✅ **Parte 2 → Modelado Predictivo (Machine Learning)**

---

## 🗂️ Descripción del Dataset

El conjunto de datos fue proporcionado en formato **JSON** e incluye:

- 👤 Información demográfica de clientes
- 📡 Servicios contratados
- 💳 Datos de facturación
- 🚪 Variable objetivo: **Churn** (Yes / No)

Durante la Parte 1 se realizó la limpieza, transformación y creación de variables derivadas como:

- `Cuentas_Diarias`
- `Churn_bin`

---

## 🛠️ Tecnologías Utilizadas

- 🐍 **Python**
- 📦 **Pandas**
- 🔢 **NumPy**
- 📊 **Matplotlib**
- 🤖 **Scikit-Learn**
- 📓 **Jupyter Notebook**

---

## 🔄 Metodología del Proyecto

### 📊 Parte 1 – Análisis Exploratorio (EDA)

- Extracción desde JSON
- Limpieza y normalización
- Conversión de variables numéricas
- Creación de features auxiliares
- Visualización de patrones de churn

---

### 🤖 Parte 2 – Modelado Predictivo

Se realizaron los siguientes pasos:

- 🧹 Eliminación de columnas irrelevantes (IDs)
- 🔁 One-Hot Encoding
- ⚖️ Revisión de desbalance de clases
- ✂️ Train/Test Split (80/20)
- 🤖 Entrenamiento de modelos:
  - Logistic Regression
  - Random Forest
  - KNN

- ✅ Evaluación con métricas:
  - Accuracy
  - Precision
  - Recall
  - F1-score
  - Matriz de confusión
  - ROC-AUC (extra)

---

## 📊 Resultados de los Modelos

| Modelo                 | Accuracy   | Precision  | Recall | F1-score      |
| ---------------------- | ---------- | ---------- | ------ | ------------- |
| 🤖 Logistic Regression | **0.7942** | 0.6373     | 0.5214 | **0.5735** ✅ |
| 🌲 Random Forest       | 0.7921     | **0.6401** | 0.4947 | 0.5581        |
| 📍 KNN                 | 0.7622     | 0.5575     | 0.5053 | 0.5302        |

🏆 **Modelo con mejor desempeño general:**  
➡️ **Logistic Regression** (mejor equilibrio Precision / Recall)

---

Proyecto desarrollado como parte del **Challenge Telecom X: análisis de evasión de clientes - Parte 2**, del promama **Oracle Next Education (ONE)**, impartido por **Alura LATAM**, con fines académicos y de aprendizaje.
