# 1. Descomprimir los archivo 
  * Entrar al directorio dónde se encuentran las imagenes:  
```{bash} 
cd datos/purcell/juan/mis_niftis/ 
```  
  * Usar el comando **tar** con la opcion **xvf** para descomprimir. (x-extract, f-file, v-verbose)  
``` {bash} 
tar xfv sujeto_00.nii.gz 
```
  * Si es un archivo **rar** usar el siguiente comando:  
```{bash} 
unrar x archivo.rar 
```  
  
  
# 2. Transformar los archivos DICOM o PAR/REC a NIFTI
  
 ## DICOMS 
Si es un directorio de dicoms hay que utilizar el siguiente comando:  
``` {bash}
inb_dcm2nii.sh nombre_del_directorio/ nombre_nifti.nii.gz -1 -reorientar 
```  
Para más información teclear en una terminal inb_dcm2nii.sh.  
  

 ## PAR / REC   
En caso de que sea un archivo .PAR con .REC hay que usar los siguientes comandos; primero se transforma nifti:  
```{bash}
 PARconv_v1.12.sh Archivo.PAR nombre_nuevo.nii.gz -f </code>
```  
la opción -f convierte los datos a puntos flotantes de 32 bit.  
  
Posteriormente hay que reorientar el archivo nuevo al espacio estandar: 
```{bash}
 fslreorient2std mi_nifti.nii.gz mi_nifti_reofientado.nii.gz 
``` 
  
En caso de las imágenes **pseudoflair** hay que utilizar el siguiente comando en lugar de PARconv_v1.12.sh. sin la extensión .PAR o .REC, solo el nombre: ej. ID_pseudoFLAIR.PAR
```{bash}
 dcm2nii -o . -v N ID_pseuFLAIR
```