## Versiones de FSL 
Primero que nada, define la versión que vas a utilizar.
La versión por default es 4, pero tenemos la posibilidad de utilizar la [[fsl|versión 5]]. Decide por una, y siempre realiza todos tus análisis en una de ellas!.


## FEAT para un diseño por bloques 
Aquí podrás encontrar cómo utilizar la [herramienta Feat]() de fsl.


## FEAT alto nivel (segundo y tercer nivel) 
En esta sección se describe cómo hacer un [Análisis de alto nivel](https://github.com/rcruces/C-13_wiki_demo/wiki/Análisis-de-alto-nivel) con sus diferentes opciones.

## FEAT render highres 
En este apartado podrás aprender a fusionar una imagen funcional o anatómica base con un mapa estadístico; todo a través del uso del comando [FEAT render highres](https://github.com/rcruces/C-13_wiki_demo/wiki/Feat-render-highres).

## Ejemplo sin GUI
Aqui aprenderas a [[engañar]] a FSL.

## ¿Que hay dentro de la carpeta FEAT? 
Descripción breve de los [archivos dentro de una carpeta FEAT](https://github.com/rcruces/C-13_wiki_demo/wiki/Archivos-dentro-de-un-carpeta-FEAT)

## FEATQuery 
Con esta herramienta puedes analizar el flujo de [cambio de la señal BOLD]() en una región específica y obtener su porcentaje de cambio en relación a una condición experimental en particular. Se puede realizar en un solo voxel o en una máscara (sin importar el espacio en el que está registrada).

## Intersección 
Este análisis te permite encontrar las [regiones en común](https://github.com/rcruces/C-13_wiki_demo/wiki/Regiones-en-común) entre dos categorías o contrastes de interés (ej.  A > B  +  C > B = intersección AC > B).

## Melodic 
Herramienta de análisis de componentes independientes (ICA).
Utilizado para descomponer un único o múltiples conjuntos de datos 4D en diferentes componentes espaciales y temporales. Usualmente utilizado en secuencias de "resting-state". [Indicaciones para utilizar Melodic]()

## Dual Regression
Este análisis es utilizado para identificar de manera individual en los sujetos los mapas espaciales y cursos temporales asociados (componenetes), que fueron generados con un análisis ICA para multiples sujetos. 