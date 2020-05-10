Corta los videos de la Biblia en lengua de señas. Por versículos. Ordenados en subcarpetas. En cualquier idioma. Inteligentemente. Automáticamente.

Sólo cortará los versículos que te falten. O de los cuales exista una versión actualizada.

## Modo de empleo

Esta es la estructura del comando.

`python jw-signs <input> [opciones] <carpeta de destino>`

### `input`

Obligatorio. Ruta de un archivo de video, o la carpeta donde están los videos descargados. Arrastra el archivo de video o la carpeta y suéltala en la ventana de comandos.


### `opciones`

* `--book` Selecciona un solo libro de la Biblia

* `--hwaccel` Avanzado. Cortar videos con aceleración por hardware (sólo tarjetas NVIDIA). Debes instalar el último [controlador de tu tarjeta](https://www.nvidia.com/Download/index.aspx?lang=es) y el software [NVIDIA CUDA Toolkit](https://developer.nvidia.com/cuda-toolkit). Mira [esta página](https://developer.nvidia.com/video-encode-decode-gpu-support-matrix) para saber si tu tarjeta NVIDIA es compatible. Debes verificar en ambas tablas (NVENC y NVDEC) que tu tarjeta sea compatible con **H.264**. `--hwaccel` se ha verificado exitosamente con la tarjeta GeForce GTX 1060. 


### Carpeta de destino

Obligatorio. En la carpta de destino se crearán subcarpetas con los nombres de los libros de la Biblia, donde serán cortados los versículos. Arrastra la carpeta de destino y suéltala en la ventana de comandos. Recomendación: usa una carpeta diferente que la usada en `<input>`.


## Ejemplos

* Buscar videos en la carpeta `Biblia descargas` y cortarlos en la carpeta `Biblia`

    `python jw-signs "C:\Biblia descargas" "C:\Biblia"`

<br/>

* Buscar los videos de Génesis en la carpeta `Biblia descargas` y cortarlos con aceleración por hardware en la carpeta `Biblia`

    `python jw-signs "C:\Biblia descargas" --book 1 --hwaccel "C:\Biblia"`

<br/>


* Cortar el video `nwt_19_Ps_SCH_10_r720P.mp4` en la carpeta `Biblia`

    `python jw-signs "C:\Biblia descargas\nwt_19_Ps_SCH_10_r720P.mp4" "C:\Biblia"`
