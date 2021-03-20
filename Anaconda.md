# Anaconda

[Anaconda](https://www.anaconda.com/) es un manejador de paquetes y ambientes de Python de código abierto.
Anaconda se encarga de instalar, correr y actualizar de manera automatica paquetes de Python y sus depependencias, así como también para crear ambientes de python de manera muy sencilla.

En esta entrada de la wiki encontrarás algunos comandos básicos para su uso e informacion sobre como configurar Anaconda para que funcione adecuademente en tu cuenta del cluster. Si quieres aprender mas sobre su uso avanzado te recomendamos la [wiki oficial de Anaconda](https://docs.conda.io/projects/conda/en/latest/index.html).

>  :warning: No correr el comando `conda init`. Esto resultaria en un conflicto con tu configuracion personal de anaconda y el cluster.
Si ejecutas `conda init` (o ya lo habias ejecutado con anterioridad), es necesario eliminar las lineas que agregra este comendo a tu
.bashrc para usar el Anaconda del cluster. Favor de contactar al administrador en caso de que requieras ayuda.

>  :warning: Si deseas crear nuevos ambientes de Anaconda es necesario realizar una configuracion inicial para no saturar los discos del cluster. Mas de esto en esta wiki.

>  :warning: Es posible instalar Anaconda de manera independiente para tu uso personal (sin usar el anaconda del cluster), sin embargo, no es muy recomendado dado que una mala configuracion podria causar conflictos con la instalación y uso de FSL del cluster en tu cuenta.


## Usando anaconda en el cluster.

Para usar anaconda necesitas ejecutar en tu terminal el comando:

```
inb_anaconda_on
```

Este comando va habilitar el uso de anaconda para esa sesión de la terminal, por lo tanto será
necesario ejecutarlo para cada terminal nueva que abras. Está configurado así para que otros software
del cluster (FSL) no entré en conflicto con Anaconda.

Sabrás que anaconda está listo para usarse cuando veas que las nuevas lineas en tu terminal están antecedidas por *(base)*.
Esto implica que Anaconda está activo y que además te encuentras en el ambiente base de anaconda.

En este momento ya tienes activo el ambiente *(base)* de Anaconda con Python 3  con los paquetes más utilizados por la comunidad cientifica activo y corriendo en tu terminal :).

Para apagar Anaconda puedes cerrar la terminal activa o escribir:

```
inb_anaconda_off
```



## Ambientes de Anaconda
Un ambiente de Anaconda es un directorio que contiene una instalacion aislada de Python y paquetes puestos por el usuario. De esta forma puedes tener varios ambientes con diferentes versiones de python y/o paquetes de tal forma que no haya interferencia o conflicto entre ellos.

Una de las cosas mas utiles de Anaconda es que puedas crear tus propios ambientes de Python y puedas instalar los paquetes que requieras. Con anaconda puedes hacer todo esto sin necesidad de los permisos de superusuario que normalmente impide la instalacion de software en el cluster.

Ejecutar `inb_anaconda_on` va a activar el ambiente *(base)* de la instalacion de Anconda en el cluster. Este ambiente viene precargado con una Python 3 y buena cantidad de paquetes utilizados regularmente en la comunidad científica, muy probablemente todo lo que necesites pueda ser ejecutado desde este ambiente.

Para ver los ambientes que puedes utilizar (del cluster y tuyos) basta con escribir en la terminal
```
conda env list
```
Verás por default existe un segundo ambiente configurado en el cluster creado para el uso de [DiPy](https://dipy.org/) , el cual que es para el procesado de imágenes de difusión en Python.

Para activar un ambiente diferente al *(base)* requieres ejecutar en terminal el comnado:
```
conda activate nombre_del_ambiente_a_activar
```
donde cambias "nombre_del_ambiente_a_activar" por el ambiente a activar.


Si en el ambiente *(base)* de Anaconda hay paquetes que necesitas pero no están o quisieras tener, ha llegado la hora de que crees tu propio ambiente y le instales lo que requieras.

>  :warning: No es posible modificar los ambientes (base) y (dipy) del cluster, tratar de modificarlos de alguna manera lanzara un error de permisos.

### Configuracion inicial en tu cuenta para crear nuevos ambiente
Por default Anaconda crea los nuevos ambientes del usuario en su carpeta /home. Esto no es saludable para el cluster ya que ambientes muy pesados podrían entorpercerlo y afectar respaldos.

Para cambiar esto necesitamos hacer una configuracion sencilla en tu cuenta. Primero es necesario crees un nuevo folder donde quieras almacenar tus ambientes. La reglas del cluster indican que sea un folder de la carpeta /misc y de preferencia dentro de una carpeta con titulo nobackup. 

En una terminal nueva (que empiece en tu home) escribimos:
```
gedit .condarc
```
la cual abrira gedit con un nuevo archiuvo .condrac vacio. Continuacion pegaremos las siguientes lineas (cambiando "/misc/ruta/a/tu/folder/de/ambientes"  a la ruta del folder que acabas de crear) y le daremos Save
```
envs_dirs:
 - /misc/ruta/a/tu/folder/de/ambientes

env_prompt: ({name})
```
Con esto tendremos Anaconda listo para crear ambientes nuevos.

### Crear/eliminar ambientes nuevos
Para crear un ambiente nuevo de Anaconda escribimos en la terminal:
```
conda create -n myenv python
```
Sustituyendo "myenv" por el nombre que le queremos dar al ambiente. Este comando ba a crear un ambiente con python 3. Podemos especificar la version de python a instalar, como por ejemplo:
```
conda create -n myenvPython2 python=2.7
```
Crearia un nuevo ambiente *myenvPython2* con Python 2.7 instalado.


Para eliminar un ambiente ejecutamos
```
conda remove --name myenv --all
```
sustituyendo *myenv* con el nombre del ambiente a eliminar.


## Manejo de paquetes

Para ver que paquetes de python están en tu ambiente activo basta con escribir
```
conda list
```
Para instalar paquetes nuevos en el ambiente actual lo mas recomendado es hacerlo mediante los paquetes propios de anaconda, loc uales se van a encargar de isntalar todas las dependecias requeridas por este paquete. Esto lo podemos hacer con el comando:
```
conda install paquete
```
Cambiendo *paquete*, por el que vas a instalar.

Si por alguna razón el paquete que vas a instalar no se encuentra en los respositorios de Anaconda (y por lo tanto fallo el comando anterior), aún puedes instalarlo usando el clásico pip:
```
pip install paquete_raro
```
Sin embargo no es recomendado pues anaconda no podrá manejar adecuademente las dependencias de dicho paquete.




## Anaconda Navigator
Para una interfaz grafica de tus ambientes, sus paquetes y otras cosas que ofrece anaconda te recomendamos usar Anaconda Navigator. Para abrirlo solo requieres escribir en la terminal:
```
anaconda-navigator
```
