# NeumoNet 
Este proyecto fue desarrollado por Leon Arboleda, Sara Manco, Sara Marín, Juan Pablo Giraldo, Camila Roa y Juan Felipe Vanegas.
Tiene como objetivo crear un modelo de red neuronal convolucional (CNN) capaz de clasificar radiografías de tórax en dos categorías: neumonía y normal.

La arquitectura implementada está basada en una Mini-ResNet personalizada entrenada con PyTorch, buscando ofrecer un enfoque eficiente y reproducible para el apoyo al diagnóstico médico mediante el análisis automatizado de imágenes.

El modelo fue entrenado con un conjunto de imágenes clasificadas en dos categorías principales:

*  Normal

*  Neumonía

La arquitectura utilizada es una Red Residual (ResNet personalizada) optimizada con técnicas de regularización y control de sobreajuste.

Descripción Técnica

* Framework: PyTorch

* Lenguaje: Python

* Entrenamiento: GPU (CUDA) disponible

* Tamaño de lote (batch size): 32

* Optimizador: Adam

* Función de pérdida: CrossEntropyLoss

* Métricas: Accuracy, Precision, Recall, F1-score


***
En esta sección se encuentra el flujo de la información y análisis que se realizó para este laboratorio. 

La wiki está organizada de tal manera que cuenta con los apartados pedidos en la guía y los añadidos para tener un adecuado flujo. 

1. Análisis del problema
* Exploración del data set y retos encontrados

2. Concepto e implementación del DataLoader 

3. Diseño de la arquitectura CNN 
* Investigación de las diferentes arquitecturas 
* Arquitecturas seleccionadas y justificación
 

4. Compilación y entrenamiento del modelo

5.  Evaluación de resultados
* Evaluación del modelo en el conjunto de prueba

6. Sistema RAG
