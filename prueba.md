# Investigación de las diferentes arquitecturas

## LeNet

**LeNet** es una de las primeras arquitecturas de redes neuronales convolucionales (CNN) y fue desarrollada por **Yann LeCun** a finales de los años 80 y principios de los 90.  
Su versión más conocida es **LeNet-5 (1998)**, que marcó un antes y un después en el reconocimiento automático de imágenes, especialmente en la lectura de dígitos escritos a mano (por ejemplo, los del dataset **MNIST**).

### 🧠 Arquitectura de LeNet-5

LeNet-5 tiene **7 capas entrenables**, sin contar la capa de entrada.  
Alterna **capas convolucionales**, de **pooling (submuestreo)** y **totalmente conectadas**.

| Capa | Tipo | Tamaño entrada | Tamaño salida | Descripción |
|------|------|----------------|----------------|--------------|
| 1 | Input | 32×32×1 | – | Imagen en escala de grises |
| 2 | C1 – Convolucional | 32×32×1 | 28×28×6 | 6 filtros 5×5, stride 1 |
| 3 | S2 – Subsampling (Promedio) | 28×28×6 | 14×14×6 | Pooling 2×2 |
| 4 | C3 – Convolucional | 14×14×6 | 10×10×16 | 16 filtros 5×5 |
| 5 | S4 – Subsampling (Promedio) | 10×10×16 | 5×5×16 | Pooling 2×2 |
| 6 | C5 – Convolucional / FC | 5×5×16 | 120 | Filtros 5×5, actúa como capa totalmente conectada |
| 7 | F6 – Fully Connected | 120 | 84 | Neuronas densas |
| 8 | Output | 84 | 10 | 10 clases (0–9) con softmax |

---

## AlexNet

**AlexNet** fue desarrollada por **Alex Krizhevsky, Ilya Sutskever y Geoffrey Hinton** en 2012.  
Ganó el concurso **ImageNet** ese año con una diferencia enorme respecto a sus competidores, marcando el inicio del uso masivo de las redes profundas (deep learning).

### ⚙️ Características principales

- Introduce **ReLU (Rectified Linear Unit)** como función de activación.  
- Usa **Dropout** para reducir el sobreajuste.  
- Aplica **Data Augmentation** (aumentar datos artificialmente).  
- Se entrena con **GPU**, permitiendo trabajar con millones de parámetros.

### 🧱 Arquitectura

| Capa | Tipo | Tamaño entrada | Tamaño salida | Descripción |
|------|------|----------------|----------------|--------------|
| 1 | Input | 227×227×3 | – | Imagen RGB |
| 2 | Conv1 | 227×227×3 | 55×55×96 | 96 filtros 11×11, stride 4 |
| 3 | MaxPool1 | 55×55×96 | 27×27×96 | Pooling 3×3, stride 2 |
| 4 | Conv2 | 27×27×96 | 27×27×256 | 256 filtros 5×5 |
| 5 | MaxPool2 | 27×27×256 | 13×13×256 | Pooling 3×3, stride 2 |
| 6 | Conv3 | 13×13×256 | 13×13×384 | 384 filtros 3×3 |
| 7 | Conv4 | 13×13×384 | 13×13×384 | 384 filtros 3×3 |
| 8 | Conv5 | 13×13×384 | 13×13×256 | 256 filtros 3×3 |
| 9 | MaxPool3 | 13×13×256 | 6×6×256 | Pooling 3×3, stride 2 |
| 10 | FC6 | 6×6×256 | 4096 | Capa totalmente conectada |
| 11 | FC7 | 4096 | 4096 | Capa totalmente conectada |
| 12 | FC8 | 4096 | 1000 | Salida para 1000 clases de ImageNet |

---

## VGGNet

**VGGNet**, desarrollada por el grupo **Visual Geometry Group (VGG)** de la Universidad de Oxford en 2014, buscó **profundizar las redes** manteniendo la simplicidad del diseño.

### 🔍 Características

- Uso sistemático de **convoluciones 3×3** y **pooling 2×2**.  
- La versión más conocida es **VGG-16**, con 16 capas de peso entrenable.  
- No introduce nuevos tipos de capas, solo aumenta la **profundidad**.

### 🧩 Arquitectura de VGG-16 (simplificada)

| Bloque | Capas | Filtros | Tamaño |
|---------|--------|---------|--------|
| 1 | 2 conv + 1 pool | 64 | 224×224 |
| 2 | 2 conv + 1 pool | 128 | 112×112 |
| 3 | 3 conv + 1 pool | 256 | 56×56 |
| 4 | 3 conv + 1 pool | 512 | 28×28 |
| 5 | 3 conv + 1 pool | 512 | 14×14 |
| 6 | FC (4096) | – | 7×7 |
| 7 | FC (4096) | – | – |
| 8 | Output (1000 clases) | – | – |

---

## ResNet

**ResNet (Residual Network)** fue propuesta por **Kaiming He et al.** en 2015 y resolvió el problema de **degradación de precisión** al aumentar la profundidad de las redes.

### ⚙️ Características

- Introduce los **bloques residuales (skip connections)**, que permiten saltar capas intermedias.  
- Permite redes de **más de 100 capas** sin pérdida de rendimiento.  
- Es la base de muchas arquitecturas modernas (ResNet-50, ResNet-101, etc.).

### 🔗 Estructura de un bloque residual

En lugar de aprender una función directa \( H(x) \), la red aprende una **corrección residual** \( F(x) = H(x) - x \).  
Por tanto, la salida del bloque es:

\[
y = F(x) + x
\]

### 🧱 Ejemplo: ResNet-50

- 50 capas en total  
- 1 capa inicial de convolución 7×7  
- 16 bloques residuales organizados en 4 etapas  
- Al final: promedio global + capa densa de salida (1000 clases)

---

## Comparación general

| Arquitectura | Año | Innovación clave | Profundidad típica | Uso común |
|---------------|-----|------------------|--------------------|------------|
| LeNet-5 | 1998 | Primer CNN práctico | 7 capas | Reconocimiento de dígitos |
| AlexNet | 2012 | ReLU, GPU, Dropout | 8 capas | ImageNet, visión general |
| VGGNet | 2014 | Conv. 3×3 profundas | 16–19 capas | Extracción de características |
| ResNet | 2015 | Bloques residuales | 50–152 capas | Clasificación y transferencia |

---

## 🧩 Conclusión

Cada arquitectura supuso un paso importante en la evolución de las redes convolucionales:

- **LeNet** estableció la base.  
- **AlexNet** popularizó las CNN y el uso de GPU.  
- **VGGNet** demostró el valor de la profundidad.  
- **ResNet** solucionó la degradación y abrió paso a redes aún más profundas.

