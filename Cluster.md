# CLUSTER 
El término clúster (del inglés cluster, "grupo" o "racimo") se aplica a los conjuntos o conglomerados de computadoras construidos mediante la utilización de hardwares comunes y que se comportan como si fuesen una única computadora.

## Organización de datos en el cluster 
Cómo y dónde se encuentran distribuidos los [datos cluster](https://github.com/rcruces/C-13_wiki_demo/wiki/Datos-Cluster). En qué carpetas se pueden realizar pruebas, intercambiar archivos, guardar datos o ponerlos disponibles para el uso en el clúster.



## Comandos básicos del cluster 
Principales comandos para monitorear los trabajos, eliminar trabajos con error,
revisar la carga del [Cluster](https://github.com/rcruces/C-13_wiki_demo/wiki/Cluster).


## Respaldo de datos 
En qué consisten los [[datos]] que se realizan al clúster, dónde se guardan y cómo pongo mis datos para que se respalden. 


## Errores del cluster 
Aquí se encuentran los principales [Errores del cluster](https://github.com/rcruces/C-13_wiki_demo/wiki/Errores-del-cluster) cuando los jobs no corren.


## Uso del clúster

Como usuarios del clúster es necesario considerar varios factores para una
buena ejecución de los trabajos que enviamos. La localización de los [datos en
el clúster](https://github.com/rcruces/C-13_wiki_demo/wiki/Datos-Cluster) los [permisos](https://github.com/rcruces/C-13_wiki_demo/wiki/Permisos) y el estado de las
colas de ejecución del clúster. 

### La manera más fácil de enviar un trabajo al cluster
Aunque la manera formal es utilizar [qsub](http://gridscheduler.sourceforge.net/htmlman/htmlman1/qsub.html), normalmente queremos que el comando que acabamos de escribir en la terminal se ejecute en el cluster, no en esta máquina. Para estos fines, nuestro amigo es ''fsl_sub''. Para usarlo, simplemente lo anteponemos a cualquier comando a ejecutar, con todo y los argumentos propios del comando a ejecutar. De manera general:

    fsl_sub <comando> [argumentos]

De esta forma, si queremos ejecutar el comando ''ls'' en el cluster, simplemente escribimos ''fsl_sub ls'', y si quisieramos argumetos, pondríamos, por ejemplo, ''fsl_sub ls -lart''.

''fsl_sub'' tiene varias opciones que controlan en qué sistema de colas va a correr nuestro trabajo, la prioridad del mismo, e incluso nos permite utilizar un archivo lleno de jobs para mandar como un //arreglo// al cluster. Quizás la opción más util es la de nombrar a nuestro job, que por defecto simplemente será bautizado con un aburrido número. Si hemos enviado a procesar los datos de 50 sujetos al cluster, por ejemplo, nos gustaría saber qué sujetos siguen en ejecución. Para ésto, usamos:

    fsl_sub -N <nombreDelJob>
  
por ejemplo: ''fsl_sub -N suj331 recon-all -all -subjid 331''. 
El identificador ''suj331'' aparecerá en la lista de jobs cuando usemos
''qstat''. Ojo, pues los nombres de jobs no pueden iniciar con un número.

Un ejemplo veloz para mandar a procesar a 5 sujetos en freesurfer:

    for suj in 301 302 303 304 305; do fsl_sub -N s${suj} recon-all -all -subjid $suj;done
  
en este ejemplo, cada job tiene la forma ''recon-all -all -subjid $suj'',
donde ''$suj'' toma el valor de 301 a 305. Estudia la sintaxis de fsl_sub
y trata de entender cómo se le hizo.


Para conocer el estado de las colas de ejecución se pueden usar los siguientes
comandos:

    qstat -f

Permite ver los trabajos en una lista de hosts con los slot's en uso   
__locales/clúster/disponibles__.

    qstat -u '*'

Permite ver todos los trabajos de todos los usuarios en ejecución

    qstat

Por si sólo muestra los trabajos del usuario que lo ejecuta

    qdel #

Permite borrar trabajos de la cola de ejecución, en este caso # se sustituye
por el número del trabajo que se quiere eliminar

    qdel -u usuario

Borra todos los trabajos del usuario.

### Si los trabajos no corren
Por favor revisa la [página donde se explican los posibles errores](?id=errorescluster)


#### Salir del clúster

Para correr trabajos de fsl en la máquina de manera local sin entrar al clúster
se puede usar el comando:

unset FSLPARALLEL



    Salir en este caso se refiere a que el uso de programas se hara de forma local sin mandarlos al clúster. Sin embargo el equipo seguira formando parte del clúster