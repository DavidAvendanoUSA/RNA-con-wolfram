# ¿Qué es una Red Neuronal Artificial (RNA)?
una Red NeuronalArtificial es un modelo computacional inspirado en la estructura y funcionamiento del cerebro humano. Las RNAs están compuestas por nodos interconectados, llamados neuronas, organizados en capas. Cada capa entradas,
las procesa, y transmite los resultados a la siguiente capa. Este procesamiento se realiza mediante funciones matemáticas que simulan la activación de las neuronas biológicas.
# Componentes Principales de una RNA:
1. Neuronas: Unidades básicas de procesamiento. Cada neurona recibe una entrada, realiza un cálculo basado en un conjunto de pesosy funciones de activación, y produce una salida.
2. Pesos: Parámetros ajustables que determinan la influencia de una entrada sobre una neurona. Durante el entrenamiento, los pesos se modifican para minimizar el errorentre las predicciones de la red y los valores reales.
3. Capas: Conjunto de neuronas. Las RNAs típicamente tienen una capa de entrada, varias capas ocultas, y una capa de salida.
4. Función de Activación: Función matemática que transforma la entrada de la neurona en una salida. Popularmente se utilizan funciones corno la sigmoid, ReLU, y softrnax.
5. Algoritmo de Entrenamiento: Método para ajustar los pesos de la red, comúnmente mediante retropropagación, que calcula el gradiente del errory ajusta los pesos para reducirlo.
# Funcionamiento del Código:
1. Definición de Entradas: El código comienza definiendo las combinaciones de entradas binarias (Cl., 1.), que representan los posibles estados de dos variables de entrada en las puertas lógicas.
2. Entrenamiento de Redes Neuronales:
- ANDGate:
	- Se entrena una red neuronal para simular la función lógica AND. La función AND devuelve 1 solo cuando ambas entradas son 1.
	- La red consiste en una capa lineal seguida de una función de activación sigmoid, que transforma las salidas de la capa lineal para que estén entre Oy 1.
	- Durante el entrenamiento, la red ajusta sus pesos para predecir correctamente la salida correspondiente a cada combinación de entrada.
- OR Gate
	- Similar a la compuerta AND, la red OR se entrena para predecir la salida de la función lógica OR, que devuelve 1 si al menos una de las entradas es 1.
	- Utiliza la misma estructura de red que la compuerta AND.
- XOR Gate:
	-  La compuerta XOR es más compleja porque su salida es 1 solo si las entradas son diferentes. Esto requiere una red con más capacidad para capturar relaciones no lineales.
	-  Se utiliza una red con dos capas ocultas, lo que permite modelar la complejidad de la función XOR.
3. Evaluación de Resultados:
	- Después de entrenar cada red, el código evalúa las redes para todas las combinaciones de entrada definidas.
	-  Los resultados se comparan con los valores esperados (salida real) para cada función lógica.
	-  Se presentan en formato de tabla para facilitar la comparación.
