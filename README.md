# telecom-analysis

Análisis de clientes de ConnectaTel

El dataset `everpeak_retail` incluye 2,000 órdenes de clientes con valores faltantes, sentinels, outliers y problemas de calidad diseñados para simular datos reales del retail. :contentReference[oaicite:2]{index=2}

## 📂 Contenido del repositorio

- `notebooks/telecom_analysis.ipynb`
  → Notebook principal con limpieza, EDA, distribuciones, outliers y conclusiones.

## ▶ Cómo abrir el notebook en Google Colab

Haz clic en el siguiente botón:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/NicolasBricenoRubio/telecom-analysis/blob/main/S7%20Version-Estudiante-Project-ConnectaTel.ipynb)

O:

1. Abre el archivo `.ipynb` en GitHub
2. Haz clic en **Open in Colab**

## 📘 Cómo reproducir el análisis

1. Abre `notebooks/telecom_analysis.ipynb`
2. Ejecuta las celdas en orden
3. El notebook carga automáticamente el dataset desde `/data/` o desde un enlace público (según corresponda)

Análisis exploratorio del comportamiento de los clientes de ConnectaTel, una empresa de telecomunicaciones en Latinoamérica, con datos registrados hasta 2024.

Objetivo del proyecto

Construir un perfil estadístico de los clientes a partir de sus datos personales, su plan y su uso real de llamadas y mensajes, para:

identificar patrones de consumo y comportamientos atípicos,
segmentar a los clientes por nivel de uso y por edad,
proponer mejoras en los planes que ofrece la empresa.
Datasets utilizados
Archivo	Contenido	Filas	Columnas
plans.csv	Planes Basico y Premium: precio mensual, mensajes, minutos y GB incluidos, y costo por consumo extra	2	8
users_latam.csv	Clientes: nombre, edad, ciudad, fecha de registro, plan y fecha de cancelación (churn_date)	4,000	8
usage.csv	Registros de uso: tipo (call o text), fecha, duración de la llamada y longitud del mensaje	40,000	6

users_latam.csv y usage.csv se relacionan mediante user_id.

Etapas del análisis
Carga y exploración. Revisión de dimensiones, columnas y tipos de datos.
Calidad de los datos. Se encontraron:
469 ciudades nulas (11.7 %) y 96 registradas como "?",
edades con el valor centinela -999,
40 fechas de registro en 2026, fuera del periodo de los datos,
50 fechas de uso nulas (0.1 %).
Limpieza.
Las edades -999 se reemplazaron por la mediana (47 años).
Las ciudades "?" se marcaron como "NA".
Las fechas de registro posteriores a 2024 se marcaron como nulas.
Los nulos de duration y length se conservaron, porque dependen del tipo de registro: los mensajes no tienen duración y las llamadas no tienen longitud.
Perfil por usuario. Se calculó el total de mensajes, llamadas y minutos de cada cliente y se unió con sus datos personales en la tabla user_profile.
Distribuciones y outliers. Histogramas por plan, boxplots y límites con el método IQR. Hay valores atípicos altos en mensajes, llamadas y minutos, pero no en edad.
Segmentación.
Segmento	Grupo	Criterio
Uso	Bajo uso	Menos de 5 llamadas y menos de 5 mensajes
Uso	Uso medio	Menos de 10 llamadas y menos de 10 mensajes, sin ser Bajo uso
Uso	Alto uso	El resto de los clientes
Edad	Joven	Menos de 30 años
Edad	Adulto	De 30 a 59 años
Edad	Adulto Mayor	60 años o más

Conclusiones para el negocio. Resumen ejecutivo con hallazgos y recomendaciones. Los grupos más numerosos son Uso medio y Adulto.
