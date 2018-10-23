## Archivos necesarios
T1, que es la imagen anatómica

Funcional, que es la imagen funcional

Archivo .times proveniente de la conversión de eprime

## Convertir archivos al formato adecuado 
Los archivos T1 y Funcional pueden estar en formato DICOM o en formato PARREC y ambos deben ser convertidos a formato NIFTI

[[De DICOM a NIFTI]]

[[De PARREC a NIFTI]]

## Utilizar BET (Brain extraction tool) 
Para poder utilizar la imagen estructural en FEAT, esta no debe tener tejido ajeno al encéfalo como lo son las meninges o el cráneo. Para quitar estas estructuras de la imagen se usa en la terminal el comando [[brain extraction tool bet]]

## FEAT 

Para abrir la herramienta, escribir en la terminal: [[Feat]] (¡No olvidar la mayúscula!)