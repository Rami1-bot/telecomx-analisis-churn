# Telecom X - Analisis de Churn de Clientes

## Descripcion del Proyecto

Este proyecto realiza un **Analisis Exploratorio de Datos (EDA)** para identificar los factores que influyen en la **evasión de clientes (Churn)** en la empresa **Telecom X**.

El objetivo principal es comprender los patrones de comportamiento de los clientes y detectar las variables que tienen mayor relación con la cancelación de servicios.

Para ello se aplican técnicas de **limpieza de datos, análisis estadístico y visualización**, utilizando Python y bibliotecas especializadas en análisis de datos.

Este proyecto forma parte de un **desafío de Data Science**, donde se trabaja con datos reales para generar información estratégica que ayude a la empresa a **reducir la tasa de cancelación de clientes**.

---

## Objetivos del Analisis

* Comprender la estructura del dataset de clientes.
* Identificar inconsistencias o valores faltantes en los datos.
* Realizar limpieza y transformación de los datos.
* Analizar la distribución de clientes que cancelan el servicio.
* Detectar variables que influyen en el churn.
* Generar insights y recomendaciones estratégicas.

---

## Estructura del Proyecto

```
telecomx-analisis-churn/
│
├── telecomx_analisis_churn.ipynb   # Notebook principal con todo el análisis
├── telecomx_datos_limpios.csv      # Dataset procesado (opcional)
├── requirements.txt                # Librerías necesarias
└── README.md                       # Documentación del proyecto
```

---

## Tecnologias Utilizadas

Este proyecto fue desarrollado utilizando las siguientes tecnologías:

* Python
* Jupyter Notebook / Google Colab
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Requests
* Scikit-learn (para análisis futuro)

---

## Librerias Utilizadas

Las principales bibliotecas utilizadas en el análisis son:

* **pandas** → Manipulación y análisis de datos
* **numpy** → Operaciones numéricas
* **matplotlib** → Visualización de datos
* **seaborn** → Gráficos estadísticos
* **requests** → Consumo de API para obtener datos
* **scikit-learn** → Preparación para futuros modelos predictivos

---

## Instalacion del Proyecto

Para ejecutar este proyecto en tu computadora:

### 1 Clonar el repositorio

```bash
git clone https://github.com/Rami1-bot/telecomx-analisis-churn.git
```

### 2 Entrar al directorio del proyecto

```bash
cd telecomx-analisis-churn
```

### 3 Instalar dependencias

```bash
pip install -r requirements.txt
```

### 4 Ejecutar el notebook

```bash
jupyter notebook telecomx_analisis_churn.ipynb
```

---

## Fuente de los Datos

Los datos fueron obtenidos desde una **API en formato JSON** disponible en GitHub como parte del desafío de Data Science.

Los datos incluyen información sobre:

* Datos demográficos de los clientes
* Tipo de servicios contratados
* Tipo de contrato
* Método de pago
* Cargos mensuales
* Antigüedad del cliente
* Estado de cancelación (Churn)

---

## Proceso de Analisis

El análisis se desarrolló en varias etapas:

### 1 Extracción de datos

Se cargaron los datos desde una API en formato JSON utilizando Python.

### 2 Transformación de datos

Los datos fueron convertidos a un **DataFrame de Pandas** para facilitar su manipulación.

### 3 Limpieza de datos

Se realizaron tareas de:

* Eliminación de valores duplicados
* Manejo de valores nulos
* Corrección de inconsistencias en categorías
* Normalización de texto

### 4 Creación de nuevas variables

Se creó la variable:

**NumeroServicios**

Que indica la cantidad de servicios contratados por cada cliente.

### 5 Análisis exploratorio de datos (EDA)

Se analizaron:

* Distribución de churn
* Relación entre churn y variables categóricas
* Relación entre churn y variables numéricas
* Estadísticas descriptivas

### 6 Visualización de datos

Se generaron gráficos como:

* Histogramas
* Gráficos de barras
* Boxplots
* Gráficos comparativos de churn

---

## Resultados Principales

A partir del análisis se identificaron varios factores relacionados con la evasión de clientes.

### Factores más relevantes

* Antigüedad del cliente
* Número de servicios contratados
* Tipo de contrato
* Método de pago
* Cargos mensuales

### Perfil de mayor riesgo de churn

Clientes que presentan:

* Baja antigüedad en la empresa
* Contratos mensuales
* Pocos servicios contratados
* Métodos de pago manuales

---

## Recomendaciones Estratégicas

Basado en el análisis realizado se sugieren las siguientes estrategias:

**1. Programas de fidelización**
Implementar estrategias de retención para clientes nuevos.

**2. Incentivar contratos largos**
Ofrecer descuentos para contratos anuales o de mayor duración.

**3. Paquetes de servicios**
Crear ofertas combinadas que aumenten la cantidad de servicios contratados.

**4. Mejorar la experiencia inicial**
Optimizar el proceso de onboarding durante los primeros meses del cliente.

---

## Posibles Mejoras Futuras

El proyecto puede ampliarse con:

* Modelos de Machine Learning para predicción de churn
* Modelos de clasificación (Logistic Regression, Random Forest)
* Dashboard interactivo
* Automatización del análisis

---

## Autor

Repositorio desarrollado por:

**Rami1-bot**

Proyecto realizado con fines educativos dentro de un desafío de **Data Science y análisis de datos**.

---

## Licencia

Este proyecto se comparte únicamente con fines educativos.
