# Instalación en Windows

1. Instala la última versión de [Python para Windows](https://www.python.org/downloads/)

    * Asegúrate de marcar la opción "Add Python to PATH" durante la instalación

2. Descarga [jw-scripts](https://github.com/vbastianpc/jw-scripts) como archivo ZIP

    * Crea una carpeta y descomprímelo ahí. Por ejemplo `C:\JW`. (Puede ser cualquier otra carpeta, pero de ahora en adelante utilizaremos esta)

3. Si tienes Windows 10 versión 1803 (Abril 2018) o más reciente, puedes saltarte este paso. Si no, ve al final de [esta página](https://curl.haxx.se/download.html) y descarga la versión _cygwin_ para tu versión Windows

    * Descomprímelo y busca el archivo `curl.exe`. Cópialo en tu carpeta `C:\JW\jw-scripts-master`.

4. Si deseas cortar videos con `jw-signs`, descarga [ffmpeg](https://ffmpeg.zeranoe.com/builds/) para Windows  (versión _static_). Busca los archivos `ffmpeg` y `ffprobe` y cópialos en la carpeta `C:\JW\jw-scripts-master`

## Verificando la instalación

1. Abre la ventana de comandos, escribe `cd "C:\JW\jw-scripts-master"` y pulsa enter. (Recuerda que debes reemplazar `C:\JW` por la ruta de la carpeta que hayas creado)

2. Verifica la instalación de `python`, `curl`, `ffmpeg` y `ffprobe` como se muestra en la imagen.

    `python --version`

    `curl --version`

    `ffmpeg -v 0`

    `ffprobe -v 0`


![check](https://github.com/vbastianpc/jw-scripts/blob/master/docs/Windows/check_installation.png)


## Utilizando el programa

1. Abre la ventana de comandos, escribe `cd "C:\JW\jw-scripts-master"` y pulsa enter. (Recuerda que debes reemplazar `C:\JW` por la ruta de la carpeta que hayas creado)

2. Ahora puedes llamar a los programas [jw-pub](https://github.com/vbastianpc/jw-scripts/wiki/jw-pub-(S)), [jw-signs](https://github.com/vbastianpc/jw-scripts/wiki/jw-signs-(S)) y [jwb](https://github.com/vbastianpc/jw-scripts/wiki/jwb-(S)). Pincha en los enlaces para encontrar más detalles.

***

# Instalación en macOS

1. Descarga e instala [miniconda](https://repo.anaconda.com/miniconda/Miniconda3-latest-MacOSX-x86_64.pkg).
    - Durante la instalación, pulsa el botón _Cambiar la ubicación de la instalación_ y selecciona _Instalar únicamente para mí_.

2. Copia y pega los siguientes comandos en la Terminal de macOS:

    `source ~/opt/miniconda/bin/activate`

    `conda init zsh`

    `git clone https://github.com/vbastianpc/jw-scripts`

    `conda env update -f jw-scripts/req.yml`


## Utilizando el programa

1. Escribe el siguiente comando en la Terminal.
 
    `cd jw-scripts`

2. Ahora puedes utilizar a los programas [jw-pub](https://github.com/vbastianpc/jw-scripts/wiki/jw-pub-(S)), [jw-signs](https://github.com/vbastianpc/jw-scripts/wiki/jw-signs-(S)) y [jwb](https://github.com/vbastianpc/jw-scripts/wiki/jwb-(S)). Pincha en los enlaces para encontrar más detalles.

