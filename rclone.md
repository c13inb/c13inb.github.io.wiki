[rclone](https://rclone.org/) te permite montar tu dropbox, google drive, amazon S3 y servicios similares como una carpeta local en linux!

Todas las máquinas del cluster ya tienen instalado rclone. Para verificarlo, escribe `rclone` en la terminal y debería mostrar las instrucciones y opciones. Si no lo hace, entonces avisa.

En la [página de rclone](https://rclone.org/overview/) encontrarás instrucciones sobre cómo montar una gran variedad de servicios. Todos son similares, así que aquí pondremos el ejemplo de cómo configurar Dropbox y cómo montarlo. Asumimos, por supuesto, que ya tienes cuenta en dropbox.

1. Configuramos rclone
`rclone config`
2. Seleccionamos `New remote`. Lo bautizaremos como `dropbox` (ojo, sensible a mayúsculas/minúsculas, yo decidí en minúsculas).
3. Aparecerá la lista de servicios que rclone conoce. Selecciono el número que corresponde a dropbox.
4. Nos pregunta por `client_id`, y lo dejamos en blanco (presionamos Enter), y lo mismo para `client_secret`. Cuando nos pregunte si queremos entrar a advanced config le decimos que `n` (o sea _nel_, en español). 
5. Cuando pregunta si queremos `auto config` le decimos que `y`. 

6. Se abrirá nuestro navegador de internet de manera mágica, con una pantalla como:
![](https://github.com/c13inb/c13inb.github.io/blob/master/images/rclone_dropbox_config.png)

7. Finalmente le decimos que `y` a cuando nos pregunte si todo está bien.
8. Salimos de la configuración con `q`.

