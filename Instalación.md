# Instalación en Windows

1. Instala la última versión de [Python para Windows](https://www.python.org/downloads/)

    * Asegúrate de marcar la opción "Add Python to PATH" durante la instalación

2. Descarga [jw-scripts](https://github.com/vbastianpc/jw-scripts/tree/beta) como archivo ZIP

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

1. Si tienes macOS Catalina, puedes saltarte este paso. Si no, instala la última versión de [Python para macOS](https://www.python.org/downloads/)

2. Descarga [jw-scripts](https://github.com/vbastianpc/jw-scripts/tree/beta) como archivo ZIP

    * Crea una carpeta y descomprímelo ahí. Por ejemplo `~/Desktop/JW`

3. Si deseas cortar videos con `jw-signs`, descarga [ffmpeg](https://ffmpeg.zeranoe.com/builds/) para macOS  (versión _static_). Busca y copia los archivos `ffmpeg` y `ffprobe` en la carpeta `~/Desktop/JW/jw-scripts-master`


## Verificando la instalación

1. Abre la Terminal, escribe `cd "~/Desktop/JW/jw-scripts-master"` y pulsa enter. (Recuerda que debes reemplazar `~/Desktop/JW` por la ruta de la carpeta que hayas creado)

2. Verifica la instalación de `python`, `curl`, `ffmpeg` y `ffprobe` como se muestra en la imagen.

    `python --version`

    `curl --version`

    `ffmpeg -v 0`

    `ffprobe -v 0`


![check](https://github.com/vbastianpc/jw-scripts/blob/master/docs/macOS/check_install.png)


## Utilizando el programa

1. Abre la Terminal, escribe `cd `, arrastra la carpeta `jw-scripts-master` y pulsa enter. Debe quedar algo así
 
    `cd ~/Desktop/JW/jw-scripts-master`

2. Ahora puedes llamar a los programas [jw-pub](https://github.com/vbastianpc/jw-scripts/wiki/jw-pub-(S)), [jw-signs](https://github.com/vbastianpc/jw-scripts/wiki/jw-signs-(S)) y [jwb](https://github.com/vbastianpc/jw-scripts/wiki/jwb-(S)). Pincha en los enlaces para encontrar más detalles.

