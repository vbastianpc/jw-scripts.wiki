# Instalación en Windows

1. Descarga e instala [Miniconda3](https://docs.conda.io/en/latest/miniconda.html) para Windows.

2. Copia y pega los siguientes comandos en Anaconda Prompt:

    `conda install -y git`

    `git clone https://github.com/vbastianpc/jw-scripts`

    `conda env update -f jw-scripts/req.yml`


## Utilizando el programa

1. Escribe el siguiente comando en Anaconda Prompt.
 
    `cd jw-scripts`

2. Ahora puedes utilizar los programas [jw-pub](https://github.com/vbastianpc/jw-scripts/wiki/jw-pub-(S)), [jw-signs](https://github.com/vbastianpc/jw-scripts/wiki/jw-signs-(S)) y [jwb](https://github.com/vbastianpc/jw-scripts/wiki/jwb-(S)). Pincha en los enlaces para encontrar más detalles.
***

# Instalación en macOS

1. Descarga e instala [Miniconda3](https://repo.anaconda.com/miniconda/Miniconda3-latest-MacOSX-x86_64.pkg).
    - Durante la instalación, pulsa el botón _Cambiar la ubicación de la instalación_ y selecciona _Instalar únicamente para mí_.

2. Copia y pega los siguientes comandos en la Terminal de macOS:

    `source ~/opt/miniconda/bin/activate`

    `conda init zsh`

    `git clone https://github.com/vbastianpc/jw-scripts`

    `conda env update -f jw-scripts/req.yml`


## Utilizando el programa

1. Escribe el siguiente comando en la Terminal.
 
    `cd jw-scripts`

2. Ahora puedes utilizar los programas [jw-pub](https://github.com/vbastianpc/jw-scripts/wiki/jw-pub-(S)), [jw-signs](https://github.com/vbastianpc/jw-scripts/wiki/jw-signs-(S)) y [jwb](https://github.com/vbastianpc/jw-scripts/wiki/jwb-(S)). Pincha en los enlaces para encontrar más detalles. Aquí algunos ejemplos:

<br/>

Descargar el libro de Génesis en lenguaje de señas chilena en la carpeta _Descargas Biblia_

`python jw-pub nwt --book 1 --lang SCH "~/Desktop/Descargas Biblia"`

<br/>

Seleccionar los videos de Génesis que se encuentren en _Descargas Biblia_ y cortarlos en _Biblia por versículos_

`python jw-signs nwt "~/Desktop/Descargas Biblia" --book 1 "~/Desktop/Biblia por versículos"`



