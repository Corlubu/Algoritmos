# 📘 Entre Algoritmos, Redes Neuronales y Aprendizaje Automático

**Repositorio oficial del código fuente y recursos prácticos del libro.**
*Autor: Juan Cordovilla*

Bienvenido al repositorio oficial del libro *"Entre Algoritmos, Redes Neuronales y Aprendizaje Automático"*. Este espacio (referenciado en el **Apéndice F** del libro) contiene todas las implementaciones en Python, visualizaciones y simulaciones discutidas a lo largo de los capítulos. 

El objetivo de este repositorio es que la teoría cobre vida. Te invito a clonar este código, alterar los hiperparámetros, romper las redes neuronales y volver a construirlas. El verdadero aprendizaje de la Inteligencia Artificial ocurre en la experimentación.

---

## 🗂️ Estructura del Repositorio

Los scripts están organizados en orden alfabético, por ejemplo para los capítulos del libro, se tiene:

### 🔸 Capítulo 3: Aprendizaje Automático Clásico
* `Paradigmas_ML.py` - Simulación visual de regresión, clustering y aprendizaje por refuerzo.
* `RandomForest.py` - Implementación completa de un Random Forest.
* `analisisComp.py` - Análisis de Componentes Principales (PCA) paso a paso.

### 🔸 Capítulo 4: Ética y Sesgos en ML
* `BiasAudit.py` - Auditoría completa de sesgos en un dataset demográfico.
* `Privacidad_Diferencial.py` - Simulación de inyección de ruido estadístico.
* `Consentimiento.py` - Sistema simulado de consentimiento informado para modelos de ML.

### 🔸 Capítulo 5: Redes Neuronales Artificiales
* `Backpropagation.py` - Implementación del algoritmo desde cero.
* `Dropout.py` - Implementación conceptual de regularización por Dropout.
* `Adam.py` y `Learning.py` - Optimizadores modernos y learning rate schedules.
* `Aprox_Universal.py` - Análisis del Teorema de Capacidad de Aproximación Universal.

### 🔸 Capítulo 6: Arquitecturas Especializadas
* `ResNet.py` - Implementación de un bloque convolucional residual.
* `LSTM.py` - Implementación de una red recurrente desde cero.
* `MultiHead.py` - Mecanismo de atención Multi-Cabeza (Transformers).
* `Arquitectura_Hibrida.py` - Fusión de CNN y Transformer.
* `DCGAN.py` - Red Generativa Adversaria para MNIST.
* `Comparativa.py` y `Eficiencia.py` - Análisis de rendimiento y complejidad computacional.

### 🔸 Capítulo 7: Procesamiento del Lenguaje Natural (NLP)
* `Word2Vec.py` - Implementación de Skip-gram y resolución de analogías.
* `Embeddings.py` - Análisis comparativo de embeddings.
* `Bert.py` y `GPT2.py` - Implementaciones simplificadas con Hugging Face.
* `Sentimientos.py` - Pipeline completo de análisis en tiempo real.

### 🔸 Capítulos 8 y 10: Visión por Computador e Implicaciones Sociales
* `Unet.py` - Arquitectura de segmentación semántica médica.
* `AlgorithmicImpactAssessment.py` - Framework de evaluación de impacto de Canadá.
* `NYCBiasAudit.py` - Auditoría regulatoria (Ley LL144 de Nueva York).

---

## ⚙️ Requisitos e Instalación

Para ejecutar estos scripts en tu máquina local, necesitarás tener instalado **Python 3.8+**. Se recomienda encarecidamente utilizar un entorno virtual (`conda` o `venv`).

1. Clona este repositorio:
   ```bash
   git clone [https://github.com/tu-usuario/libro-algoritmos-ia.git](https://github.com/tu-usuario/libro-algoritmos-ia.git)
   cd libro-algoritmos-ia
Instala las dependencias necesarias:

Bash

pip install -r requirements.txt
Las librerías principales utilizadas incluyen numpy, pandas, matplotlib, scikit-learn, torch (PyTorch) y transformers (Hugging Face).

🚀 Uso en Google Colab
Si no deseas instalar nada en tu computadora, la mayoría de estos scripts pueden ser copiados y pegados directamente en un entorno de Google Colab, el cual proporciona acceso gratuito a GPUs para los algoritmos más pesados (como el entrenamiento de la DCGAN o los Transformers).

📄 Licencia
Este código se distribuye bajo la licencia MIT. Eres libre de utilizarlo, modificarlo y distribuirlo para tus propios proyectos personales, académicos o comerciales, siempre y cuando se mantenga el reconocimiento al autor original.

***

### 💡 Dos consejos finales de mi parte para tu repositorio:

1. **El archivo `requirements.txt`:** Asegúrate de crear un archivo de texto plano llamado `requirements.txt` en tu repositorio que contenga solo esto:
   ```text
   numpy
   pandas
   matplotlib
   scikit-learn
   torch
   torchvision
   transformers
   tqdm
