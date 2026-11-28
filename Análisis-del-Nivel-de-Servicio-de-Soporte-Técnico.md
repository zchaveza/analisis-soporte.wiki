
1.        Introducción
La información que se genera a través de las solicitudes de soporte técnico puede ser de mucha utilidad para conocer cómo se está atendiendo a los usuarios, cuánto tiempo toma resolver sus problemas y qué aspectos del servicio necesitan mejorar. Por ello, revisar los registros de atención o tickets permite identificar situaciones recurrentes, analizar el desempeño de los equipos de soporte y conocer el nivel de satisfacción de los usuarios.
El objetivo general de este proyecto es trabajar con el archivo dssoporte.csv para organizar la información en una base de datos relacional utilizando SQLite (dssoporte.db y dssoporte.sql). A partir de esta base, se realizaron consultas SQL, procesos de limpieza y transformación de datos, y se generó un archivo final (dssoporte_final.csv) que sirvió como punto de partida para elaborar diferentes gráficos y visualizaciones interactivas.
Para desarrollar el análisis se plantearon las siguientes preguntas:
·        ¿Cómo se distribuyen los tickets según su estado, prioridad, canal de atención y categoría?
·        ¿Cuánto tiempo toma responder y resolver los tickets en comparación con los plazos establecidos en los SLA?
·        ¿Qué grupos de agentes y niveles de soporte obtienen mejores resultados en las encuestas de satisfacción?
·        ¿De qué países provienen principalmente las solicitudes de soporte técnico?
 
2.        Marco teórico de las tecnologías/librerías usadas
 
Para desarrollar el proyecto se utilizaron herramientas relacionadas con la programación en Python, la gestión de bases de datos y la visualización de información. Estas herramientas cumplen distintas funciones dentro del proceso: permiten cargar los datos, organizarlos, realizar consultas, analizarlos y presentar los resultados de una forma más comprensible.
 
2.1.               Google Colab
 
Google Colab es un entorno de programación en la nube que permite escribir y ejecutar código Python desde un navegador. Su estructura se basa en cuadernos interactivos o notebooks, donde el código se organiza en celdas que pueden ejecutarse por separado. Esto facilita probar instrucciones, revisar resultados y documentar el desarrollo de un proyecto en un mismo espacio (Google, s. f.).
 
Una de sus ventajas es que no requiere instalar ni configurar un entorno de programación local. También permite cargar archivos, utilizar distintas bibliotecas de Python y guardar el trabajo en servicios como Google Drive. En este proyecto se utilizó como entorno principal para cargar el archivo CSV, ejecutar la limpieza de datos, conectarse con SQLite y elaborar las visualizaciones.
 
2.2.               SQLite y SQL
 
Una base de datos relacional organiza la información en tablas compuestas por filas y columnas. Las tablas pueden relacionarse entre sí mediante campos comunes y utilizar claves que permiten identificar los registros. Esta organización ayuda a mantener los datos estructurados y facilita su consulta.
 
SQL (Structured Query Language) es el lenguaje utilizado para crear y administrar bases de datos relacionales. Mediante instrucciones como SELECT, INSERT, UPDATE y CREATE TABLE se pueden consultar registros, agregar información, modificar datos y definir la estructura de las tablas. SQLite es un sistema de gestión de bases de datos relacional que no necesita un servidor independiente y almacena la información en un archivo, lo que facilita su uso y traslado (SQLite, s. f.).
 
En el proyecto se utilizó SQLite para transformar el archivo CSV en una base de datos estructurada. Se creó la tabla tickets, se definió ticket_id como clave primaria y se ejecutaron consultas para revisar la cantidad de solicitudes, su prioridad, su estado y otros aspectos de interés.
 
2.3.               Pandas
 
Pandas es una biblioteca de Python utilizada para trabajar con datos organizados en estructuras tabulares. Su estructura principal es el DataFrame, que permite almacenar y manipular información en filas y columnas, de manera similar a una hoja de cálculo. Entre sus funciones se encuentran la lectura de archivos, el filtrado y ordenamiento de registros, la identificación de duplicados y el tratamiento de valores faltantes (McKinney, 2010; pandas Development Team, s. f.).
 
También permite trabajar con fechas, realizar cálculos y obtener información desde bases de datos mediante consultas SQL. En este proyecto, Pandas se utilizó para revisar y preparar el contenido de dssoporte.csv, limpiar los registros, calcular los tiempos de respuesta y resolución, y generar el archivo final que se utilizó en los gráficos.
 
2.4.               Matplotlib
 
Matplotlib es una biblioteca de Python que permite representar datos mediante gráficos estáticos. Es utilizada en el análisis exploratorio porque ayuda a reconocer tendencias, diferencias y posibles patrones que no siempre son fáciles de identificar al revisar únicamente tablas de datos. Entre los gráficos que permite elaborar se encuentran los de barras, circulares, histogramas, líneas y dispersión (Hunter, 2007; Matplotlib Development Team, s. f.).
 
En este proyecto se utilizó Matplotlib para representar la distribución de los tickets por estado y prioridad, revisar la evolución mensual de las solicitudes, analizar los tiempos de resolución y mostrar la ubicación geográfica de los registros mediante sus coordenadas.
 
2.5.               Bokeh
 
Bokeh es una biblioteca de Python orientada a la creación de gráficos interactivos que pueden visualizarse en navegadores web. A diferencia de una imagen estática, una visualización interactiva permite que el usuario explore los datos mediante opciones como acercamiento, desplazamiento, selección de elementos y guardado del gráfico (Bokeh Development Team, s. f.).
 
Estas características resultan útiles cuando se necesita examinar una parte específica de la información o comparar valores con mayor detalle. En el proyecto se utilizó Bokeh para elaborar un gráfico interactivo con los diez países que registran la mayor cantidad de tickets, complementando así los gráficos estáticos desarrollados con Matplotlib.
 
2.6.               PyGWalker
 
PyGWalker es una herramienta que permite explorar datos de Pandas mediante una interfaz visual interactiva. Su funcionamiento se basa en seleccionar y combinar variables para construir gráficos, utilizando una dinámica de arrastrar y soltar (drag-and-drop). De esta manera, facilita la exploración de datos sin tener que escribir manualmente el código correspondiente a cada gráfico (Kanaries, s. f.).
 
En este proyecto se utilizó PyGWalker para analizar de forma más flexible la información de soporte técnico. Se combinaron variables como el grupo de agentes, el nivel de soporte y el tema de la solicitud con datos numéricos como las interacciones, las calificaciones de satisfacción y las horas de resolución.
 
2.7.               Git y GitHub
 
Git es un sistema de control de versiones que permite registrar los cambios realizados en los archivos de un proyecto. Gracias a este historial es posible revisar modificaciones, recuperar versiones anteriores y organizar el trabajo cuando participan varias personas (Software Freedom Conservancy, s. f.).
 
GitHub es una plataforma que permite alojar repositorios basados en Git y compartir los archivos de un proyecto. Además de almacenar código, ofrece herramientas para documentar el trabajo y facilitar la colaboración entre sus participantes (GitHub, s. f.).
 
En este caso, Git y GitHub se utilizaron para organizar y almacenar los cuadernos de Google Colab, los archivos CSV, la base de datos SQLite, los scripts SQL y la documentación del proyecto. Esto permitió mantener los componentes en un mismo repositorio y facilitar su consulta.
 
3.        Descripción del dataset usado
 
El proyecto parte del archivo dssoporte.csv, que contiene información sobre solicitudes registradas en una mesa de ayuda o servicio de soporte técnico. La base cuenta con 2,330 registros y 22 columnas, donde se encuentran los datos relacionados con cada ticket, desde su creación hasta su resolución y cierre.
3.1.               Diccionario de variables y tipos de datos
N.°
Columna original
Columna normalizada (SQL)
Tipo SQLite
Descripción
1
Ticket ID
ticket_id
INTEGER (PK)
Código único de identificación del ticket.
2
Status
status
TEXT
Estado del ticket: cerrado, abierto o pendiente.
3
Priority
priority
TEXT
Prioridad asignada a la solicitud.
4
Source
source
TEXT
Canal de ingreso: correo, chat, teléfono o portal.
5
Topic
topic
TEXT
Tema o motivo de la solicitud.
6
Agent Group
agent_group
TEXT
Grupo o equipo responsable.
7
Agent Name
agent_name
TEXT
Nombre del agente asignado.
8
Created time
created_time
TEXT
Fecha y hora de creación del ticket.
9
Expected SLA to resolve
expected_sla_to_resolve
TEXT
Fecha y hora límite para resolver la solicitud.
10
Expected SLA to first response
expected_sla_to_first_response
TEXT
Fecha y hora límite para la primera respuesta.
11
First response time
first_response_time
TEXT
Fecha y hora de la primera respuesta.
12
SLA For first response
sla_for_first_response
TEXT
Indicador de cumplimiento del SLA de primera respuesta.
13
Resolution time
resolution_time
TEXT
Fecha y hora de resolución.
14
SLA For Resolution
sla_for_resolution
TEXT
Indicador de cumplimiento del SLA de resolución.
15
Close time
close_time
TEXT
Fecha y hora del cierre definitivo.
16
Agent interactions
agent_interactions
INTEGER
Cantidad de interacciones del agente.
17
Survey results
survey_results
REAL
Calificación de la encuesta de satisfacción.
18
Product group
product_group
TEXT
Grupo de productos o servicios relacionado.
19
Support Level
support_level
TEXT
Nivel de soporte que atiende la solicitud.
20
Country
country
TEXT
País de origen del ticket.
21
Latitude
latitude
REAL
Coordenada geográfica de latitud.
22
Longitude
longitude
REAL
Coordenada geográfica de longitud.

 
3.2.               Limpieza y tratamiento de los datos
 
Antes de trabajar con la información, se realizó una revisión general para identificar posibles problemas en los registros y dejar la base lista para su análisis. Primero, se modificaron los nombres de las columnas para que todos tuvieran un formato uniforme (snake_case), utilizando letras minúsculas y guiones bajos en lugar de espacios.
También se revisaron las columnas que contenían fechas y horas. Estas se convirtieron al formato datetime de Pandas y posteriormente se estandarizaron para mantener una estructura uniforme. Además, se verificó que no existieran tickets duplicados, tomando como referencia el campo ticket_id. Cuando se encontraron registros repetidos, se conservó uno solo.
En cuanto a los valores faltantes, se decidió mantenerlos en las columnas de encuestas y fechas de cierre o resolución cuando correspondían a tickets que todavía no habían finalizado. De esta manera, se evitó asignar valores que pudieran alterar los resultados. Finalmente, durante la etapa de transformación se revisaron los tiempos de resolución y se descartaron los registros que presentaban valores negativos.
 
4.        Bibliografía
 

 

4. Descripción de los pasos realizados en el proyecto
El proyecto siguió un flujo de trabajo en dos notebooks de Google Colab, con todos los archivos almacenados en Google Drive (carpeta proyecto_soporte con las subcarpetas data, sql, db e img):
dssoporte.csv → normalización de columnas → base de datos SQLite → script SQL → consultas con Pandas → dataset final → visualizaciones.
•   	Notebook 1 (Crear_base_de_datos.ipynb): carga el CSV, crea la base de datos y exporta el script SQL.
•   	Notebook 2 (Analisis_y_visualizaciones.ipynb): consume la base de datos con Pandas, genera el dataset final y las visualizaciones.
No se utilizó ningún token ni credencial, ya que el dataset es público y el repositorio de GitHub es abierto.
4.1 Carga del CSV en Colab
Se creó un cuaderno en Google Colab y se montó Google Drive con drive.mount, lo que permite leer y escribir archivos persistentes en la carpeta del proyecto. El archivo dssoporte.csv se ubicó en proyecto_soporte/data y se cargó con pandas.read_csv en un DataFrame.
Se revisó el tamaño del dataset (filas y columnas), los tipos de dato con df.info() y los valores nulos con df.isna().sum(). El dataset contiene 22 campos: Status, Ticket ID, Priority, Source, Topic, Agent Group, Agent Name, Created time, Expected SLA to resolve, Expected SLA to first response, First response time, SLA For first response, Resolution time, SLA For Resolution, Close time, Agent interactions, Survey results, Product group, Support Level, Country, Latitude y Longitude.
Resultado: [N] registros y 22 columnas cargados correctamente. Valores nulos relevantes: [indicar columnas con más nulos, por ejemplo survey_results o close_time].
4.2 Normalización de columnas y creación de la base de datos SQLite
Normalización. Los nombres de columna con espacios y mayúsculas se convirtieron a minúsculas con guiones bajos mediante una expresión regular (por ejemplo, Ticket ID pasó a ticket_id y Created time a created_time). Así son válidos como identificadores SQL.
Conversión de tipos. Las seis columnas de fecha y hora se convirtieron con pandas.to_datetime y se almacenaron como texto en formato ISO (AAAA-MM-DD HH:MM:SS). Las columnas agent_interactions, survey_results, latitude y longitude se convirtieron a numéricas. Los registros sin ticket_id válido o duplicados se eliminaron para poder usar ticket_id como clave primaria.
Creación de la base de datos. Se utilizó SQLite mediante la librería sqlite3 de Python. La tabla tickets se definió con un esquema CREATE TABLE explícito (INTEGER, REAL y TEXT según el campo), con ticket_id como PRIMARY KEY, e índices sobre status y country para acelerar consultas. Los datos se insertaron con DataFrame.to_sql. La base se construyó en el disco local de Colab y luego se copió a Drive (carpeta db) para evitar problemas de bloqueo de SQLite sobre Drive.
Verificación: se comprobó el conteo total de filas (SELECT COUNT(*) FROM tickets) y la distribución por estado. Registros cargados en la base: [N].
4.3 Exportación del script SQL
Con el método conn.iterdump() se generó un volcado completo de la base de datos (esquema más todos los INSERT) y se guardó como dssoporte.sql en la carpeta sql de Drive. Este archivo permite reconstruir la base de datos en cualquier motor compatible con SQLite sin necesidad de ejecutar de nuevo el notebook. También se conservó dssoporte.db en la carpeta db.
4.4 Consumo con Pandas (consultas SQL)
En el notebook 2 la información se consumió directamente desde la base de datos con pandas.read_sql, tanto para cargar la tabla completa como para ejecutar consultas de agregación. Consultas realizadas:
•       Top 10 de países con más tickets (GROUP BY country, ORDER BY tickets DESC, LIMIT 10).
•       Cantidad de tickets por prioridad (GROUP BY priority).
•   	Satisfacción promedio por grupo de agentes (AVG(survey_results) filtrando nulos, GROUP BY agent_group).
•   	Cumplimiento del SLA de resolución (GROUP BY sla_for_resolution).
Los resultados de cada consulta son DataFrames que pueden analizarse y graficarse directamente. Hallazgo principal de esta etapa: [resumir en una frase el resultado más llamativo].
4.5 Limpieza y creación del dataset final
Sobre el DataFrame cargado desde la base de datos se aplicaron las siguientes transformaciones:
•   	Conversión de las columnas de fecha a datetime.
•   	Nuevas variables: horas_primera_respuesta (first_response_time menos created_time), horas_resolucion (resolution_time menos created_time), mes_creacion y dia_semana.
•   	Los tiempos negativos, que son inconsistencias entre fechas, se marcaron como valores nulos.
El resultado se guardó como dssoporte_final.csv en la carpeta data de Drive. Dimensiones del dataset final: [filas] x [columnas]. Registros afectados por la limpieza: [N].
4.6 Visualizaciones
Se generaron visualizaciones con tres herramientas: Matplotlib para gráficos estáticos (guardados como PNG en la carpeta img de Drive), Bokeh para gráficos interactivos con información al pasar el cursor, y PyGWalker para exploración libre arrastrando campos a los ejes. En total son 7 gráficos con Matplotlib, 2 con Bokeh y 1 entorno exploratorio con PyGWalker.
4.6.1 Descripción de las visualizaciones generadas
Para cada gráfico, inserta la imagen en la Wiki (arrástrala al editor) y completa la observación con lo que realmente ves.
Gráfico 1. Tickets por estado (Matplotlib, barras). Imagen: 1_tickets_por_estado.png. Qué muestra: la cantidad de tickets según su estado (por ejemplo, abiertos, resueltos o cerrados). Qué se observa: [estado predominante y su porcentaje; proporción de tickets pendientes].
Gráfico 2. Tickets por prioridad (Matplotlib, circular). Imagen: 2_tickets_por_prioridad.png. Qué muestra: la distribución porcentual de los tickets por nivel de prioridad. Qué se observa: [prioridad más frecuente y peso de las prioridades altas].
Gráfico 3. Tickets creados por mes (Matplotlib, línea). Imagen: 3_tickets_por_mes.png. Qué muestra: la evolución mensual del volumen de tickets. Qué se observa: [tendencia creciente o decreciente, meses pico y posibles estacionalidades].
Gráfico 4. Distribución de horas de resolución (Matplotlib, histograma). Imagen: 4_horas_resolucion.png. Qué muestra: cuánto tardan en resolverse los tickets (se recorta el 1 % superior para que sea legible). Qué se observa: [forma de la distribución, tiempo típico de resolución y presencia de casos muy lentos].
Gráfico 5. Top 10 países con más tickets (Matplotlib, barras horizontales). Imagen: 5_top_paises.png. Qué muestra: los países que generan más solicitudes. Qué se observa: [país líder, concentración del top 3 sobre el total].
Gráfico 6. Satisfacción promedio por grupo de agentes (Matplotlib, barras horizontales). Imagen: 6_satisfaccion_por_grupo.png. Qué muestra: el promedio de survey_results por grupo de agentes. Qué se observa: [grupos con mayor y menor satisfacción; ten en cuenta cuántas encuestas hay por grupo].
Gráfico 7. Ubicación geográfica de los tickets (Matplotlib, dispersión de latitud y longitud). Imagen: 7_mapa_coordenadas.png. Qué muestra: la distribución espacial de los tickets según sus coordenadas. Qué se observa: [regiones con mayor densidad y zonas sin tickets].
Gráfico 8. Top 10 países (interactivo) (Bokeh, barras). Captura de pantalla del gráfico. Qué muestra: la misma información del gráfico 5, con herramientas de zoom, desplazamiento y un cuadro informativo al pasar el cursor. Qué se observa: [confirmar el ranking y mencionar la ventaja de la interactividad].
Gráfico 9. Tickets por mes (interactivo) (Bokeh, línea y puntos). Captura de pantalla del gráfico. Qué muestra: la serie mensual del gráfico 3 con valores exactos por mes al pasar el cursor. Qué se observa: [valores máximo y mínimo con su mes].
Exploración con PyGWalker. Captura de pantalla de la interfaz. Qué muestra: un entorno tipo Tableau para cruzar campos libremente. 
5. Conclusiones
Hallazgos principales
* El dataset contiene 2,330 tickets entre el 2 de enero de 2023 y el 12 de diciembre de 2023 (sobre los 911 registros con fecha de creación válida), atendidos por 8 agentes en 12 países.
* El estado predominante es Closed (50.34 %, 1,173 tickets) y la prioridad más frecuente es Low (51.16 %, 1,192 tickets).
* El volumen mensual muestra un comportamiento relativamente estable con fluctuaciones moderadas (entre 64 y 94 tickets por mes), con un pico en junio de 2023 (`2023-06`, con 94 tickets).
* El tiempo mediano de resolución es de 727.87 horas (aproximadamente 30.3 días) y el de primera respuesta de 0.08 horas (4.8 minutos).

Cumplimiento de SLA
El 86.65 % de los tickets (2,019 casos) cumplió el SLA de primera respuesta y el 66.39 % (1,547 casos) cumplió el SLA de resolución. Los incumplimientos de resolución (783 tickets, 33.61 %) se concentran en el grupo de primera línea (`1st line support` / nivel `Tier 1`, con el 78.03 % del total de violaciones), en la prioridad `Low` (51.60 %) y en los productos `Ready to use Software` (41.12 %) y `Custom software development` (30.78 %, siendo este último el que presenta la mayor tasa interna de incumplimiento con un 37.42 %). Esto sugiere una alta saturación operativa en el primer nivel de atención (que absorbe tres cuartas partes de toda la demanda) y una menor priorización o mayor complejidad técnica en los desarrollos a medida, lo que dilata los tiempos de cierre más allá del plazo comprometido.

Satisfacción del cliente
La satisfacción promedio es 3.51 sobre 5.0 (escala entera de 1 a 5, calculada sobre las 1,173 encuestas respondidas). El grupo mejor valorado es `1st line support` (promedio de 3.54) y el de menor valoración es `2nd line support` (promedio de 3.41). Los datos no muestran una relación lineal ni monótona relevante entre la satisfacción y el tiempo de resolución (r=0.0054; =-0.0250) ni con el número de interacciones del agente (r=0.0172; =-0.0329), por lo que la calificación del usuario responde a factores distintos a la duración o cantidad de mensajes del ticket.

Países y grupos destacados
Los países con más tickets son Germany (13.13 %, 306 tickets),Italy  (13.00 %, 303 tickets) y Poland (12.32 %, 287 tickets), que juntos representan el 38.45 % del total. Los grupos de agentes con mayor carga son `1st line support` (con el 75.97 % del volumen total, equivalente a 1,770 tickets), seguido por `2nd line support` (con el 24.03 %, 560 tickets).

Limitaciones
* Los datos con valores nulos (por ejemplo, encuestas no respondidas, presentes en el 49.66 % de los tickets) pueden sesgar los promedios de satisfacción, porque solo opina quien responde.
* Los tiempos negativos o inconsistentes se descartaron y pueden ocultar errores de registro en el sistema de origen (al igual que las marcas de tiempo que resultaron en `NaT` al estandarizar formatos de fecha).
* Las coordenadas se graficaron como dispersión simple, sin mapa base.
* El análisis es descriptivo: muestra asociaciones, no causas.

Trabajo futuro
* Predecir el incumplimiento de SLA o el tiempo de resolución con modelos de aprendizaje automático.
* Analizar los temas (`Topic`) más problemáticos y su relación con la satisfacción.
* Construir un dashboard interactivo (por ejemplo con Bokeh Server o Streamlit) para monitorear el servicio.
* Incorporar mapas geográficos reales para visualizar la distribución por país.

6. Bibliografía
Bokeh Development Team. (s. f.). Bokeh documentation. Recuperado el 28 de noviembre de 2026, de https://docs.bokeh.org/
Google. (s. f.). Colaboratory: Frequently asked questions. Recuperado el 28 de noviembre de 2026, de https://research.google.com/colaboratory/faq.html
Hunter, J. D. (2007). Matplotlib: A 2D graphics environment. Computing in Science & Engineering, 9(3), 90-95. https://doi.org/10.1109/MCSE.2007.55
Kanaries. (s. f.). PyGWalker documentation. Recuperado el 28 de noviembre de 2026, de https://docs.kanaries.net/pygwalker
Kanaries. (s. f.). PyGWalker [Código fuente]. GitHub. Recuperado el 28 de noviembre de 2026, de https://github.com/Kanaries/pygwalker
Matplotlib Development Team. (s. f.). Matplotlib documentation. Recuperado el 28 de noviembre de 2026, de https://matplotlib.org/stable/
McKinney, W. (2010). Data structures for statistical computing in Python. En S. van der Walt & J. Millman (Eds.), Proceedings of the 9th Python in Science Conference (pp. 56-61). https://doi.org/10.25080/Majora-92bf1922-00a
Python Software Foundation. (s. f.). sqlite3: DB-API 2.0 interface for SQLite databases. Recuperado el 28 de noviembre de 2026, de https://docs.python.org/3/library/sqlite3.html
SQLite. (s. f.). SQLite documentation. Recuperado el 28 de noviembre de 2026, de https://www.sqlite.org/docs.html
The pandas Development Team. (s. f.). pandas documentation. Recuperado el 28 de noviembre de 2026, de https://pandas.pydata.org/docs/
[Autor u organización del dataset]. ([Año o s. f.]). dssoporte.csv [Conjunto de datos]. Recuperado el 28 de noviembre de 2026, de [URL de la fuente del dataset]
Bokeh Development Team. (s. f.). Bokeh documentation. https://docs.bokeh.org/en/latest/
GitHub. (s. f.). GitHub documentation. https://docs.github.com/
Google. (s. f.). Google Colaboratory: Introduction to Colab. https://colab.research.google.com/notebooks/intro.ipynb
Hunter, J. D. (2007). Matplotlib: A 2D graphics environment. Computing in Science & Engineering, 9(3), 90–95. https://doi.org/10.1109/MCSE.2007.55
Kanaries. (s. f.). PyGWalker documentation. https://docs.kanaries.net/pygwalker
Matplotlib Development Team. (s. f.). Matplotlib documentation. https://matplotlib.org/stable/
McKinney, W. (2010). Data structures for statistical computing in Python. Proceedings of the 9th Python in Science Conference, 56–61. https://doi.org/10.25080/Majora-92bf1922-00a
pandas Development Team. (s. f.). pandas documentation. https://pandas.pydata.org/docs/
Software Freedom Conservancy. (s. f.). Git documentation. https://git-scm.com/doc
SQLite. (s. f.). SQLite documentation. https://www.sqlite.org/docs.html

https://drive.google.com/file/d/1JY-hCdWeAh-Kn-09VHNm8O0P4stkq812/view?usp=sharing
