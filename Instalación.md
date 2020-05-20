Si no tienes experiencia usando la ventana de comandos, puede que te resulte un poco difícil. Pero no es imposible. Sigue con atención cada uno de los siguientes pasos y lo lograrás.

## Instalación en Windows

1. Descarga e instala [Miniconda3](https://docs.conda.io/en/latest/miniconda.html) para Windows.

2. Abre el programa Anaconda Powershell Prompt, y pega cada una de las siguientes líneas.

    `conda install -y git`

    `git clone https://github.com/vbastianpc/jw-scripts`

    `conda env update -f jw-scripts/req.yml`

***

## Instalación en macOS

1. Descarga e instala [Miniconda3](https://repo.anaconda.com/miniconda/Miniconda3-latest-MacOSX-x86_64.pkg).
    - Durante la instalación, pulsa el botón _Cambiar la ubicación de la instalación_ y selecciona _Instalar únicamente para mí_.

2. Abre la Terminal de macOS y pega cada una de las siguientes líneas.

    `source ~/opt/miniconda/bin/activate`

    `conda init zsh`

    `git clone https://github.com/vbastianpc/jw-scripts`

    `conda env update -f jw-scripts/req.yml`

***

## Instalación en Linux

Si usas Linux no necesitas ninguna explicación. Ya sabes lo que tienes que hacer.