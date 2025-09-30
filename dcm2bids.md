Antes que todo y primero que nada ...

Es necesario tener el archivo de configuración en formato json para que se pueda utilizar para nombrar las adquisiciones y acomodarlos en la jerarquía BIDS. El archivo de configuración se ve como el siguiente: 


```{
    "searchMethod": "fnmatch",
    "dcm2niixOptions": "-b y -ba y -z y -f %i_%s_%d",
    "descriptions": [ 
    { 
      "datatype": "anat",
      "suffix": "T2w",
      "criteria": {
        "SeriesDescription": "*T2*",
        "EchoTime": 0.1
      },
      "sidecar_changes": {
        "ProtocolName": "T2"
      }
    },
    {
      "id": "task_rest",
      "datatype": "func",
      "suffix": "bold",
      "custom_entities": "task-rest",
      "criteria": {
        "ProtocolName": "func_task-*",
        "ImageType": ["ORIG*", "PRIMARY", "M", "MB", "ND", "MOSAIC"]
      }
    },
    {
      "datatype": "fmap",
      "suffix": "fmap",
      "criteria": {
        "ProtocolName": "*field_mapping*"
      },
      "sidecar_changes": {
        "IntendedFor": "task_rest"
      }
    },
    {
      "id": "id_task_learning",
      "datatype": "func",
      "suffix": "bold",
      "custom_entities": "task-learning",
      "criteria": {
        "SeriesDescription": "bold_task-learning"
      },
      "sidecar_changes": {
        "TaskName": "learning"
      }
    },
    {
      "datatype": "fmap",
      "suffix": "epi",
      "criteria": {
        "SeriesDescription": "fmap_task-learning"
      },
      "sidecar_changes": {
        "TaskName": "learning",
        "IntendedFor": "id_task_learning"
      }
    }
  ]
}
```

Si estás viendo esta entrada y existe otra versión de dcm2bids instalada en Don Clusterio, en las páginas de [BIDS](https://unfmontreal.github.io/Dcm2Bids/3.2.0/how-to/create-config-file/) encontrarás el ejemplo actual para hacer tu config.json. También si la naturaleza del archivo es otro diferente a resonancias, puedes encontrar la información de cómo especificar en tu json tus [archivos](https://bids-specification.readthedocs.io/en/stable/appendices/entity-table.html) para que se integren en la jerarquía BIDS. 

Estas primeras dos lineas, no se encuentran en la página de BIDS, pero va a ayudar a que se compriman los archivos a formato nifti 

```
 
"searchMethod": "fnmatch",
    "dcm2niixOptions": "-b y -ba y -z y -f %i_%s_%d",

```

Para utilizar el módulo dcm2bids en Don Clusterio es necesario cargar los siguientes módulos MRIcroGL/1.2.2, dcm2niix/1.0.20, dcm2bids/3.1.0. 

```
module load MRIcroGL 
module load dcm2niix 
module load dcm2bids
```

Ahora, para que no se secuestre tu computadora hay que armar un scriptcito con formato para qsub ( el siguiente script lo nombre script_dcm2bids.sh pero puedes nombrarlo como gustes, solo no olvides que debe terminar en .sh)

```
#!/bin/bash
#$ -S /bin/bash
#$ -N nombre_job

module load MRIcroGL
module load dcm2niix
module load dcm2bids

dcm2bids --dicom_dir /misc/compu/usuario/carpeta_con_archivos --participant 01 --session 01 --config /misc/compu/usuario/config.json --output_dir /misc/compu/usuario/output --log_level DEBUG --force_dcm2bids

```

Y listo, ahora somete con qsub asi:

`qsub script_dcm2bids.sh ` 

Revisa el estado de tu jon con el comando 

`qstat`
