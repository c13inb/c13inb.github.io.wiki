## Grosor cortical ##
El grosor cortical es una medida dada por la distancia existente entre la superficie límite sustancia blanca y sustancia gris , y la superficie pial.

### FreeSurfer ###
Es una plataforma desarrollada por el Hospital General de Massachusetts para el análisis de IRM. Facilita la visualización, el análisis volumétrico de algunas estructuras y la obtención del grosor cortical: [[http://freesurfer.net/]]

### Archivos a utilizar ###
Para el análisis del grosor cortical utilizando Freesurfer se necesitan imágenes tipo T1-3D. Pueden ser DICOMs o nifti.

## Pasos para el análisis ##

1. Crear carpeta “SUBJECTS_DIR” en la cual se depositaran todos los outputs de los análisis. Por ejemplo, se puede poner en una CarpetaA los dicoms e indicar que los outputs sean depositados en la Carpetab:

   ```/datos/maquina/usuario/CarpetaA$ export SUBJECTS_DIR=/datos/maquina/usuario/CarpetaB ``` 

2. Ahora se procede a asignar un nombre al sujeto, si es DICOM se usa el primero (a) o si es nifti, se usa toda la carpeta (b):

   a) ``` recon-all -s nombredelsujeto -i /datos/maquina/usuario/CarpetaA/nombredelsujeto/0001.dcm ```

   b) ``` recon-all -s nombredelsujeto -i /datos/maquina/usuario/CarpetaA/nombred ```