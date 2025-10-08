El resonador modelo MR750 GE de 3 teslas (T) se encuentra en la sala del fondo de la Unidad de Resonancia Magnética.

Después de adquirir el estudio, enviar a Charon. Ahí aparecerá en Horos. Cuando ya muestre la interfaz de GE que se han pasado todos los dicom, y los números de volúmenes corresponden también en Horos, da clic izquierdo sobre el nombre del participante y presiona "Enviar DICOM a externo", te permitirá guardar en un directorio de Charon.

Ya que se haya colocado en un directorio de Charon, abre la terminal y ve a la ubicación del directorio 

``cd Desktop/borrame`` 

Verás que ya se encuentra el directorio de adquisición de tu participante, ahora procede a usar *rsync para enviar tu sujeto a un directorio de Don Clusterio 

`` rsync -avz el_directorio_de_tu_participante usuario@penfield.inb.unam.mx:/misc/computadora/tu_usuario/carpeta_de_proyecto ``

Quieres más opciones para usar rsync, encuentralas [aqui](https://linux.die.net/man/1/rsync)

Te pedirá tu contraseña para entrar a Don Clusterio y listo, solo espera a que se pase. 

Después de tener tus archivos en el clúster, podrás usar las herramientas de [dcm2bids](https://github.com/c13inb/c13inb.github.io/wiki/dcm2bids) disponibles. 

### **No olvides** 
* Borrar el directorio que guardaste en Charon, ya que el hecho de que esté en Horos y en un directorio aparte, duplica el espacio que está ocupando el directorio de tu participante.
* Enviar desde la interfaz de GE a Fujipacs, para que se guarde tu participante en el almacenamiento de la nube de la URM. 