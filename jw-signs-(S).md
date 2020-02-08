Corta los videos de la Biblia en lengua de señas en versículos. En cualquier idioma. Ordenados en subcarpetas. Inteligentemente. Automáticamente.

Sólo cortará los versículos que te falten. O de los cuales exista una versión actualizada.

## Modo de empleo

`python jw-signs <input> [opciones] <carpeta de destino>`

Lo que está en corchetes angulares `< >` es obligatorio y debe ser reemplazado según corresponda.

Lo que está en corchetes rectos `[ ]` es opcional.


### `input`

Obligatorio. Ruta de un archivo de video, o el directorio donde están los videos. Arrastra el archivo de video o la carpeta aquí.


### `opciones`

* `--book` Selecciona un solo libro de la Biblia

* `--hwaccel` Avanzado. Cortar videos con aceleración por hardware (sólo tarjetas NVIDIA). Debes instalar el último [controlador de tu tarjeta](https://www.nvidia.com/Download/index.aspx?lang=es) y el software [NVIDIA CUDA Toolkit](https://developer.nvidia.com/cuda-toolkit). Mira [esta página](https://developer.nvidia.com/video-encode-decode-gpu-support-matrix) para saber si tu tarjeta NVIDIA es compatible. Debes verificar en ambas tablas (NVENC y NVDEC) que tu tarjeta sea compatible con **H.264**. `--hwaccel` se ha verificado exitosamente con la tarjeta GeForce GTX 1060. 


### Carpeta de destino

Obligatorio. Al final de todo debes indicar la carpeta donde se cortarán los videos. Arrastra la carpeta aquí.


## Ejemplos

* Buscar videos en la carpeta `Biblia descargas` y cortarlos en la carpeta `Biblia`

    `python jw-signs "C:\Biblia descargas" "C:\Biblia"`

* Buscar los videos de Génesis en la carpeta `Biblia descargas` y cortarlos con aceleración por hardware en la carpeta `Biblia`

    `python jw-signs "C:\Biblia descargas" --book 1 --hwaccel "C:\Biblia"`

* Cortar el video `nwt_19_Ps_SCH_10_r720P.mp4` en la carpeta `Salmos`

    `python jw-signs "C:\Biblia descargas\nwt_19_Ps_SCH_10_r720P.mp4" "C:\Salmos"`
