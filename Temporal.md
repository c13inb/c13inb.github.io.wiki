## Carpetas temporales


Si quieres hacer pruebas que no requieran del cluster, puedes hacer carpetas dentro de  *tmp*, que vive físicamente en la computadora que estás usando. Ojo: Esta carpeta *no se exporta* al cluster, por lo que no podrás hacer uso de ningún comando de [cluster](https://github.com/rcruces/C-13_wiki_demo/wiki/Cluster) con datos aquí, y si lo haces, vas a tener uno de tus jobs con status de [errores cluster](https://github.com/rcruces/C-13_wiki_demo/wiki/Errores-del-cluster)...

La otra opción es usar la carpeta *pruebas*, que es visible por todo el [cluster](https://github.com/rcruces/C-13_wiki_demo/wiki/Cluster) pero no se hacen [respaldo home](https://github.com/rcruces/C-13_wiki_demo/wiki/Respaldo-Home) de ella. Por favor borra tus archivos una vez que hayas terminado de hacer tus pruebas. Para los curiosos, el disco duro que alberga a /pruebas está en la computadora tournoux.


