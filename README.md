# 4.-Dashboard_Analisis_de_datos
DataProject: Dashboard y análisis de datos
Análisis de Géneros Musicales: Limpieza, Transformación y Dashboard 🎵📊
1. Descripción del Proyecto
Este proyecto consiste en un análisis exploratorio y descriptivo de un conjunto de datos de música (music_genre.csv) que contiene más de 50,000 pistas de audio con diversas características técnicas (como tempo, energía, bailabilidad) y metadatos (artista, popularidad).

Objetivo Principal: Transformar los datos crudos, a menudo desordenados, en información procesable para identificar patrones clave entre diferentes géneros musicales. El resultado final se presenta a través de un Dashboard interactivo en Excel que permite visualizar cómo varían las características musicales según el género.

2. Estructura del Proyecto
La organización de los archivos sigue un flujo de trabajo lógico de datos:

Plaintext

├── data/
│   ├── raw/
│   │   └── music_genre.csv       # Datos originales sin procesar (con ruido y valores nulos)
│   └── processed/
│       └── Dashboard.xlsx        # Datos limpios y Dashboard final
|           └──music_genre        # Datos refinados en una tabla Excel
|           └──Análisis           # Tablas dinámicas usadas de base para el dashboard
|           └──Dashboard          # Dashboard final
└── README.md                     # Este archivo
3. Transformación y Limpieza de los Datos 🧹
Para pasar del archivo crudo music_genre.csv al conjunto de datos fiable utilizado en Dashboard.xlsx, se aplicó un riguroso proceso de ETL (Extracción, Transformación y Carga).

Problemas Identificados y Soluciones:
Valores Nulos e Inválidos en 'Tempo':

Problema: La columna tempo contenía el carácter ? en lugar de valores numéricos en varios registros (ej. pista "Hello" de Axel Boman).

Acción: Se identificaron y filtraron estos registros para garantizar que todos los datos de tempo fueran numéricos y analizables.

Duraciones Erróneas:

Problema: La columna duration_ms presentaba valores de -1.0, lo cual es físicamente imposible para una pista de audio.

Acción: Se eliminaron o corrigieron estos registros para no sesgar los cálculos de duración promedio.

Tipos de Datos:

Se convirtieron columnas numéricas (como popularity, acousticness, danceability) que podían estar formateadas como texto debido a la presencia de caracteres extraños.

Selección de Columnas:

Se descartaron columnas redundantes o no relevantes para el análisis visual (como obtained_date o instance_id) para optimizar el rendimiento del Dashboard.

4. Análisis Descriptivo de los Datos 📈
Una vez limpios, se procedió a analizar las variables para entender las diferencias estilísticas entre géneros (Electronic, Anime, Jazz, Classical, etc.).

Métricas Clave Analizadas:

Popularidad: Medición del éxito comercial promedio por género.

Características de Audio:

Acousticness: Presencia de sonido acústico vs. electrónico.

Danceability: Idoneidad de la pista para bailar.

Energy: Intensidad y actividad perceptiva.

Valence: Positividad musical (felicidad vs. tristeza).

Tempo (BPM): Velocidad promedio de las pistas.

Ejemplo de Hallazgo: El análisis reveló que el género Electronic tiende a tener una alta energía y bailabilidad, mientras que géneros como Classical muestran valores más altos en 'acousticness' y dinámicas de duración más largas.

5. Dashboard e Informe Explicativo 📊
El archivo Dashboard.xlsx consolida los hallazgos en una interfaz visual interactiva.

Secciones del Dashboard:
Tabla de Datos Procesados: Pestaña con la base de datos limpia lista para filtros rápidos.

Tablas Dinámicas (Pivot Tables):

Promedio de Popularidad por Género: Permite identificar qué géneros dominan el mercado actual.

Perfil de Audio por Género: Compara Energy vs Acousticness.

Visualizaciones:

Gráficos de barras para comparar el Tempo promedio entre géneros.

Gráficos de líneas/áreas para visualizar la distribución de Popularidad.

Informe de Conclusiones
El análisis concluye que existe una correlación clara entre la "bailabilidad" y la "popularidad" en la música moderna, sugiriendo que las audiencias masivas prefieren pistas con ritmos marcados y tempos moderados-altos (alrededor de 120-130 BPM), características predominantes en la música Electrónica y Pop analizada.

6. Próximos Pasos 🚀
Para futuras iteraciones de este proyecto, se sugiere:

Implementar un modelo de Machine Learning (K-Means Clustering) para agrupar canciones automáticamente sin depender de la etiqueta de género preexistente.

Ampliar el dataset con datos históricos para analizar la evolución de los géneros en el tiempo.

7. Autores y Agradecimientos ✒️
Autor: Juan Diego Soto González Herramientas utilizadas: Microsoft Excel, Github

Este proyecto sigue las buenas prácticas de documentación sugeridas en la Guía para Escribir un Buen README.
