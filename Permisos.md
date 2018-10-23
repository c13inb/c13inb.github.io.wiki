## Ajuste de permisos para trabajos en el clúster

Es importante ajustar los permisos de los archivos que se van a mandar a procesar al clúster, especificando la capacidad de escribir y leer para el grupo y ademas que el grupo sea fmriuser o bioinfo. 

Para asignar el grupo, sea fmriuser o bioinfo a una carpeta, subcarpetas y los archivos que contenga se puede usar el comando:

    chown -R usuario:grupo carpeta/

> Nota:   
Puede ocurrir que no se pueda cambiar el grupo si no somos los dueños de la
carpeta en cuestión. Si es necesario ajustar el grupo y por alguna razón no
funciona el comando, el administrador del equipo en cuestión puede realizar el cambio.

En la terminal el comando para permitir escritura y lectura al grupo es:

     chmod -R g+rwx carpeta/

De modo gráfico se puede hacer como lo muestra el siguiente gif animado:

![Permisos](https://github.com/rcruces/C-13_wiki_demo/blob/master/imagenes/permisos.gif)
