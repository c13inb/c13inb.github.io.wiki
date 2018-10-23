## Como matar un proceso

En ocasiones ocurre que por alguna razón, los procesos en los que trabajamos,
necesitan ser terminados. 


- Sea porque ocupan muchos recursos. 
- Porque se quedaron trabados
- Porque sus procesos _"padre"_ murieron pero ellos no
- O porque no permiten la ejecución de otros programas.

En cualquiera de los casos es importante saber como matar los procesos.

### ps y kill

La opción clásica para matar un proceso es usando dos comandos en la terminal. 

    ps -a

Permite ver una lista de los procesos en ejecución que nos pertenecen.

    ps -A

Nos muestra una lista completa de todos los procesos activos.  En ambos casos
se puede usar grep para buscar en la lista un programa en particular.

    ps -A | grep programa

Cuando lo utilizamos, nos muestra una salida como esta :

    PID TTY          TIME CMD
    1841 pts/9    00:00:00 dbus-launch
    3622 tty2     00:00:00 bash
    5411 pts/7    00:00:00 ps

Donde lo importante es el número __PID__, pues este número es el que
utilizaremos en el comando _kill_.

    kill 5411

Si se necesita  que el proceso acabe inmediatamente, se puede usar  una
prioridad  __9__ que  lo vuelve mandatorio.

    kill -9 5411
 

### htop

Un programa que permite observar los procesos activos. El comando `htop` inicia
esta interfaz en la cual nos desplazamos con las flechas arriba y abajo. El
comando tiene mas opciones de control. Sin embargo nos pueden interesar dos, F6
que permite seleccionar el orden en el que se presentan los procesos, son de
especial interes el arreglo por __USER__, __CPU%__ y __MEM%__.

Una vez que se selecciona el proceso se presiona __F9__, que nos da varias
opciones de terminar el procesos, la que aparece por default es suficiente.
Presionamos enter y el proceso termina. En cuaquier caso para salir de una
selección se presiona __ESC__. Y para salir del programa se usa la tecla __q__.

![htop](./data/pages/htop.gif)

### Interfaz gráfica

Si se quiere hacer graficamente, se abre la aplicación __system monitor__ o
desde la consola `gnome-system-monitor` ahí en la pestaña de procesos se ubica
el programa y al presionar el segundo botón sobre el proceso aparece la opción
__kill process__. Un ejemplo:

![htop](./data/pages/killgrafico.gif)

## Matar todo lo que puede morir (de tu sesión)

Incluyendo la interfaz gráfica en un caso extremo donde se haya trabado todo y no veas nada.

Primero se debe de ingresar al **TTY** (terminales físicas sin entorno gráfico) por medio de las teclas **Crtl+Alt+F1-F6**, son 6 las que se pueden seleccionar, de F1 a F6. 

Una vez ahí se debe dar login con tu **usuario** y **contraseña**.

Entonces se escribe:

    kill -9 -1
 
Parecera que se reinicia la sesión gráfica y tendras que entrar de nuevo. 
No hay que olvidad volver a entrar al TTY y cerrar la sesión.