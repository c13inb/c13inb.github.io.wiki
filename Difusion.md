## Procesamiento de Imágenes Pesadas a Difusión ##
Procesar datos de imágenes de difusión es bastante complicado, y hay muchos aspectos qué vigilar para lograr obtener un análisis optimo. En esta página se describen algunas técnicas.

## Pre-procesamiento de datos ##
### Conversion de directorios DICOM a imágenes Nifti ###
Para convertir datos de **Dicom a Nifti** utilizamos el comando:
``` inb_dcm2nii.sh ``` DICOMdir mi_archivo. 
Esto nos entregará tres archivos:

 mi_archivo ```.nii ```

 mi_archivo ```.bval ```

 mi_archivo ```.bvec ```

### Conversión de PAR/REC a Nifti ###
Se utiliza el comando: ``` PARconv_v1.12.sh ```

### Corrección de inhomogeneidades del campo magnético ###
Lo que conviene ahora es corregir los errores de movimiento y los artefactos inducidos por corrientes eddy [[http://es.wikipedia.org/wiki/Corriente_de_Foucault]]. Existen dos versiones, la clásica es con:
``` eddy_correct_rotbvecs.sh ```

Este método es anticuado y sub-óptimo, pero lo único que se puede hacer en caso de no contar con imágenes con adquisición reversa de fase. En caso de contar con ellas, entonces utilizar esta opción: [[Eddy correct revpe]].

### Reacomodo de la tabla de gradientes para la compatibilidad de mrtrix ###
Si queremos usar mrtrix debemos cambiar el formato de la tabla de gradientes a como le gusta a mrtrix. Para ello usamos: 

``` inb_mrtrix_nii2mif.sh ```

El formato preferido de mrtrix es ``` .mif ```, pero es perfectamente feliz leyendo  ``` .nii ``` y ```.nii.gz ```, así que por comodidad utilizamos estos últimos. Esto quiere decir que no vamos a generar ningún archivo ``` .mif ```, pero sí nuestra tabla de gradientes. Entonces vamos a engañar un poco al script para que no genere el archivo ``` . mif ```, utilizando la opción ``` -onlyGrads ```. Por ejemplo:

``` inb_mrtrix_nii2mif.sh dwi_ec.nii.gz dwi_ec.mif dwi.bvec dwi.bval -flip_y -flip_z -onlyGrads ```

Esto generará el archivo ``` dwi_ec_encoding.b ``` en el cual el sentido de los componentes  ``` y ``` y  ``` z ``` de los gradientes están invertidos. Esto se requiere por el cambio de formato, y es dependiente de cada protocolo de imagen. Para saber qué componentes hay que invertir se hace por ensayo y error.

La información detallada de como [[vectores]] en este enlace.

## ¡¡¡Ahora sí estamos listos para generar algunos mapas cuantitativos!!! ##

### Proceso básico con MRtrix 2 ###
La manera correcta de hacer las cosas es aprender comando por comando, lo cual está sumamente bien descrito en [[http://example.com|esta página]]. Sin embargo, para ahorrarnos muchas teclas, tenemos un script que encapsula la mayoría de esos pasos:

``` inb_mrtrix_proc.sh ```

### Proceso con MRtrix 3 ###
Esto amerita su propia página, que está por [[mrtrix3]]. 

Los comandos básicos de mrtrix2 y mrtrix3 cambiaron de nombre (según ésto para hacer más coherente toda la nomenclatura de mrtrix3). Esto puede causar confusión, la cual se resuelve fácilmente consultando la [[https://github.com/jdtournier/mrtrix3/wiki/MRtrix-0.2-equivalent-commands|tabla de equivalencias entre mrtrix2 y mrtrix3]], que amablemente hicieron los que escriben mrtrix.


### Tractografía ###
Para comenzar a hacer la tractografía se necesita primero delimitar una región de interés (ROI) de donde partirán los streamlines (lineas de corriente de difusion). Para esto hay que segmentar adecuadamente el area deseada pudiendo realizarlo en el visor de Mrtrix (mrview), Freesurfer (freeview) o FSL (fslview). Esa area se le denomina comunmente *semilla*, dado que de aquí partirán todos los análisis futuros.

Link para realizar ROIs en mrview: [[http://www.brain.org.au/software/mrtrix/tractography/roi.html]].

Una vez que ya este bien delimitada el area se procede a "sembrar la semilla" con los comandos streamtrack y tckgen (en mrtrix2 y mrtrix 3 respectivamente).
Ahora si tenemos nuestro primer resultado de la tractografía!!! sin embargo no siempre es lo que esperamos, ya que queda un poco llena de muchas otras fibras que no son de nuestro interés para esto se procede a realizar una disección virtual o un filtrado con los comandos select_tracts o tckedit (mrtrix2 y 3 respectivamente) para incluir o excluir otras regiones de acuerdo a la anatomía que deseemos observar (previamente al filtrado se tienen que dibujar los ROIs que serán utilizados para incluir o excluir areas). 




