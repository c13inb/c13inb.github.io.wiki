## ¿Qué es el Home?...

El home es un espacio que tiene cada usuario, es el lugar donde nos encontramos al iniciar sesión. Suele tener permisos de __escritura/lectura__ exclusivos para el usuario al que pertenece. Tambien en este espacio suelen residir los archivos de configuración exclusivos para el usuario.

## ¿Dónde esta?

En la estructura de los sistemas **Unix** suelen encontrarse en la dirección

     /home/usuario

Pero en el cluster del laboratorio, la ruta correcta es:

    /home/inb/usuario

Donde usuario es sustituido por el usuario en curso. Se puede acceder mediante

#### Ruta absoluta

     cd /home/inb/usuario

#### Ruta con "wildcard" (comodín)

    cd ~/

#### También nos podemos trasladar usando el comando cd sin argumentos

    cd

O sea, los tres formatos del comando **cd** tienen la misma función.

En el caso de los equipos que forma parte del clúster, el directorio home se encuentra fisicamente en el servidor central.




## Y... ¿que le pongo?

Es importate señalar  que debido a la configuración de [respaldo](./Cluster:-Respaldo-de-datos) y [almacenamiento](./Cluster:-Folder-almacenamiento-(misc)) del clúster es recomendable que en la carpeta home no se coloquen archivos de gran tamaño, dando preferencía a archivos como scripts, archivos de configuración, documentos. En el caso de quere guardar archivos que se consideren grandes y que no se deseen respaldar se puede recurrir al uso de la carpeta [temporal](./Cluster:-Folder-temporal-(tmp)) o una carpeta con el titulo nobackup (revisar [almacenamiento](./Cluster:-Folder-almacenamiento-(misc))).
