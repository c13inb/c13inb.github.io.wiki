* [FSL]:  FMRIB Software Library*

**ToDo** Falta mayor descripción sobre FSL, (qué hace y para qué se usa)

## Manejo de versión de FSL

Primero debes definir la versión de FSL que utilizarás. La versión por default es la 4, pero tenemos la posibilidad de utilizar la versión 5. Decide por una y siempre realiza todos tus análisis en ella.

### Cambio de versión de FSL

Para cambiar la versión de FSL se pueden usar alias dentro de una terminal en nuestra sesión.

La combinación de teclas para el acceso directo a la terminal es:

    Ctrl+Alt+t

Esto abre una ventana en nuestra sesión gráfica actual. En ella está definido por default FSL 5. Para cambiar a FSL 6.0.2 el alias a usar es:

    fsl602

A su vez para regresar a que FSL 4 se usa:

    fsl4

Para versiones específicas existen los siguientes alias:
```
fsl506
fsl509
fsl511
fsl4
```


### Cambiar a FSL 5 por default

Si lo que deseamos es mantener FSL 5 como la versión determinada, necesitamos modificar el archivo __.bashrc__ este es el archivo que maneja nuestras configuraciones. Podemos modificarlo con

    gedit ~/.bahsrc

A este archivo es necesario agregar al final

    export FSL5_SETUP_FILE=/home/inb/lconcha/fmrilab_software/tools/setup_fsl5
    source $FSL5_SETUP_FILE

Así cada vez que iniciemos sesión el FSL predeterminado será el __FSL 5__.

## Correr trabajo localmente

En el caso que se necesite correr un trabajo fuera del clúster, es necesario quitar la variable __FSLPARALLEL__ esto funciona en la terminal dónde se deshabilita y es ahí dónde el comando __fsl__ se debe utilizar.

     unset FSLPARALLEL

## Herramientas contenidas en FSL
+ [FEAT](./FEAT)
+ [BET](./FSL:-Brain-extraction-tool-BET)
+ [Melodic](./FSL:-Melodic)


## Algunos tips del uso de FSL

+ [Región de Interés: fslroi](./FSL:-ROI): Extrae una región de interés (ROI region of interest) de una imagen.
+ [Mapas cuantitativos: fslstats](./FSL:-Stats): Extraer valores de un mapa cuantitativo.
+ [Reorientar imágenes](./FSL:-Reorientar-imágenes): Para visualizar las imágenes de forma habitual.
+ [Quitar volúmenes de un archivo niffti](./FSL:-Quitar-volumen-NIFFTI)
+ [Transformar una máscara](./FSL:-Transformar-máscara) (espacio estándar-atlas) al espacio del sujeto (fMRI).
