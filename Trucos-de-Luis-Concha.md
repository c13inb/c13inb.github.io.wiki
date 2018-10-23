## Trucos de Luis Concha ##
Algunos trucos de cosas truculentas, y otras muy bobas pero que me tardé en entender cómo hacerlas.

Lo que hago mas frecuentemente es un for loop, que directamente en la terminal debe usar punto y coma en sustitución de un script formal en donde se hace una nueva línea. Por ejemplo:

``` bash
for sujeto in 301 302 303
do
  echo "trabajando en sujeto $sujeto"; done
```
en la terminal quedaría:

```bash
for sujeto in 301 302 303; do echo "trabajando en sujeto $sujeto"; done
```

Nótese la ausencia de punto y coma entre do y echo.

En caso de tener organizados a los sujetos cada uno con una carpeta, y con identiricadores claros, como en el caso de freesurfer, es muy fácil hacer algo repetitivo:

```bash
for sujeto in 3??; do recon-all -all -subjid $sujeto;done
```

## Poner resultados FEAT en Freesurfer ##
Por ejemplo, para visualizar unos resultados funcionales sobre superficies. 
Funciona a nivel sujeto y a nivel grupo.
Ir a esta [[FEAT2FS]].