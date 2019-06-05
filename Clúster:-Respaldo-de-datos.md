Los respaldos se realizan periodicamente, preferentemente en horarios que no coincidan con el uso del clúster.

En general los datos que se tienen en `home` (/home/inb/usuarios) y los que se encuentran en `misc` de todas las máquinas, son el objetivo principal del sistema de respaldo. Lo mejor para los directorios de la carpeta [home](https://computernewage.com/2015/06/14/el-arbol-de-directorios-de-linux-al-detalle-que-contiene-cada-carpeta/#home) es no utilizarlo para archivos de grandes dimensiones. Por el contrario, en la carpeta
`/misc/equipo` se pueden colocar los datos que se esten usando en los análisis.

En el respaldo se exceptuan los datos  que se encuentran en la carpeta `tmp`, los archivos en la carpeta `Virtual Box` y los archivos contenidos en carpeta con nombre `nobackup`, `TMP`, `tmp`, o `temporal`. Tampoco se respalda `Dropbox`.

**Es crucial que la carpeta a respaldar tenga los permisos adecuados**, que deben ser `o=rX`, esto es, todo el mundo (`o`) debe poder leer los archivos (`r`), y poder ejecutar (entrar a) las subcarpetas (`X`, [en mayúscula es para carpetas, en minúscula es para archivos. No se requiere que los archivos sean ejecutables, pero sí las carpetas]). Si la carpeta no tiene los permisos adecuados, no se va a respaldar! Insisto: la causa número uno de que un respaldo no se haga es porque no tiene los permisos adecuados. Como el sistema de respaldos no es el más profesional del mundo, **no recibirás ninguna notificación en caso de un respaldo fallido**. Es tu responsabilidad revisar los respaldos. De hecho, esto ni siquiera puede considerarse un error, sino una protección de la privacidad de tus datos. Si tú haces un archivo no visible para otros, entonces el respaldo no puede ni debe accederlo para su copia. No te confíes de que el default sea que tus archivos sean leíbles por todos, porque esto casi nunca sucede así.

### Revisa tus respaldos!
Es importante que periódicamente revises que tus respaldos sí se estén haciendo. Localiza algún archivo que hayas generado la semana pasada, por ejemplo, y búscalo en los respaldos.

## Cómo revisar fácilmente tus respaldos:
Utilliza el script `inb_find_my_files_not_backed_up.sh`.
Por ejemplo, para buscar si tengo archivos en mi HOME que no se están respaldando por cuestión de permisos:
```
inb_find_my_files_not_backed_up.sh homes
```
Y si quiero revisar en `/misc/mansfield`, entonces el comando es:
```
inb_find_my_files_not_backed_up.sh mansfield
```

### Dónde están los respaldos
Las computadoras del C13 pueden ver los respaldos, que están en `/misc/sesamo/datos` (para los datos) y en `/misc/sesamo/inb` (para los homes). Las otras computadoras no pueden.

### DICOM'S

En el caso de los archivos [__DICOM__](http://es.wikipedia.org/wiki/DICOM) se habilitará una carpeta en `/misc/sesamo` para colocar estos archivos en formato [TAR](./Bash:-Comprimir) comprimido.  Además es una buena práctica que estos datos se guarden en DVD's manteniéndolos en un formato externo. Los archivos crudos del resonador son los archivos más valiosos del fmrilab. Cuídalos!

### Datos antiguos

Para los datos que fueron procesados con mucha aterioridad y no estén actualmente en uso, es recomendable que se compriman y se guarden en DVD's para poder ser removidos de los discos que están activos en el clúster y, si es posible, hasta de los respaldos en los dispositivos [NAS](http://es.wikipedia.org/wiki/Network-attached_storage).

*[DICOM]: Digital Imaging and Communication in Medicine*

*[NAS]: Network Attached Storage*
