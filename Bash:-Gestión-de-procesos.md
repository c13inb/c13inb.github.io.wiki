
## top
Muestra los procesos que se están ejecutando y permite matarlos

## htop
**htop** una versión mas avanzadad de  **top** que permite observar los procesos activos,

El comando `htop` inicia esta interfaz en la cual nos desplazamos con las flechas arriba y abajo. El comando tiene mas opciones de control. Sin embargo nos pueden interesar dos: F6 que permite seleccionar el orden en el que se presentan los procesos, y F9 para terminar los procesos.
Son de especial interes el arreglo por __USER__, __CPU%__ y __MEM%__.

## Matar procesos ##
Bash tiene diversas formas para terminar comandos y procesos en ejecución, revise la entrada para [terminar un proceso](./Bash:-kill).

##ps
Muestra la lista de procesos del usuario.
Este comando es util en varias cuestiones por ejemplo nos puede mostrar los procesos en nuestro systema, el estado del mismo, datos sobre el tamano de algun proceso, usuarios a los que pertenecen algunos procesos, tiempo del CPU, tiempo del reloj y muchos mas.
Parametros:

     -a Muestra todos los procesos con un control, este comando no solo muestra datos del usario actual.
     -r Muestra procesos que solo estan en ejecucion
     -x Muestra procesos los cuales la termina no tiene control.
     -u Muestra los procesos del propio usuario (owner process)
     -l Muestra los datos en formato de una lista larga
     -w Muestra procesos de la linea de comandos.

##free -h
Muestra el estado de la memoria del CPU actual.

## df
Muestra el espacio libre de los discos/dispositivos. Legible a humanos (-h)

      df -h

## ping
Indica si hay respuesta por parte del servidor

      ping mansfield
