# Carga de datos

Para poder entrenar un modelo de deep learning (CNN) en nuestro caso, primero hay que hacer una correcta carga de datos. Como hemos mencionado anteriormente en este proyecto estamos manejando el dataset de kaggle "Chest X-Ray Images (Pneumonia)" el cual pesa aprox 2GB. 
Aunque no es un dataset de un tamaño exagerado, es también necesario hacer una buena carga para el entrenamiento del modelo, para que esto no se relentice y el procesamiento sea malo existe la herramienta DataLoader. 

Un DataLoader es una herramienta que facilita la carga, organización y procesamiento eficiente de datos durante el entrenamiento de modelos de aprendizaje profundo.

## ¿Qué es un DataLoader en PyTorch/TensorFlow y cuál es su función?

En PyTorch, DataLoader es una clase integrada que proporciona una forma eficiente y flexible de cargar datos en un modelo para entrenamiento o inferencia. Es especialmente útil para gestionar grandes conjuntos de datos que no caben en la memoria, así como para realizar el preprocesamiento y la ampliación de datos. Basado en (https://how.dev/answers/what-is-pytorch-dataloader)

En TensorFlow, los cargadores de datos se crean mediante la API de datos de TensorFlow (tf.data). Permiten la lectura y el procesamiento eficientes de datos de diversas fuentes, como archivos, bases de datos o incluso transmisiones en tiempo real. Basado en (https://www.scaler.com/topics/tensorflow/tf-data/)

## ¿Cómo se relaciona el batch_size con el DataLoader y con el proceso de optimización?

El parámetro batch_size determina cuántas muestras se procesan simultáneamente antes de realizar una actualización de los pesos del modelo. 
* Un batch_size grande produce estimaciones más estables del gradiente, aunque requiere más memoria y puede ralentizar el entrenamiento.
* Un batch_size pequeño introduce más ruido en el gradiente, lo que a veces ayuda al modelo a escapar de mínimos locales, pero puede hacer el entrenamiento menos estable.

Este influye directamente en el rendimiento computacional y la estabilidad del entrenamiento.

## Implementación y prueba del dataLoader 

En este paso se implementa el DataLoader, el cual tiene como función organizar, procesar y alimentar las imágenes al modelo durante el entrenamiento.
A diferencia de PyTorch, TensorFlow utiliza la clase tf.data.Dataset, que se puede crear fácilmente mediante la función tf.keras.utils.image_dataset_from_directory().

Primero, se definen las rutas del dataset que contiene tres subconjuntos: entrenamiento (train), validación (val) y prueba (test).
Cada carpeta contiene dos clases: NORMAL y PNEUMONIA.

Luego se especifican los parámetros:

batch_size = 32 → cantidad de imágenes que el modelo procesa por iteración.
img_size = (180, 180) → tamaño al que se redimensionan todas las imágenes.
Se crean tres datasets (train_ds, val_ds, test_ds) que permiten cargar automáticamente las imágenes, asignarles etiquetas y prepararlas para el modelo.
Finalmente, se muestra un lote de 9 imágenes del conjunto de entrenamiento para verificar que la carga fue correcta y que las etiquetas coinciden con las clases detectadas (NORMAL y PNEUMONIA).

Este paso garantiza que los datos estén correctamente estructurados y listos para entrenar la red neuronal.

### Verificaciones iniciales por lotes 
<img width="689" height="694" alt="image" src="https://github.com/user-attachments/assets/1067d1bf-ea92-48e7-b58d-f26651800c5a" />

