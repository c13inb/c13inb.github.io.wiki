Los respaldos se realizan periodicamente, preferentemente en horarios que no coincidan con el uso del clúster.

En general los datos que se tienen en `home` (/home/inb/usuarios) y los que se encuentran en `misc` de todas las máquinas, son el objetivo principal del sistema de respaldo. Lo mejor para los directorios de la carpeta [home](https://computernewage.com/2015/06/14/el-arbol-de-directorios-de-linux-al-detalle-que-contiene-cada-carpeta/#home) es no utilizarlo para archivos de grandes dimensiones. Por el contrario, en la carpeta
`/misc/equipo` se pueden colocar los datos que se esten usando en los análisis.

En el respaldo se exceptuan los datos  que se encuentran en la carpeta `tmp`, los archivos en la carpeta `Virtual Box` y los archivos contenidos en carpeta con nombre `nobackup`, `TMP`, `tmp`, o `temporal`. Tampoco se respalda `Dropbox`.

### DICOM'S

En el caso de los archivos [__DICOM__](http://es.wikipedia.org/wiki/DICOM) se habilitará una carpeta en `/misc/sesamo` para colocar estos archivos en formato [TAR](./Bash:-Comprimir) comprimido.  Además es una buena práctica que estos datos se guarden en DVD's manteniéndolos en un formato externo. Los archivos crudos del resonador son los archivos más valiosos del fmrilab. Cuídalos!

### Datos antiguos

Para los datos que fueron procesados con mucha aterioridad y no estén actualmente en uso, es recomendable que se compriman y se guarden en DVD's para poder ser removidos de los discos que están activos en el clúster y, si es posible, hasta de los respaldos en los dispositivos [NAS](http://es.wikipedia.org/wiki/Network-attached_storage).

*[DICOM]: Digital Imaging and Communication in Medicine*

*[NAS]: Network Attached Storage*
