Bruker Biospec 70/16

# Por qué Biospec y no Pharmascan?
Porque aunque el magneto es de un [Pharmascan](https://www.bruker.com/products/mr/preclinical-mri/pharmascan/overview.html?gclid=EAIaIQobChMIo-bPoJCW4QIVx7jACh3UYAvBEAAYASAAEgIKrfD_BwE), toda la electrónica y los gradientes son de un [Biospec](https://www.bruker.com/products/mr/preclinical-mri/biospec/overview.html?gclid=EAIaIQobChMIrY6ZtpCW4QIVhIbACh3L_wZLEAAYASAAEgJdofD_BwE). Por lo tanto, el resonador es _de facto_ un Biospec.

# Qué significa 70/16?
70 porque es un 7 Tesla, y 16 porque su túnel tiene 16 cm de diámetro.

# Qué necesito hacer para usarlo?
Certificarte. Contacta a Juan Ortiz.

# Dónde se guardan los datos?
La consola del resonador tiene tres discos duros. Uno es del sistema operativo, y los otros dos son donde se guardan los datos. Estos son `/mnt/pvDatasets2`, y `/mnt/pvDatasets3`. Adentro de cada uno de ellos, existen carpetas para cada usuario (ejemplo `nmrsu`, `grvite`). Las carpetas están nombradas de acuerdo a la siguiente nomenclatura:
`YYYYMMDD_HHMMSS_StudyName`

# Cómo transfiero mis datos?
Depende. Cómo los quieres?
## Los quiero en formato Dicom.
Bien. En el resonador selecciona los datasets que requieres, da clic derecho y elige `convert to Dicom`. Al finalizar te dará la ruta donde se guardaron, que es por default dentro del data set. Ahora tienes dos opciones: Los sacas directamente del resonador usando una USB, o los sacas usando `/misc` (ver adelante).
## Los quiero en Nifti.
Conviértelos a Dicom (paso anterior), y conviértelos en tu máquina usando [mrconvert](https://mrtrix.readthedocs.io/en/latest/reference/commands/mrconvert.html) de mrtrix, o [dcm2niix](https://github.com/rordenlab/dcm2niix).
## Los quiero crudos
Bien por tí, no necesitas hacer nada.
## Y cómo los saco si no quiero usar USB?
En las computadoras del clúster, puedes accederlos en las rutas `/misc/bruker_pvDatasets2` y `/misc/bruker_pvDatasets3`, que corresponden a `/mnt/pvDatasets2` y `/mnt/pvDatasets3`, respectivamente.

## Y si quiero convertir a .mif o a .nii.gz sin pasar por dicom?
Hay dos maneras:
1. El excelente convertidor [bruker2nifti](https://github.com/SebastianoF/bruker2nifti)
2. El cómodo `convert_bruker`, que es parte de mrtrix. No es muy flexible para adquisiciones en sagital y axial, pero es muy bueno para extraer los gradientes de difusión.
3. El script `inb_bruker_recursive_convert_mih.sh`, que encapsula a `convert_bruker`, pero te permite convertir a `.mih` todo un estudio en unos segundos. Ves lo que hay, decides qué necesitas, y usas `mrconvert` para convertir a .mif o .nii.gz.