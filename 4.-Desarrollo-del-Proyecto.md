## Carga y exploración de datos

Se cargaron los datasets utilizando `pandas.read_csv()` para el archivo CSV y `sqlite3` junto con `pandas.read_sql_query()` para la base de datos.

## Transformación y combinación

Para realizar análisis conjunto, se unificaron las columnas del dataset relacional y el CSV, renombrando atributos y concatenando ambos DataFrames. Esta fusión permitió realizar análisis agregados más robustos.

## Filtrado

Se generó un dataset final que incluye únicamente los pacientes con niveles de glucosa mayores a 140, valor que representa un posible umbral clínico de atención. Este dataset final fue exportado como `final_dataset.csv`.

## Exportación

El archivo `final_dataset.csv` representa el resultado procesado del análisis combinado y se incluye en la carpeta `datasets/` del repositorio.
