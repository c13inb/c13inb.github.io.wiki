# Módulos
Los [módulos](https://modules.readthedocs.io/en/latest/) son una herramienta que permite personalizar el software disponible al usuario en una sesión de su terminal mediante archivos de módulos. 

Los archivos de módulo contienen rutas de carpetas y variables de entorno que se agregan al PATH cuando se manda a llamar dicho módulo. Esto permite tener un buen control de las librerías activas en una sesión para evitar conflictos (o al menos tener mejor control) entre las paqueterías de software activas en una misma sesión.

## Uso básico

Hay dos comandos principales para utilizar módulos:

- `module avail` : Muestra la lista de software/módules disponibles.

- `module load <module>`: Activa el modulo en el ambiente actual.


Por ejemplo, en una terminal nueva escribir el comando `module avail` nos arroja la lista de módulos de don clusterio:

[[images/module_avail.png]]

Como ejemplo activaremos el módulo de mrtrix con `module load mrtrix`. Si volvemos a enliastar los modulos veremos ahora está activo:

[[images/module_load_mrtrix.png]]

Podemos activar varios módulos en una misma linea. Por ejemplo para agregar fsl y brkraw a nuestra sesión actial podriamos escribir `module load fsl brkraw`.

[[images/module_load_fsl_brkraw.png]]

Por default, si solo escribimos el nombre del modulo se carga la última versión disponible. Podemos especificar la versión a cargar del algún módulo ecribiendo su nombre/versión. Por ejemplo, para cargar una versión anterior de afni podriamos utilizar 'module load afni/22.2.04 '. 

[[images/module_load_afni.png]]

Tip: El autocomplentar con tabulador funciona en los módulos!

## Otros comandos:
- `module list`: Enlista los móduclos actualmente activos en la sesión.
- `module unload <module>`: Desactiva un módulo de la sesión actual.
- `module purge`: Desactiva todos los módulos de la sesión actual.

- `module av`: Alias de module avail.
- `module add`: Alias de modulo load.
- `module rm`: Alias de modulo unload.