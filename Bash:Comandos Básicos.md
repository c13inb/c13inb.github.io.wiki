#Comandos Básicos de Bash

Bash es un interprete de comandos que viene por defecto en los sistemas **Linux
y Mac**.  Como su nombre lo indica este programa interpreta ordenes que el
sistema operativo llevará a cabo. Permite un control de las tareas comunes del
sistema y es de gran utilidad para la automatización de tareas.  Sin embargo
dado que el **shell bash** requiere el manejo fluido comandos, la curva de
aprendizaje suele ser lenta. Con la intención de facilitar su uso aquí se
listan los comandos mas comunes para las tareas cotidianas y que son la base
para el trabajo con **bash**.</markdown> Si te interesa, [[http://es.wikipedia.org/wiki/Comandos_Bash|aquí]] hay una lista más amplia. <markdown> 

## Consideraciones generales

* Bash diferencia entre minúsculas y mayúsculas. 

* Cuando un comando incluye argumentos suele separarlos con un espacio del comando y van precedidos por un guión. Esta organización es extensiva a casi todos los
comandos en bash. Aunque en ocasiones los comandos pueden no llevar guión.

* Los comandos aquí mencionados dependen de los [[permisos]] de archivo y
 directorios que se ejecuten, ejecutandose unicamente en los directorios y archivos donde tengamos permiso.

## man 

Uno de los comandos mas importantes es **man**. 

Ya que este comando cuando se usa antes de casi cualquier otro comando presenta una
resumen de las funciones del comando, así como los argumentos disponibles para
el comando e incluso ejemplos. 

     man ls

## ls = list

Enlista los archivos y directorios que se encuentran en el directorio actual,
una forma de uso es la siguiente:

     ls -alh

El comando puede usar argumentos que en general llevan un espacio con respecto
al comando y van precedidos por un guión . En este caso los argumentos son :

-a
:     argumento que lista todos los archivos, incluso los archivos ocultos
-l
:     el listado lo hará en formato extenso, esto incluye varias características  
   de los archivos
-h
:      que los valores de tamaño se representen en formato legible para el humano

Para saber mas prueba el comando [man](#man) antes del **ls**.

## cd  = change directory

Este comando  permite el cambio de directorio, acepta rutas relativas y rutas absolutas.

##### Rutas completas

    cd /home/usuario
    cd /media/myusb

##### Rutas a absolutas

    cd ~/    # Cambia al directorio home
    cd ../   # Cambiar al directorio superior

Para navegar con el comando cd, es necesario conocer la estructura del sistema,
en especial durante el envío de trabajos al clúster la
[disponibilidad](?id=datos) de los datos es muy importante.


## mkdir = make directory
 
Para crear un directorio se usa el comando **mkdir** seguido del nombre que
recibe el directorio, si se usan espacios en el nombre estos deben de llevar un
símbolo de escape (\\), de lo contrario se crearan tantos directorios como
palabras separadas le sigan al comando **mkdir**

    mkdir midirectorio

Crea un directorio  con el nombre **midirectorio**

    mkdir mi directorio

Crea un directorio **mi** y otro llamado **directorio**

    mkdir mi\ directorio

Creará un directorio con el nombre **"mi directorio"**.

## rm = remove

**rm** es un comando importante y poderoso que se debe usar con cuidado. Puede
usar comodines como __*__ y __?__ lo que permite borrar archivos que coincidan con un
patrón. 

##### Esta línea borrara el archivo miarchivo.txt

    rm miarchivo.txt

##### Esta línea borrara todos los archivos que terminen con la extensión **txt**.

    rm *.txt


> **PRECAUCIÓN**   
>  Este comando no permite el borrado de directorios por si mismo
(ver [rmdir](#rmdir)), a menos que se use el argumento **-r**, que permite
borrar recursivamente los archivos al interior del directorio y el directorio.
Además si se usa la opción **-f** se fuerza el borrado de todos los archivos y
evita la participación del usuario.  Además el borrado con este comando es casi
permanente, a diferencia del borrado en la interfaz gráfica donde los archivos
se mueven al directorio **Trash**.

## mv = move

Este comando permite mover archivos de locación y se puede usar para renombrar
archivos (suele usarse mas que el comando rename).

##### Mueve miarchivo.txt al directorio Documentos

    mv miarchivo.txt Documentos/

##### Cambia el nombre de miarchivo.txt a otroarchivo.txt

    mv miarchivo.txt otroarchivo.txt

## cp copy

Para copiar archivos se usa el comando **cp**, este comando también acepta
comodines, rutas relativas y rutas absolutas.

##### Copiar un archivo a Documentos

    cp  miarchivo.txt ~/Documentos/

##### Crea una copia del archivo miarchivo.txt con el nombre otroarchivo.txt

    mv miarchivo.txt otroarchivo.txt

##### Copia miarchivo.txt al directorio home

    cp miarchivo.txt /home/usuario/

## rmdir = remove directory

Permite borrar directorios, sin embargo no puede hacerlo cuando el directorio
no esta vacío.  Su uso:

      rmdir mydirectorio
  
## & 

El & (ampersand) es una indicación que se escribe al final de un comando para poder continuar escribiendo dentro de la terminal. Por ejemplo:

display 

[[images/imagen.png]] 

&

Abrira la imagen y se podrá continuar trabajando en la terminal.

## which
Muestra donde se encuentra algún archivo

      $ which dcm2nii
        /usr/bin/dcm2nii


## Carácteres especiales
Para navergar o listar los archivos puedes utilizar un punto o dos puntos:

       ./ en este directorio
      ../ en el directorio de arriba
      ../.. dos directorios arriba
      ../../.. etc etc.

Tratar de no usar espacios para los nombres de tus archivos y hay que tener cuidado con las diagonales // 

