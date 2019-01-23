* [FSL]:  FMRIB Software Library*

**ToDo** Falta mayor descripción sobre FSL, (qué hace y qué para que usa?)



## Manjero de versión de FSL

Primero que nada, define la versión que vas a utilizar.
La versión por default es 4, pero tenemos la posibilidad de utilizar la [[fsl|versión 5]]. Decide por una, y siempre realiza todos tus análisis en una de ellas!.

### Cambio de versión de FSL

Para cambiar la versión de FSL se pueden usar alias dentro de una terminal en nuestra sesión.

La combinación de teclas para el acceso directo a la terminal es:

    Ctrl+Alt+t

Esto abre una ventana en nuestra sesión gráfica actual. En ella esta definido por default FSL 4. Para cambiar a FSL 5 el alias a usar es:

    fsl5

A su vez para regresar a que FSL 4 se usa:

    fsl4

### Cambiar a FSL 5 por default

Si lo que deseamos es mantener FSL 5 como la versión determinada, necesitamos modificar el archivo __.bashrc__ este es el archivo que maneja nuestras configuraciones. Podemos modificarlo con

    gedit ~/.bahsrc

A este archivo es necesario agregar al final

    export FSL5_SETUP_FILE=/home/inb/lconcha/fmrilab_software/tools/setup_fsl5
    source $FSL5_SETUP_FILE

Así cada vez que iniciemos sesión el FSL predeterminado será el __FSL 5__.



## Algunos tips del Uso de FSL

### [Registro y normalización](?id=registration)
Cómo registrar imágenes de un mismo sujeto, y entre sujetos.
**NOTA** Esto es de FEAT maybe

### [Región de Interés: fslroi](?id=fslroi)
Extrae una región de interés (ROI region of interest) de una imagen.

### Extraer valores de un mapa cuantitativo
Vamos a ver cómo se usa [fslstats|fslstats]().

### [Reorientar imágenes](https://github.com/rcruces/C-13_wiki_demo/wiki/Reorientar-imágenes)
Para visualizar las imágenes de forma habitual.





### Correr trabajo localmente

En el caso que se necesite correr un trabajo fuera del cluster, es necesario quitar la variable __FSLPARALLEL__ esto funciona en la terminal donde se deshabilita y es ahí donde el comando __fsl__ se debe utilizar.

     unset FSLPARALLEL



### Quitar volúmenes de un archivo niffti


Cuando hay exceso de movimiento durante una corrida de funcional (puede verse en el apartado Pre-stats del reporte) es posible eliminar los volúmenes donde se registró mayor movimiento.

#### Opción 1. Utilizar fslsplit

##### Separamos los volúmenes.

    fslsplit Input Output_Base -t

Ejemplo:

    fslsplit '/home/inb/lauveri/Desktop/Fun0.nii.gz' Im_1 -t


Detalles: I) El nombre del output debe tener el guión bajo. II) -t se refiere a que va a separar por tiempo, También es posible separar por los tres ejes, aunque no sé en qué circunstancias sería necesario. III) Considera que las imágenes que vas a tener son tantas como volúmenes tiene el input.

##### Borrar los volúmenes deseados.
No hay limitaciones del orden o número de volúmenes que se pueden borrar. Tampoco es necesario renombrar los archivos conservados.

##### Utilizar el comando fslmerge

    fslmerge -t output inputs

En los que he hecho, disminuye mucho el desplazamiento absoluto, pero no el relativo.
**No olvides modificar los vectores de tu matriz de diseño FEAT.**

Es importante mencionar que fslmerge sirve también para concatenar imágenes en las otras dimensiones (x, y, z). Basta cambiar -t por x, y ó z.


#### Opción 2: fslroi
fslroi es capaz de hacer un ''crop'' a nuestros datos, ya sea en espacio 3D o en el tiempo. En nuestro caso, queremos eliminar algunos volúmenes dentro de un set 4D. Supongamos que tenemos 100 volúmenes, y queremos quitar del 50 al 60, que nuestro sujeto se movió. Recordemos que fslroi cuenta a partir de 0, así que los primeros volúmenes son del 0 al 49 y los últimos son del 59 al 99. Tendremos que hacerlo en tres pasos:

    fslroi archivoOriginal.nii primeraParte.nii 0 49
    fslroi archivoOriginal.nii segundaParte.nii 59 41
    fslmerge -t archivoFinal.nii primeraParte.nii segundaParte.nii

En el caso de la primera línea de código, el 0 representa el índice del volúmen inicial, pero el 49 no representa el índice del volumen final, sino la cantidad de volúmenes que quiero tener. Es decir, aquí le estamos diciendo a FSL que comience a contar con el volúmen índice 0 (o el primero de la serie de volúmenes) y tome 49 en total. En la segunda línea de código le estamos diciendo a FSL que comience desde el índice 59 (o el volúmen número 60) y tome 41 volúmenes.

#### Opción 3: mrconvert
Si de plano lo queremos hacer en un solo paso, la opción es usar ''mrconvert'', que es parte de ''mrtrix''. mrconvert es capaz de extraer volúmenes indicandolos como secuencias numéricas. Hay mucha información en [esta liga](http://www.brain.org.au/software/mrtrix/general/cmdline.html)

    mrconvert -coord 3 0:49,59:99 archivoOriginal.nii archivoFinal.nii


## Transformar una máscara (espacio estándar-atlas) al espacio del sujeto (fMRI)  

### 1. LLevar la máscara a un espacio nuevo


''arafat@tanner:~/Desktop/$ flirt -in  mascara.nii -ref funcional_sujeto.nii -applyxfm -init standard2example_func.mat -out Mascara_highres.nii''

**-in**       la máscara a utilizar

**-ref**      la referencia o espacio que se toma en cuenta para la transformación

**-applyxfm**  (este no sé qué indica pero va solo)

**-init**     aquí va la matriz de transformación, este archivo termina en .mat; este archivo cambia dependiendo de la referencia (-ref) que se tome, si es un sujeto o un espacio estándar, etc. En este caso es una matriz que se puede obtener de los mismos resultados de un obtenidos en el registro de un sujeto (primer nivel).

**-out**       el nombre de la máscara resultante

### 2. Cambiar el umbral de la nueva máscara y binarizarla  



''arafat@tanner:~/Desktop/$ fslmaths Mascara_highres.nii -thr 0.9 -bin Mascara_highres.nii''

**-thr**   es el umbral seleccionado,(las opciones van desde 0.9 que es muy conservador, hasta 0.5 que es más laxo)

**-bin** opción binarizar. Nota: entre cada opción se utiliza el nombre de la imagen que se va a modificar

* más detalles de las opciones en http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FLIRT/FAQ)
