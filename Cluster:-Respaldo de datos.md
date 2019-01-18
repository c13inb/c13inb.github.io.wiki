Los respaldos se realizan periodicamente, preferentemente en horarios que no coincidan con el uso del clúster. 

En general los datos que se tienen en `home` (/home/inb/usuarios) y los que se encuentran en `misc` de todas las maquinas, son el objetivo principal del sistema de respaldo. Lo mejor para los directorios de la carpeta [/home](https://computernewage.com/2015/06/14/el-arbol-de-directorios-de-linux-al-detalle-que-contiene-cada-carpeta/#home) es no utilizarlo para archivos de grandes dimensiones. Por el contrario en la carpeta
`/misc/equipo` se pueden colocar los datos que se esten usando en los análisis. 

en el respaldo se exceptuan los datos  que se encuentran en la carpeta __tmp__, los archivos en la carpeta __Virtual Box__y los archivos contenidos en carpeta con nombre __nobackup__.
### DICOM'S

En el caso de los archivos [__DICOM__](http://es.wikipedia.org/wiki/DICOM) se habilitara una carpeta en DROBO01 para colocar estos archivos en formato [TAR](./Bash:-Comprimir) comprimido.  Ademas es una buena practica que estos datos se guarden en DVD's manteniendolos en un
formato externo.

### Datos antiguos 

Para los datos que ya tienen tiempo que han sido procesados y no esten en uso, es recomendable que se compriman y se guarden en DVD's para poder ser removidos de los discos que estan activos en el clúster y si es posible hasta de los
respaldos en los dispositivos [NAS](http://es.wikipedia.org/wiki/Network-attached_storage).



*[DICOM]: Digital Imaging and Communication in Medicine*

*[NAS]: Network Attached Storage*
