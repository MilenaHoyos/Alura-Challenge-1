# TelecomX - Análisis de Abandono de Clientes

## Descripción del proyecto

Este proyecto realiza un análisis exploratorio de datos sobre el abandono de clientes (Churn) en la empresa TelecomX.
El objetivo es identificar patrones y variables que influyen en la cancelación del servicio por parte de los clientes.

El análisis incluye procesos de extracción, limpieza, transformación y visualización de datos.

---

## Objetivos

* Importar y comprender la estructura del dataset.
* Identificar inconsistencias en los datos.
* Realizar limpieza y transformación de variables.
* Estandarizar nombres de columnas en español.
* Crear nuevas variables para análisis.
* Explorar patrones relacionados con el abandono de clientes.

---

## Dataset

El dataset fue obtenido desde:

https://raw.githubusercontent.com/ingridcristh/challenge2-data-science/refs/heads/main/TelecomX_Data.json

Contiene información sobre:

* Datos demográficos de clientes
* Servicios contratados
* Tipo de contrato
* Método de pago
* Costos mensuales y totales
* Cancelación del servicio (Churn)

---

## Proceso de análisis

### 1. Extracción

Los datos fueron importados desde un archivo JSON y convertidos a un DataFrame utilizando Pandas.

### 2. Exploración

Se analizaron:

* tipos de datos
* valores únicos
* valores nulos
* registros duplicados

### 3. Limpieza de datos

Se realizaron las siguientes correcciones:

* Conversión de `account.Charges.Total` a formato numérico
* Eliminación de registros con valores vacíos en `Churn`
* Eliminación de filas con cargos totales nulos
* Verificación de duplicados

### 4. Transformación

Se realizaron las siguientes transformaciones:

* Traducción de columnas al español
* Traducción de variables categóricas
* Creación de la columna `cuentas_diarias`

```
cuentas_diarias = cargo_mensual / 30
```

---

## Análisis exploratorio

Se realizaron visualizaciones para identificar patrones de abandono según:

* género
* tipo de contrato
* tipo de internet
* método de pago
* tiempo como cliente

---

## Principales hallazgos

Los clientes con contratos mensuales presentan una mayor tasa de abandono.

Los métodos de pago electrónicos muestran mayor incidencia de cancelación en comparación con pagos automáticos.

Los clientes con menor tiempo de permanencia en la empresa tienen mayor probabilidad de cancelar el servicio.

---

## Tecnologías utilizadas

* Python
* Pandas
* NumPy
* Matplotlib
* Plotly
* Jupyter Notebook

---

## Estructura del proyecto

```
telecomx-churn-analysis
│
├── data
├── notebooks
├── src
├── images
├── README.md
└── requirements.txt
```
