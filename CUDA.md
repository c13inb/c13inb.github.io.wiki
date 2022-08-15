# CUDA en Don Clusterio

CUDA es un sistema de procesamiento masivamente paralelo desarrollado por NVIDIA que se lleva a cabo en la tarjeta gráfica (GPU). Hace muchos procesos brutalmente más rápidos. No todo puede ser programado en CUDA, pero ciertas cosas lo aprovechan muchísimo, sobre todo las cosas de machine learning, y el programa eddy de fsl.

En Ubuntu 22.04 el default es instalar la versión 11 de CUDA, pero a fsl le gusta la versión 9.1. Para configurar la versión 9.1 usamos el siguiente comando:

```bash=
source /home/inb/lconcha/fmrilab_software/tools/inb_config_cuda9.sh
```

En realidad, lo único que hace ese script es revisar si CUDA 9.1 está instalado, y si sí, agregarlo al `LD_LIBRARY_PATH`.


:warning: No todas las PCs tienen GPU Nvidia, por lo que no todas las máquinas corren CUDA. Si vas a estar haciendo cosas en GPU, primero fíjate si puedes usarlo. 