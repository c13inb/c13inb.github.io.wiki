
En principio la carpeta __/misc__ que se encuentra en la raiz de todos los
equipos. En esta carpeta se encuentran carpetas con los nombres de los equipos
y por lo tanto con acceso a cada uno de ellos.

Por ejemplo la carpeta __/misc/tanner__ se encuentra fisicamente en el equipo
__tanner__, pero se encuentra disponible en cualquier equipo que forme parte
del clúster.

Dentro de estas carpetas se encuentran directorios que pertenecen a los
usuarios designados a usar ese espacio del equipo.

Es muy importante que los usuarios graben sus datos a procesar y sus resultados en alguna carpeta dentro de __/misc__ utilizando la siguiente nomenclatura:

       /misc/__host__/__usuario__

donde __host__ es el nombre de la máquina que físicamente tiene el disco duro. Se recomienda que sea la que normalmente se usa físicamente. Ejemplos son tournoux, fourier, tanner, etc. Nombrando la carpeta __usuario__ facilitamos la tarea de saber cuántos datos tiene cada persona en el cluster.

> Por favor, solo se puede utilizar la carpeta __/misc__ en el equipo que se te ha asignado. Si por alguna razón el disco esta lleno. Es posible usar temporalmente otro equipo, mientras que se reporta el problema al administrador del sistema.

## Crear una carpeta
Una vez que cuenten con Usuario/Contraseña podran crear solo una carpeta en el equipo asignado si cuentan con los permisos necesarios, el procedimiento es el siguiente:

       mkdir /misc/nombre_del_equipo/tu_usuario

### Carpeta nobackup
Si tiene archivos muy grandes que no requieran de respaldo, es recomedable crear una carpeta dentro de su carpeta /misc con el nombre *nobackup*. Esta carpeta podra ser vista por el resto del folder pero no se realizará backup de ella misma, facilitando la carga de trabajo del cluster en general.

## Disponibilidad de datos en el clúster
Ya que el trabajo en el clúster requiere que los datos se encuentre accesibles
para cualquier equipo que pueda llevar a cabo la tarea en cuestión. Los datos
deben ser colocados en carpetas que se monten en todos los equipos.  

Para saber cuánto espacio libre hay en todos los equipos, basta abrir una terminal y escribir:

     df -h


Otra carpeta que permite el acceso a todos los equipos del clúster y por lo tanto es posible mandar trabajos al cluster, es la carpeta __/misc/pruebas/__ creada para usarse, como su nombre lo indica, en pruebas que se manden al clúster.
