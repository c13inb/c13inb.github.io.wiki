Una de las herramientas preferidas y más robustas, hasta el momento en que se escribió esta entrada, para el procesamiento de secuencias de resonancia magnética funcional es [fmriprep](https://fmriprep.org/en/stable/).

Don Clusterio no tiene disponible el módulo, y eso puede deberse a las tantas versiones que existen de fmriprep y su constante mantenimiento. Sin embargo no es un impedimento para trabajar con este poderosísimo pipeline. 

Hay varios pasos previos al poder lanzar el script para preprocesar 

1. Conseguir la version de fmriprep que deseamos usar.
2. Conseguir la licencia de freesurfer.
3. Tener los datos de la secuencia funcional, la anatomica y si lo tienes el fmap o el revpe de tu secuencia funcional para corregir las inhomogeneidades del campo. 

¿Dónde conseguir fmriprep? 
Lo más fácil es revisar en los [HUB](https://hub.docker.com) de Docker o Singularity 

> TIP. A partir de la version 21.0.0 de fmriprep, se removio ICA AROMA, por lo que si necesitas que realice ese paso, usa versiones anteriores. 

## 1. Conseguir la version de fmriprep que deseamos usar

Carga primero apptainer 

`module load apptainer`

Ya en el directorio donde vayas a trabajar (recuerda que nunca en home) vas a escribir el comando segun la version que quieras descargar:

fmriprep 20.2.0

`apptainer build fmriprep-20.2.0.sif docker://poldracklab/fmriprep:20.2.0` 

fmriprep 25.2.3

`apptainer build fmriprep-25.2.3.sif docker://nipreps/fmriprep:25.2.3`

Si no te quieres meter en broncas para decidir, puedes usar la opcion, "lo último más reciente" 

fmriprep version más reciente disponible en el repositorio 

`apptainer build fmriprep-latest.sif docker://nipreps/fmriprep:latest`

Y listo, ya tenemos fmriprep en una aplicación "contenida". 

## 2. Conseguir la licencia de freesurfer

Necesitas el archivo de licencia de freesurfer, más adelante en el script sabrás por qué. [Aquí](https://surfer.nmr.mgh.harvard.edu/registration.html) la puedes conseguir, conservala simplemente con el nombre de _license.txt_. Ya que la tengas, ponla en el directorio donde vas a trabajar con fmriprep. 

## 3. Tener los datos de la secuencia funcional, la anatomica y si lo tienes el fmap o el revpe de tu secuencia funcional para corregir las inhomogeneidades del campo.

Resulta que fmriprep espera encontrar los datos con esta formacion 

**sub-001**

> anat

> > sub-001_ses-01_T1w.nii.gz

> > sub-001_ses-01_T1w.json

> func

> > sub-001_ses-01_task-rest_bold.nii.gz

> > sub-001_ses-01_task-rest_bold.json

> fmap

> > sub-001_ses-01_fmap-rest_bold.nii.gz

> > sub-001_ses-01_fmap-rest_bold.json

Esto dentro de un directorio que se llama **scans**

En el directorio scans, tambien espera encontrarse con un archivo que se llama **dataset_description.json**. Ese json tiene ni más ni menos que información sobre el estudio y la version de BIDS que se uso para ordenar los datos. 

Y listo, ya no falta más para someter el poderosísimo script en qsub 

```
#!/bin/bash
#$ -S /bin/bash
#$ -N nombre_job

#Se cargan los modulos necesarios
module load freesurfer
module load fsl
module load apptainer

#Aqui van las direcciones de tus directorios de trabajo
path=/misc/computadora/usuario/fmriprep
input=${path}/scans
output=${path}/output
container=/misc/computadora/usuario/fmriprep/fmriprep-20.2.0.sif

export APPTAINER_BINDPATH=/misc/computadora/usuario/fmriprep
export APPTAINERENV_TEMPLATEFLOW_HOME=/misc/computadora/usuario/fmriprep/templateflow

if [ -d ${output} ];
then 
    echo "$output directory exists"
else
        mkdir $output
fi

apptainer run --cleanenv -B ${path} ${container} \
${input} ${output} participant \
 --participant_label 001 \
 --skip_bids_validation \
 --use-aroma \
 --output-spaces MNI152NLin6Asym:res-2 \
 --fs-license-file /misc/computadora/usuario/fmriprep/license.txt \
 --work-dir ${output} 
```

Y ya queda someter el job con el comando 

`qsub script.sh`

y puedes ver su estado escribiendo 

`qstat`

NOTA: Según la version de fmriprep pueden variar los comandos, por lo que puedes revisar primero la syntaxis de la version, corriendo la ayuda dentro del contenedor 

`apptainer run fmriprep-20.2.0.sif fmriprep -h`