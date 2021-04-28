# BIDS


[BIDS](https://bids.neuroimaging.io/) es un estándar de almacenamiento de datos, que mediante una jerarquía de carpetas y nomenclatura específica de archivos, permite la utilización transparente (y supestamente sencilla) de complicados [*pipelines*](http://bids-apps.neuroimaging.io/) de procesamiento de imágenes reunidos en *contenedores* tipo [Docker](https://www.docker.com/) y/o [Singularity](http://singularity.lbl.gov/) que facilitan la reproducibilidad de los resultados. Puede usarse para analizar fMRI, DWI, e imágenes anatómicas.


No es la intención de esta página el repetir lo que ya está dicho de cómo se organizan los datos en BIDS, pues para ésto hay tutoriales. [Aquí están los tutoriales oficiales](https://github.com/bids-standard/bids-starter-kit/wiki/Tutorials), pero una búsqueda en Google revelará muchos más.

Una vez que organices tus datos, revisa que hayas hecho un buen trabajo, validando tu fólder bids mediante el [bids validator](http://bids-standard.github.io/bids-validator/).


Listo para correr un contenedor? Tenemos instalado [Singularity](http://singularity.lbl.gov/) en el cluster del laboratorio! De igual forma, está instalado en el LAVIS!

Como ejemplo, veamos cómo correr [fmriprep](https://fmriprep.readthedocs.io/en/stable/).  [Sigue esta liga para un corto tutorial.](./fmriprep)

## PPMI
Para notas sobre cómo bajar datos de [PPMI](https://www.ppmi-info.org/) y convertirlos a BIDS, visita [aquí](./ppmi_bids).
