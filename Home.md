Information Retrieval
Base de Datos II - Proyecto 02
Integrantes
Espinoza Herrera, Marcela
Sandoval Huamaní, Adrian
Guillén Rodriguez, Fernando
Lindo Peña, Ximena Nicolle
Introducción
Objetivo del Proyecto
El objetivo principal de esta primera parte del proyecto es construir un sistema de búsqueda y recuperación de información eficiente y efectivo utilizando un índice invertido para documentos de texto. Este índice invertido permitirá realizar búsquedas rápidas y precisas sobre una colección de datos textuales de gran tamaño. La construcción del índice incluye el preprocesamiento de datos, la tokenización, el filtrado de stopwords y la reducción de palabras mediante stemming. Al culminar esta primera fase con éxito, se establecerá una base sólida para la segunda parte del proyecto, que se enfocará en la implementación de una estructura multidimensional para la búsqueda eficiente de imágenes y audio, optimizando así un sistema de recomendación integral.

Descripción del dominio de datos y la importancia de aplicar indexación
El dominio de datos utilizado en este proyecto consiste en un conjunto de canciones de Spotify, que incluye información tanto textual como no textual. Los campos textuales incluyen el nombre de la pista, el artista, las letras, el nombre del álbum, el nombre de la lista de reproducción, el género, el subgénero y el idioma. Los campos no textuales incluyen métricas como la popularidad de la pista, el ID del álbum, la fecha de lanzamiento del álbum, el ID de la lista de reproducción, así como características de audio como la capacidad de baile, la energía, la clave, la sonoridad, el modo, la habla, la acústica, la instrumentalidad, la vivacidad, la valencia, el tempo y la duración en milisegundos.

La indexación es crucial en este contexto debido a la gran cantidad de datos textuales y la necesidad de realizar búsquedas eficientes y precisas. Sin un índice adecuado, buscar información relevante en un gran volumen de datos sería extremadamente lento y poco práctico. El uso de un índice invertido permite acceder rápidamente a los documentos que contienen los términos de consulta, mejorando significativamente el rendimiento de las búsquedas y proporcionando resultados más precisos. Además, la indexación nos ayuda a gestionar y consultar de manera eficiente los datos textuales, permitiendo realizar búsquedas precisas basadas en el campo "text", que es la concatenación de todos los campos textuales. Esto mejora la relevancia y precisión de los resultados de búsqueda al enfocarse en el contenido textual de las canciones.