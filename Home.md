# Mineria de datos: Suicidios Estados Unidos
## Planteamiento del problema
La búsqueda de conocimiento sobre los posibles incentivos en la decisión del suicidio en Estados Unidos es un tema de gran importancia en el ámbito de la salud mental y la psicología. El suicidio es un problema de salud pública que afecta a un número significativo de personas en los Estados Unidos y en todo el mundo, que además, cada año aumentan sus cifras exponencialmente. Comprender los factores que pueden influir en la decisión de una persona de quitarse la vida es esencial para desarrollar estrategias efectivas de prevención y apoyo.

Esta investigación busca arrojar luz sobre los motivos subyacentes detrás de las decisiones suicidas y proporcionar información valiosa que pueda contribuir a la prevención del suicidio y a la mejora de los servicios de salud mental en Estados Unidos.
## Fuentes de datos
Para el desarrollo de esta práctica y con el objetivo de encontrar conocimiento en un conjunto de datos preseleccionado, se ha elegido como fuente principal, una base de datos del CDC sobre la mortalidad en Estados Unidos la cual se puede encontrar en el siguiente [enlace](https://www.kaggle.com/datasets/cdc/mortality). Cuenta con 10 archivos con mas de 1.500.000 registros en cada uno, están divididos por años y entre 2005 y 2015. 

Como segunda fuente de datos se ha utilizado una base de datos con los ratios de suicidio divididos por categorías en Estados Unidos en distintos años. La base de datos se encuentra en el siguiente [enlace](https://www.cdc.gov/nchs/pressroom/sosmap/suicide-mortality/suicide.htm).

Por ultimo hemos usado otra fuente de datos la cual guarda los ratios de desempleo de Estados Unidos en distintos años. Podemos encontrar esta fuente en el siguiente [enlace](https://www.kaggle.com/datasets/aniruddhasshirahatti/us-unemployment-dataset-2010-2020).

Una vez indicadas las fuentes de datos cabe recalcar que, como fuente principal usaremos la primera mientras que las otras dos seran usadas como enriquecimiento.

## Hipótesis
 - Dentro del conjunto de individuos cuya causa de muerte es el suicidio, se asocia la misma a un menor nivel educativo (escuela secundaria incompleta) entre los hombres, pero no entre las mujeres, para el período 2005-2015.

- La mayoría de los individuos cuya causa de muerte ha sido el suicidio tiende a tener un estado civil de divorciado, o viudo y tienden a ser varones, para el período 2005-2015. Por ello, afirmamos que la mayoría de individuos que se han suicidado son hombres, y dentro de ese campo la mayoría se ha divorciado o enviudado.

- La tasa de edad de los individuos blancos que se han suicidado aumenta, es decir, hay mayor cantidad de adultos que de jóvenes. Sin embargo, la gente no blanca en años de juventud se suicida más que en la mediana edad o la vejez.
## Entregables
- [Entregable 1: Recopilación de Información y Formulación de Hipótesis](https://drive.google.com/file/d/1aHq2ydr04wIRm_Wjq5P_hUbaeeaAeEvs/view?usp=sharing)
- [Entregable 2: Selección, Limpieza y Transformación](https://drive.google.com/file/d/1KrBr3vgSqmP5zvL3kUCcfomGvWA2M3At/view?usp=sharing)
- [Entregable 3: Minería de datos, Resultados y Conclusiones:](https://drive.google.com/file/d/18YjE9mkhNVdVAF9Z_g5RbXD0pDn4Z0J1/view?usp=drivesdk)
## Algoritmos
[Implementación de los algortimos](https://colab.research.google.com/drive/1Gu-41VWc-eTO4X0aPA3KbqrsmtSTzhJi?usp=sharing)
### K-MEANS
K-Means es un algoritmo de clustering utilizado en el aprendizaje automático y la minería de datos que agrupa datos en k clústeres definidos por la cercanía a los centroides de cada clúster. La selección del número de clústeres k es fundamental y se suelen acompañar con métodos como el codo para determinar el valor óptimo de k basándose en la distorsión y el coeficiente de silueta, que evalúan la cohesión y la separación de los clústeres, respectivamente.

Si nos fijamos en el colab, al aplicar K-Means con un PCA de dos componentes, se encontró que k=3 podría ser la configuración óptima. Sin embargo, el proceso fue demasiado largo, tomando cerca de 7 horas, y se observaron problemas como la superposición de clústeres en el conjunto de datos de los hombres y una mayor compactación en los de las mujeres. Esto indicó una variabilidad en la distribución de los datos que podría afectar la calidad del clustering. Además, las inconsistencias en una gráfica relacionada con los suicidios y el nivel de estudios plantearon dudas sobre la selección y el procesamiento de los datos. En conjunto, estos elementos llevaron a la conclusión de que, aunque K-Means parecía prometedor al principio, los problemas que nos ha dado a posteriori nos han hecho desechar la idea de utilizarlo
### DBSCAN
DBSCAN (Density-Based Spatial Clustering of Applications with Noise) es un algoritmo de clustering utilizado en el campo de machine learning y minería de datos. Su enfoque principal es identificar agrupamientos en conjuntos de datos basándose en la densidad de puntos. A diferencia de otros algoritmos de clustering, DBSCAN no requiere la especificación previa del número de clusters y puede identificar clusters de formas y tamaños irregulares.

El algoritmo funciona definiendo un "vecindario" alrededor de cada punto de datos y clasificando los puntos en base a su densidad local. Puntos que tienen suficientes vecinos dentro de un radio específico se consideran parte de un cluster, mientras que aquellos que están aislados se clasifican como ruido. Esto permite la detección de clusters de diferentes formas y tamaños, así como la identificación de puntos atípicos. DBSCAN es eficiente y robusto, pero su rendimiento puede depender de la elección adecuada de parámetros como el radio del vecindario y el número mínimo de puntos para formar un cluster.

Si observamos la implementación del algoritmo en el Colab encontramos primero el uso del elbow method para poder determinar que combinación es mas correcta. Como podemos observar encontramos una linea recta a lo cual no estamos acostumbrados. Viendo este resultado nos surgen dudas, si vemos los gráficos de los datos, nos fijamos en que la mayoría de nuestros datos son categóricos, y que la dispersion es nula, concluimos que la propia intersección de las dimensiones son clusters como tal, por lo que el DBScan no es capaz de realizar ninguna clusterizacion relevante. Podemos concluir que por la naturaleza de los datos y el funcionamiento del algoritmo este no es una propuesta correcta como solución.
### RANDOM FOREST
Random Forest es un algoritmo de aprendizaje supervisado que construye múltiples árboles de decisión durante el entrenamiento. Cada árbol se entrena con una muestra aleatoria del conjunto de datos y considera solo un subconjunto aleatorio de características en cada nodo de decisión. 

Durante la predicción, combina las salidas de los árboles para obtener un resultado final más robusto y preciso, lo que lo hace efectivo para clasificación y regresión. La aleatoriedad en la construcción de árboles reduce el sobreajuste y proporciona una evaluación de la importancia de las características.

En el desarrollo de la práctica se han rechazado los resultados proporcionados por los modelos de Random Forest debido a la naturaleza de los datos y a la incapacidad de extraer conocimiento de los mismos.
### KNN
K-Nearest Neighbors (KNN) es un algoritmo de aprendizaje supervisado utilizado para clasificación y regresión. La idea central de KNN es asignar una etiqueta o predecir un valor para un nuevo punto de datos basándose en las etiquetas de los puntos cercanos en el espacio de características. La "k" en KNN representa el número de vecinos más cercanos que se toman en cuenta. En clasificación, la etiqueta del nuevo punto se determina por mayoría de votos entre sus k vecinos más cercanos, mientras que en regresión, se calcula un promedio ponderado de los valores de los k vecinos para predecir el valor del nuevo punto. KNN es simple pero efectivo, y su rendimiento puede depender de la elección adecuada del valor de k y de la métrica de distancia utilizada, como la distancia euclidiana.
### Naive Bayes
Naive Bayes es un algoritmo de clasificación probabilístico basado en el teorema de Bayes. Se fundamenta en la suposición "ingenua" de independencia condicional entre las características, lo que significa que asume que cada característica contribuye de manera independiente a la probabilidad de pertenencia a una clase dada. A pesar de esta simplicidad, Naive Bayes ha demostrado ser efectivo en diversas aplicaciones, como clasificación de texto y filtrado de spam. 

El algoritmo calcula las probabilidades posteriores de pertenencia a cada clase para un dato dado y clasifica el dato según la clase con la probabilidad más alta. Aunque su suposición de independencia puede no ser siempre realista, Naive Bayes es computacionalmente eficiente y puede ser una opción poderosa en situaciones donde la ingenuidad no compromete significativamente el rendimiento.

### Árboles de Decisión

Se utilizan para realizar tareas de clasificación y regresión. El objetivo principal de los árboles de decisión es tomar decisiones basadas en datos. Pueden utilizarse tanto para problemas de clasificación como para problemas de regresión. En el caso de clasificación, el árbol asigna una etiqueta a una instancia, mientras que en regresión, predice un valor numérico.

Una de las principales ventajas de los árboles de decisión es su capacidad para ser interpretados de manera intuitiva. Los nodos del árbol representan decisiones basadas en características específicas, y las ramas representan las posibles salidas de esas decisiones. Esto facilita la comprensión de cómo se toman las decisiones.


## Manual de usuario
### Requisitos
1. Es necesario tener al menos 9 GB de memoria disponibles. Esto es debido al gran volumen de datos que vamos a utilizar.
2. Es requisito tener python instalado en la maquina donde vayamos a ejecutar el programa.
3. Es necesario tener Firefox instalado.
### Instalación
En primer lugar deberemos hacer un git clone o descargar el zip del repositorio:

`git clone https://github.com/CeliaDiaz17/Mineria.git`

Una vez clonado el repositorio o descomprimido el proyecto en la ruta deseada deberemos ejecutar el archivo config.ps1

`.\config.ps1` 

Tras esto el proyecto ya podrá ser ejecutado
### Descarga de los datos
Al ejecutar el programa se nos mostrar un menú con distintas opciones:

![image](https://github.com/CeliaDiaz17/Mineria/assets/91546966/62f48e9b-e450-4c07-ac2c-0e68ec39be4f)

La primera es para poder realizar la descarga de las fuentes de datos previamente mencionadas en esta documentación. Al seleccionar esta opción se nos mostrar otro menú con 3 opciones de descarga, una por cada fuente de datos:

![image](https://github.com/CeliaDiaz17/Mineria/assets/91546966/f12a2964-cecb-46d5-ac6c-d2dc88a0f7eb)

La descarga es automática, solo deberemos seleccionar cual de ellas queremos y esperar a que la descarga finalice, Ten en cuenta que debido a el volumen de datos la primera fuente de datos puede tardar mas de lo esperado.
### Procesamiento de los datos
Como hemos visto en la imagen 1, la segunda, tercera y cuarta opción están destinadas a la creación de las distintas capas de los datos siendo la capa raw las fuentes de datos con el menor procesamiento posible y la gold con los datos preparados directamente para el uso de los algoritmos de minería. 

Los tres menús siguen la misma lógica, al seleccionar la opción de la capa que deseamos crear podemos seleccionar a su vez que fuente de datos vamos a utilizar. Como ejemplo pondremos el menu de la capa raw:

![image](https://github.com/CeliaDiaz17/Mineria/assets/91546966/e10e0e88-086f-4843-aaa3-70a7dd043b26)

En el caso de la capa gold encontramos una peculiaridad. Tenemos una nueva opción, la unión de la segunda y tercera fuente de datos ya que es posible unirlas y transfórmalas en una única ficha de datos. Para poder seleccionar esta opción deberemos haber creado previamente las dos capas gold de las fuentes de datos a unir.

![image](https://github.com/CeliaDiaz17/Mineria/assets/91546966/bb071622-bf91-4ecf-9642-df3615fdacdc)

### Subida de datos
Como ultima opción del menú encontramos la subida de todas las capas a la bbdd de oracle la cual usaremos mas tarde en el colab. El menú nuevamente es simple e intuitivo, podemos seleccionar que capa en especifico deseamos subir. En este caso no trataremos los archivos por individual si no por capas, de esta forma si seleccionamos la opción de volcar los datos de la capa raw todos los archivos pertenecientes a esta capa serán subidos a la base de datos.

![image](https://github.com/CeliaDiaz17/Mineria/assets/91546966/408ded24-6dee-4568-9422-f1538a194622)

### Uso de los algoritmos
La ejecución de los algoritmos ha sido implementada en Google Colab al cual podemos acceder desde el siguiente [enlace](https://colab.research.google.com/drive/1Gu-41VWc-eTO4X0aPA3KbqrsmtSTzhJi#scrollTo=FG37wrqvynX7). 

