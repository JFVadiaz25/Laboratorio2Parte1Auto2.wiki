# Analisis del problema
##  Estructura dataset, cantidad de imágenes, distribución de clases y retos encontrados.

El dataset está estructurado en 3 capertas, las cual son: train, test y val. Cada una de estas con dos subcategorías: normal y neumonía. 
Hay un total de 5856 imágenes y su tipo de formato es .jpeg (Joint Photographic Experts Group), el cual es un estándar de compresión de imágenes digitales. Funciona con un algoritmo de compresión que permite reducir el tamaño de los archivos de imagen sin perder demasiada calidad visual. 
Por cada clase hay un número diferentes de imágenes, en la carpeta de train y test son más las imágenes de la clase neumonía, y en la carpeta val hay un balance. Encontrándonos que en train hay una diferencia de muestras entra las dos clases de 2534 y en test de 156. De esta manera podemos observar que podría haber un reto con el desbalance del dataset. 
En cuanto a la resolución de las imágenes, con un chequeo general visualizamos que hay una buena resolución y esto se respalda por la descripción misma del dataset, ya que como en esta se menciona; para el análisis de las radiografías de tórax, todas se sometieron a un control de calidad inicial, eliminando todas las imágenes de baja calidad o ilegibles.

<img width="383" height="492" alt="image" src="https://github.com/user-attachments/assets/95896804-346c-481c-98cd-0a9ec96658d8" />
