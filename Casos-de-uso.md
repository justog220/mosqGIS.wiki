# **Requerimientos**

## **CU01: Cargar carpetas y rutas necesarias para el procesamiento de imágenes Landsat y datos de ovitrampas** 

### Información general 

**Descripción:** Permite al usuario cargar las imágenes satelitales Landsat 8 necesarias para el procesamiento, las imágenes no recortadas, la ruta del archivo del polígono y el archivo de datos de ovitrampas. Las imágenes Landsat 8 descomprimidas deben estar en una carpeta que contiene todas las bandas correspondientes. Además, el usuario deberá especificar la ruta de la carpeta para las imágenes no recortadas, la ruta del archivo de polígono, y la ruta del archivo de datos de ovitrampas.

**Nivel:** Sistema-Usuario

**Actor(es) Principales(es):**

* Usuario (Investigador o técnico de campo)

**Precondiciones:**

* El usuario debe haber descargado y descomprimido las imágenes Landsat 8 en una carpeta local.  
* El sistema debe tener los permisos necesarios para acceder a las carpetas de imágenes, archivo de polígono y archivo de datos de ovitrampas.  
* Las carpetas deben contener las bandas en formato compatible (GeoTIFF) y archivos de polígono en formato válido (ej. .shp).  
* El sistema debe ser capaz de manejar archivos de gran tamaño y diversos formatos de compresión (.zip, .tar, etc.).

**Postcondiciones:**

* Las bandas de imágenes satelitales, imágenes no recortadas, el archivo del polígono, y los datos de ovitrampas son cargados y están listos para el preprocesamiento.  
* Se informa al usuario en caso de que falten archivos o haya un error en la carga.

### Escenario principal

**Pasos:**

1. El usuario ejecuta el módulo, pasando como parámetros las rutas de la carpeta de imágenes Landsat 8, la carpeta de imágenes no recortadas, la ruta del archivo del polígono y la ruta del archivo de datos de ovitrampas.  
2. El sistema verifica que todas las rutas proporcionadas existan y que los archivos requeridos estén presentes.  
3. El sistema carga las bandas de imágenes, las imágenes no recortadas, el archivo del polígono y el archivo de datos de ovitrampas en memoria para su procesamiento posterior.  
4. El sistema notifica al usuario que las rutas y archivos han sido cargados correctamente.

### Flujo alternativos

**Nombre de flujo alternativo: Ingreso manual de la ruta**

**Descripción:** El usuario omite algún parámetro de las rutas y tiene la opción de ingresar manualmente las rutas faltantes.

**Pasos:**

1. El sistema solicita al usuario que ingrese las rutas manualmente.  
2. El usuario escribe las rutas de las carpetas de imágenes, del archivo del polígono y del archivo de datos de ovitrampas.  
3. El sistema valida las rutas como en el flujo principal.

### Flujos de excepción 

**Nombre de flujo de excepción: Error de ruta**

**Descripción:** Alguna de las rutas proporcionadas por el usuario no es válida o no contiene los archivos necesarios.

**Pasos:**

1. El sistema detecta que una o más rutas no son válidas o que faltan archivos.  
2. El sistema muestra un mensaje de error y finaliza su ejecución.

**Nombre de flujo de excepción: Archivos faltantes o corruptos**

**Descripción:** Si alguna carpeta o archivo comprimido no contiene los archivos necesarios o está corrupto, el sistema muestra un mensaje de error y solicita un nuevo archivo.

**Pasos**:

1. El sistema detecta que faltan archivos, o que alguno está corrupto.  
2. El sistema muestra un mensaje de error y solicita al usuario que provea un nuevo archivo o carpeta.

## **CU02: Recortar imágenes con polígono definido**

### Información general 

**Descripción:** Permite al usuario recortar las imágenes satelitales utilizando un polígono previamente definido, y emplea GDALwarp para realizar el recorte. El usuario pasa la ruta al archivo que contiene el polígono en formato shapefile como un parámetro al sistema.

**Objetivo:** Recortar imágenes satelitales a partir de un polígono previamente definido.

**Nivel:** Sistema

**Actor(es) Principal(es):**

* Usuario

**Precondiciones:**

* Las imágenes Landsat están cargadas y disponibles (CU01).  
* El usuario ha definido y almacenado previamente un archivo de polígono en un formato compatible (ej. .shp, .geojson)  
* GDAL debe estar instalado en el entorno de ejecución del módulo.  
* El sistema tiene acceso a la ruta donde se encuentra el archivo del polígono.

**Postcondiciones:**

* Las imágenes son recortadas al área de interés definida por el polígono y están listas para el análisis posterior.

**Restricciones:**

* El sistema aceptará archivos con formato .shp  
* El área definida por el polígono no debe exceder los límites geográficos de las imágenes Landsat 8

**Reglas de negocio:**

* Los polígonos deben tener coordenadas en el sistema de referencia WGS84 para evitar errores en el recorte.  
* Debe usarse herramientas y bibliotecas de código abierto (como GDAL)

### Escenario principal

**Pasos:**

1. El usuario ejecuta el módulo pasando como parámetro la ruta al archivo que contiene el polígono en formato shapefile.  
2. El sistema valida que la ruta es correcta y que el archivo tiene el formato esperado.  
3. El sistema ejecuta GDALwarp para recortar las imágenes satelitales utilizando el polígono proporcionado.  
4. El recorte se realiza con éxito y el sistema guarda las imágenes recortadas en una carpeta específica dentro de la especificada en CU01.

### Flujo alternativos 

**Nombre de flujo alternativo: Ingreso manual de la ruta**

**Descripción:** El usuario omite el parámetro de la ruta y tiene la opción de ingresar manualmente la ruta.

**Pasos:**

4. El sistema solicita al usuario que ingrese la ruta manualmente.  
5. El usuario escribe la ruta de la carpeta de imágenes.  
6. El sistema valida la ruta como en el flujo principal.

### Flujos de excepción 

**Nombre de flujo de excepción: Error en la salida de GDALwarp (polígono fuera de los límites)**

**Descripción:** GDALwarp detecta que el polígono proporcionado está fuera del área cubierta por las imágenes satelitales.

**Pasos:**

1. El sistema recibe la salida de error de GDALwarp indicando que el polígono está fuera de los límites de las imágenes.  
2. El sistema muestra un mensaje de error al usuario con los detalles proporcionados por GDALwarp.  
3. El sistema termina su ejecución.

**Nombre de flujo de excepción: Error de ruta o formato (polígono fuera de los límites)**

**Descripción:** La ruta no es válida o el archivo no tiene el formato correcto.

**Pasos:**

1. El sistema detecta que la ruta es incorrecta o que el archivo del polígono tiene un formato incorrecto.  
2. El sistema muestra un mensaje indicando el problema.  
3. Termina la ejecución.

## **CU03: Cálculo de un Índice Genérico**

### Información general 
**Descripción:** Este caso de uso permite al usuario calcular un índice espectral sobre imágenes satelitales, utilizando diferentes fórmulas para generar índices como NDVI, NDWI, NDBI, NDBAI, NDMI, entre otros. El cálculo del índice dependerá de las bandas seleccionadas de la imagen, y el resultado será una imagen de salida con los valores calculados y su correspondiente matriz.

**Nivel:** Sistema

**Actor(es) Principales(es):**

* Sistema

**Precondiciones:**

* El sistema tiene acceso a las bandas de las imágenes satelitales necesarias.

**Postcondiciones:**

* El índice calculado se genera como una nueva matriz que puede ser visualizada y almacenada.  
* La matriz de salida se guarda para análisis posteriores.

**Restricciones:**

* Las imágenes deben estar en formato TIFF

**Reglas de negocios:**

* Debe ser eficiente para imágenes grandes o con alta resolución.

### Escenario principal 

**Pasos:**

1. El sistema selecciona las bandas necesarias de una imagen.  
2. El sistema realiza el cálculo del índice utilizando las fórmulas correspondientes.  
3. El sistema guarda la matriz de salida en el formato especificado.

### Flujos de excepción 

**Nombre de flujo de excepción: Imágenes no válidas**  
**Descripción:** Se intenta realizar el cálculo de índice con una imágen no válida.  
**Pasos:** 

1. El sistema detecta un error  
2. Se notifica al usuario y se termina el proceso

### Extensiones

* **Extensión para NDVI**  
  * El sistema utiliza la fórmula para el NDVI  
* **Extensión para NDWI**  
  * El sistema utiliza la fórmula para el NDWI  
* **Extensión para NDBAI**  
  * El sistema utiliza la fórmula para el NDBAI  
* **Extensión para NDMI**  
  * El sistema utiliza la fórmula para el NDMI

## **CU05: Clasificar Clases de Suelo** 

### Información general 

**Descripción:** El sistema clasifica los píxeles de las imágenes satelitales según las clases de suelo utilizando los índices espectrales previamente calculados. 

**Objetivo:** Clasificar los píxeles de las imágenes en diferentes clases de suelo (agua, vegetación, urbanización, etc) y generar una matriz de salida. 

**Nivel:** Sistema

**Actor(es) Principales(es):**

* Sistema

**Precondiciones:**

* Los índices espectrales (NDWI, NDBI, etc.) deben estar previamente calculados.  
* Las imágenes satelitales han sido recortadas con el polígono definido. 

**Postcondiciones:**

* El sistema genera una matriz que clasifica los píxeles de la imágen según las clases de suelo. 

**Restricciones:**

* Solo se aceptan imágenes satelitales en formatos específicos y los índices espectrales deben estar en un rango normalizado.

**Reglas de negocios:**

* Para la clasificación de clases del tipo de vegetación en base al NDVI se consideran tres clases: 1)Suelo expuesto, 2\) Vegetación baja, 3\) Vegetación alta;  las cuales se etiquetaron con el siguiente criterio: 


| Tipo | Rango |
| :---- | :---- |
| Suelo expuesto | 0.0 \- 0.25 |
| Vegetación baja | 0.25 \- 0.4 |
| Vegetación alta | \> 0.4 |

### Escenario principal 

**Pasos:**

1. El sistema accede a los índices espectrales previamente calculados.  
2. El sistema aplica un algoritmo de clasificación para categorizar los píxeles.  
3. Los píxeles de la imágen se asignan a diferentes clases de suelo.   
4. El sistema genera y almacena la matriz de clasificación resultante.

### Flujos de excepción

**Nombre de flujo de excepción:** Faltan índices espectrales.   
**Descripción:** Los índices necesarios para la clasificación no están disponibles o son incorrectos.   
**Pasos:**

1. El sistema detecta la ausencia de los índices necesarios.   
2. Se muestra un mensaje de error al usuario, indicando la falta de índices para la clasificación.  
3. El proceso se interrumpe hasta que los índices estén proporcionados correctamente. 

## **CU06: Mostrar y retornar la clasificación de suelo.**  

### Información general 

**Descripción:** Este caso de uso permite al sistema mostrar visualmente la clasificación de suelo generada a partir de las imágenes procesadas y retornar la matriz de clasificación al flujo principal.

**Objetivo:** Proporcionar a los usuarios una representación visual clara de la clasificación de suelo y retornar la matriz de clasificación para su uso posterior en el pipeline.

**Nivel:** Sistema

**Actor(es) Principales(es):**

* Sistema

**Precondiciones:**

* Se ha completado el cálculo de la clasificación de suelo.  
* La clasificación de suelo se encuentra en memoria en un formato que el sistema puede procesar.

**Postcondiciones:**

* La clasificación de suelo se muestra visualmente en la interfaz del usuario.  
* La matriz de clasificación de suelo se retorno al flujo principal del pipeline

**Regla de negocios:**

* El sistema debe retornar la matriz de clasificación para su uso posterior en otros módulos del pipeline.  
* La visualización debe realizarse utilizando una paleta de colores estándar.


**Restricciones:**

* La matriz retornada estará en un formato compatible con otros módulos (array de NumPy)

### Escenario principal 

**Pasos:**

1. El sistema accede a la clasificación de suelo previamente generada.  
2. El sistema visualiza la clasificación de suelo utilizando una paleta de colores que representa las diferentes clases de suelo.  
3. El sistema retorna la matriz de clasificación de suelo al flujo principal.

## **CU07: Clasificación de Urbanización** 

### Información general 

**Descripción:** Permite clasificar los píxeles correspondientes a áreas urbanizadas y no urbanizadas utilizando los índices espectrales calculados previamente (NDBI, NDBAI y NDMI) junto con un algoritmo de K-Means que produce dos clusters.

**Objetivo:** Clasificar los píxeles en áreas urbanizadas y no urbanizadas.

**Nivel:** Sistema.

**Actor(es) Principales(es):**

* Usuario

**Precondiciones:**

* Los índices espectrales han sido calculados (CU03)  
* Las imágenes satelitales han sido preprocesadas (CU01 y CU02).

**Postcondiciones:**

* Los píxeles han sido clasificados en áreas urbanizadas y no urbanizadas utilizando K-means.  
* El usuario puede visualizar la imágen de la clasificación.  
* Se retorna la matriz de clasificación.

**Regla de negocios:**

* La clasificación debe realizarse utilizando dos clusters.

**Restricciones:**

* El tiempo de procesamiento no debe ser excesivo.

### Escenario principal 

**Pasos:**

1. Comienza la solicitud de clasificación de áreas urbanizadas.  
2. El sistema carga los índices espectrales previamente calculados.  
3. El sistema aplica el algoritmo de K-means para agrupar los píxeles en las dos categorías.  
4. El sistema muestra una imagen de la clasificación.  
5. El sistema retorna una matriz con la clasificación.

### Flujos de excepción 

**Nombre de flujo de excepción: Error en el cálculo de K-means**  
**Descripción:** El sistema encuentra un error al ejecutar el algoritmo de K-means.  
**Pasos:**

1. El sistema muestra un mensaje de error indicando que no pudo realizar la clasificación de urbanización.  
2. El sistema finaliza su ejecución.

## **CU08: Calcular Campo de Atracción** 

### Información general 

**Descripción:** El sistema calcula el campo de atracción para las áreas urbanizadas, utilizando la fórmula específica para definir la influencia de las zonas urbanas en el entorno circundante. 

**Objetivo:** Generar una matriz que represente el campo de atracción basado en la clasificación de las áreas urbanizadas. 

**Nivel:** Sistema 

**Actor(es) Principales(es):**

* Sistema

**Precondiciones:**

* La clasificación de las áreas urbanizadas debe estar completa.  
* Los índices espectrales necesarios para la clasificación deben estar calculados. 

**Postcondiciones:**

* Se genera y guarda correctamente una matriz que contiene el campo de atracción de las áreas urbanas.


**Regla de negocios**

* La fórmula específica para el cálculo del campo de atracción debe estar documentada y ser consistente con los objetivos del modelo geomático. 

### Escenario principal

**Pasos:**

1. El sistema toma como entrada la matriz de clasificación de urbanización.  
2. El sistema aplica la fórmula específica para calcular el campo de atracción.  
3. El sistema genera una matriz que representa el campo de atracción basado en los resultados de la clasificación.  
4. El sistema guarda la matriz de atracción en un archivo en el formato especificado.

### Flujos de excepción

**Nombre de flujo de excepción:** Error en la clasificación de urbanización.  
**Descripción:** El sistema no puede calcular el campo de atracción porque la clasificación de urbanización no está disponible o está incompleta.   
**Pasos:**

1. El sistema detecta que la clasificación de urbanización no está disponible o está incompleta.   
2. El sistema muestra un mensaje de error al usuario indicando que la clasificación de urbanización debe estar completa antes de calcular el campo de atracción.   
3. El sistema aborta el proceso de cálculo hasta que se complete la clasificación. 

## **CU09: Generación de Mapa de Densidad Inicial de Mosquitos** 

### Información general 

**Descripción:** Permite al usuario generar un mapa de densidad inicial de mosquitos utilizando datos de coordenadas geográficas (latitud y longitud) y la cantidad de huevos por ovitrampa. El sistema crea un mapa geoespacial a partir de un archivo CSV generado previamente por el usuario, y la matriz resultante se guarda como salida.

**Objetivo:** Generar una matriz de densidad de mosquitos a partir de datos de ovitrampas en un CSV. 

**Nivel:** Usuario-Sistema. 

**Actor(es) Principales(es):**

* Usuario: proporciona el archivo CSV.  
* Sistema: procesa los datos del CSV y genera la matriz. 

**Precondiciones:**

* El archivo CSV con los datos de ovitrampas debe existir y estar accesible en una ubicación que el sistema pueda leer. 

**Postcondiciones:**

* El sistema genera y guarda correctamente la matriz de densidad de mosquitos. 

**Regla de negocios**

* El archivo CSV debe contener columnas con las coordenadas (latitud, longitud) y el número de huevos.   
* La matriz generada debe corresponder con las coordenadas de las ovitrampas.

**Restricciones**

* El formato del archivo CSV debe ser estrictamente validado. 


### Escenario principal 

**Pasos:**

1. EL usuario carga un archivo CSV con las coordenadas y el número de huevos de las ovitrampas.  
2. El sistema valida el formato del archivo.  
3. EL sistema lee los datos del archivo CSV.  
4. El sistema genera una matriz de densidad de mosquitos basada en las coordenadas y la densidad de huevos.   
5. El sistema guarda la matriz de densidad de un archivo. 

### Flujos de excepción 

**Nombre de flujo de excepción:** Archivo CSV vacío o con datos faltantes.   
**Descripción:** El usuario carga un archivo CSV sin datos o con datos faltantes (por ejemplo, columnas faltantes).  
**Pasos:**

1. El sistema detecta que el archivo CSV está incompleto.   
2. El sistema notifica al usuario que el archivo está incompleto y solicita otro archivo. 

## **CU10: Gestión de Rutas de Bandas Espectrales**

### Información general 

**Descripción:** Este caso de uso describe cómo un usuario gestiona las rutas de las bandas espectrales en una carpeta de imágenes recortadas.

**Objetivo:** Facilitar la carga, obtención y establecimiento de rutas para las bandas espectrales.

**Nivel:** Usuario-Sistema. 

**Actor(es) Principales(es):**

* Sistema

**Precondiciones:**

* El usuario tiene acceso al sistema donde se gestiona la información de las bandas espectrales.  
* La carpeta de imágenes recortadas existe y contiene archivos de bandas espectrales en formato `.TIF`.

**Postcondiciones:**

* Las rutas de las bandas espectrales son cargadas y almacenadas correctamente.  
* El usuario puede acceder y modificar las rutas de las bandas espectrales según sea necesario.

**Regla de negocios**

* Las rutas de las bandas deben corresponder a archivos `.TIF` presentes en la carpeta especificada.  
* El sistema debe manejar adecuadamente la ausencia de archivos de bandas espectrales y notificar al usuario.

### Escenario principal 

**Pasos:**

1. El usuario crea una instancia de la herramienta de gestión de rutas de bandas espectrales, proporcionando la ruta de la carpeta de imágenes recortadas.  
2. El sistema inicializa la herramienta y ejecuta un proceso para cargar las rutas de las bandas espectrales, buscando archivos en la carpeta especificada.  
3. El usuario solicita la ruta de una banda específica para su análisis.  
4. El usuario puede modificar la ruta de una banda específica si lo desea.  
5. El usuario verifica que la nueva ruta se haya establecido correctamente.

### Flujos de excepción 

**Nombre de flujo de excepción: No se encuentran archivos de bandas espectrales**  
**Descripción:** El sistema no puede continuar porque no se encontraron archivos de bandas espectrales en la carpeta especificada.  
**Pasos:**

1. Durante el proceso de carga, el sistema no encuentra archivos `.TIF` correspondientes.  
2. El sistema notifica al usuario que no se encontraron archivos de bandas.  
3. El sistema finaliza la ejecución.