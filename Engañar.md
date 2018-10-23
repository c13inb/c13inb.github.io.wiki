# Para hacer modificaciones a tu modelo sin utilizar el GUI

Este truco te ayudara cuando el GUI de FEAT:

* no te deja hacer algunos cambios especificos
* tu modelo tiene muchas variables (al generar el modelo, FSL se traba!!)

Lo que tienes que hacer es buscar y abrir el archivo desing.fsf que se encuentra en la carpeta nombre.feat o nombre.gfeat (inciso a de la imagen). 

[[images/wikidesing.png]] 

Al abrirlo veras un archivo como el del inciso c de la imagen. Solo fata que realices los cambios especificos que quieras, algunos de estos cambios estan indicados con flechas rojas. Al final guarda los cambios. 

Para correr el analisis con los cambios, abre el GUI de FEAT (recuerda indicarle que tipo de analisis es: Bajo o Alto nivel) y da click en el boton de __Load__, carga tu archivo desing.fsf, da click en __Go__ y LISTO!

Incluso puedes crear un analisis y guardarlo con el nombre que quieras, como se muestra en el inciso b de la imagen.  

