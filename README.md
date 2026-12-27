# Análisis de clientes de ConnectaTel

Análisis exploratorio del comportamiento de los clientes de ConnectaTel, una empresa de telecomunicaciones en Latinoamérica, con datos registrados hasta 2024.

## Objetivo del proyecto

Construir un perfil estadístico de los clientes a partir de sus datos personales, su plan y su uso real de llamadas y mensajes, para:

- identificar patrones de consumo y comportamientos atípicos,
- segmentar a los clientes por nivel de uso y por edad,
- proponer mejoras en los planes que ofrece la empresa.

## Datasets utilizados

| Archivo | Contenido | Filas | Columnas |
|---|---|---|---|
| `plans.csv` | Planes Basico y Premium: precio mensual, mensajes, minutos y GB incluidos, y costo por consumo extra | 2 | 8 |
| `users_latam.csv` | Clientes: nombre, edad, ciudad, fecha de registro, plan y fecha de cancelación (`churn_date`) | 4,000 | 8 |
| `usage.csv` | Registros de uso: tipo (`call` o `text`), fecha, duración de la llamada y longitud del mensaje | 40,000 | 6 |

`users_latam.csv` y `usage.csv` se relacionan mediante `user_id`.

## Etapas del análisis

1. **Carga y exploración.** Revisión de dimensiones, columnas y tipos de datos.
2. **Calidad de los datos.** Se encontraron:
   - 469 ciudades nulas (11.7 %) y 96 registradas como `"?"`,
   - edades con el valor centinela `-999`,
   - 40 fechas de registro en 2026, fuera del periodo de los datos,
   - 50 fechas de uso nulas (0.1 %).
3. **Limpieza.**
   - Las edades `-999` se reemplazaron por la mediana (47 años).
   - Las ciudades `"?"` se marcaron como `"NA"`.
   - Las fechas de registro posteriores a 2024 se marcaron como nulas.
   - Los nulos de `duration` y `length` se conservaron, porque dependen del tipo de registro: los mensajes no tienen duración y las llamadas no tienen longitud.
4. **Perfil por usuario.** Se calculó el total de mensajes, llamadas y minutos de cada cliente y se unió con sus datos personales en la tabla `user_profile`.
5. **Distribuciones y outliers.** Histogramas por plan, boxplots y límites con el método IQR. Hay valores atípicos altos en mensajes, llamadas y minutos, pero no en edad.
6. **Segmentación.**

   | Segmento | Grupo | Criterio |
   |---|---|---|
   | Uso | Bajo uso | Menos de 5 llamadas y menos de 5 mensajes |
   | Uso | Uso medio | Menos de 10 llamadas y menos de 10 mensajes, sin ser Bajo uso |
   | Uso | Alto uso | El resto de los clientes |
   | Edad | Joven | Menos de 30 años |
   | Edad | Adulto | De 30 a 59 años |
   | Edad | Adulto Mayor | 60 años o más |

7. **Conclusiones para el negocio.** Resumen ejecutivo con hallazgos y recomendaciones. Los grupos más numerosos son Uso medio y Adulto.

## Contenido del repositorio

```text
telecom-analysis/
├── README.md
├── notebooks/
│   └── telecom_analysis.ipynb
└── data/
    ├── plans.csv
    ├── users_latam.csv
    └── usage.csv
```

## Cómo ejecutar el notebook

### Opción A: Google Colab (recomendada)

1. Haz clic en el botón:

   [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/NicolasBricenoRubio/telecom-analysis/blob/main/notebooks/telecom_analysis.ipynb)

2. Ejecuta todo con **Entorno de ejecución → Ejecutar todas**. El notebook carga los datos directamente desde la carpeta `data/` de este repositorio.

### Opción B: equipo local

El notebook se creó con Python 3.9 y necesita conexión a internet para leer los datos.

```bash
git clone https://github.com/NicolasBricenoRubio/telecom-analysis.git
cd telecom-analysis
pip install pandas numpy seaborn matplotlib notebook
jupyter notebook notebooks/telecom_analysis.ipynb
```

## Guía de reproducción

1. Abre `notebooks/telecom_analysis.ipynb` con cualquiera de las dos opciones anteriores.
2. Ejecuta las celdas en orden, de principio a fin. Cada etapa usa las tablas que modificó la anterior.
3. Si necesitas repetir el proceso, reinicia el entorno antes de volver a ejecutar.
4. Compara tus resultados con estos valores:

| Punto de control | Resultado esperado |
|---|---|
| Dimensiones de `plans`, `users` y `usage` | (2, 8), (4000, 8) y (40000, 6) |
| Edad después de la limpieza | Mínimo 18, mediana 47, máximo 79 |
| Fechas de registro nulas después de la limpieza | 40 |
| Filas en `user_profile` | 3,999 |
| Distribución por plan en `user_profile` | 64.9 % Basico y 35.1 % Premium |
| Límite superior IQR de mensajes | 11.5 |
| Límite superior IQR de llamadas | 10.5 |
| Límite superior IQR de minutos | 61.86 |
