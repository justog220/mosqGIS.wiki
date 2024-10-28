# mosqGIS
**mosqGIS** es un pipeline para la extracción y análisis de datos geoespaciales e información de densidad de mosquitos en áreas urbanas, desarrollado en Python y diseñado siguiendo principios de ingeniería de software. Este proyecto permite el análisis de imágenes satelitales (Landsat 8) y datos provenientes de ovitrampas para generar matrices de clasificación de suelos, atracción y densidad de mosquitos, brindando información clave para el monitoreo de vectores de enfermedades como el dengue.

Características principales
- **Procesamiento de Imágenes Satelitales**: Usando imágenes de Landsat 8, mosqGIS clasifica áreas urbanas según parámetros específicos y relevantes para el análisis de hábitats de mosquitos.
- **Generación de Matrices**: Produce matrices de clasificación de suelo, atracción, y una matriz inicial de densidad de mosquitos.
- **Configurabilidad**: Los parámetros como la ruta de las imágenes y las áreas de recorte se configuran fácilmente, garantizando flexibilidad en la adaptación a diferentes regiones.
- **Escalabilidad Regional**: Si bien fue probado en Oro Verde, el pipeline puede ser implementado en otras áreas de interés.
