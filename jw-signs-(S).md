Corta los videos de la Biblia en lengua de señas. Por versículos. Ordenados en subcarpetas. En cualquier idioma. Inteligentemente. Automáticamente.

Sólo cortará los versículos que te falten. O de los cuales exista una versión actualizada.

## Modo de empleo

Esta es la estructura del comando.

`python jw-signs <input> [opciones] <carpeta de destino>`

### `input`

Obligatorio. Ruta donde están los videos que quieres cortar, o la ruta de un archivo de video específico. Arrastra la carpeta o el video y suéltala en la ventana de comandos.


### `opciones`

* `--book` Escribe un número correspondiente al libro de la Biblia. Si quieres elegir varios libros, sepáralos con comas. Por defecto `0`, lo que significa que seleccionará todos.

* `--chapter` Selecciona uno o varios capítulos, separados por comas. Por defecto `0`, lo que significa que seleccionará todos.

* `--hevc` Elige esta opción si quieres utilizar la codificación **H.265**, llamado también **HEVC** (High Efficiency Video Coding). Este es el último y más avanzado estándard de compresión de video. Disminuye el tamaño de los videos manteniendo la calidad, a costa de tardar más en la transcodificación. Si tu equipo está muy limitado de recursos, no uses esta opción, ya que transcodificar y reproducir un video con este códec requiere más capacidad de procesamiento. En ese caso, se utilizará la codificación por defecto: **H.264**.

* `--hwaccel` Cortar videos con aceleración por hardware (sólo tarjetas NVIDIA). Transcodificar videos con una tarjeta gráfica es mucho más rápido que usar el procesador, pero el tamaño de los videos será mayor. Para usar esta opción debes instalar el último [controlador de tu tarjeta](https://www.nvidia.com/Download/index.aspx?lang=es) y el software [NVIDIA CUDA Toolkit](https://developer.nvidia.com/cuda-toolkit). Mira [esta página](https://developer.nvidia.com/video-encode-decode-gpu-support-matrix) para saber si tu tarjeta NVIDIA es compatible. Debes verificar en las tablas NVENC y NVDEC que tu tarjeta sea compatible con **H.264** o **H.265**. 

    Hemos comparado la tarjeta gráfica GeForce GTX 1060 con el procesador i3-8100. Los resultados indican que es 3.1 veces más rápido, pero el tamaño de los videos aumenta 55%.

| ![i3-8100 vs GTX 1060](https://github.com/vbastianpc/jw-scripts/blob/master/bar.png) | 
|:--:| 
| *(a) Velocidad de transcodificación. Más es mejor. <br/>(b) Tamaño de los videos transcodificados. Menos es mejor.* |


### `carpeta de destino`

Obligatorio. Se crearán automáticamente subcarpetas con los nombres de los libros de la Biblia, donde serán cortados los versículos. Arrastra la carpeta de destino y suéltala en la ventana de comandos. Recomendación: usa una carpeta diferente que la usada en `<input>`.


## Ejemplos

* Buscar todos los videos en la carpeta `Biblia descargas` y cortarlos en la carpeta `Biblia`

    `python jw-signs "C:\Biblia descargas" "C:\Biblia"`

<br/>

* Buscar los videos de Génesis en la carpeta `Biblia descargas` y cortarlos en la carpeta `Biblia` usando la tarjeta de video.

    `python jw-signs "C:\Biblia descargas" --book 1 --hwaccel "C:\Biblia"`

<br/>

* Buscar los videos de Mateo y Marcos en la carpeta `Biblia descargas` y cortarlos en la carpeta `Biblia` usando la codificación HEVC 

    `python jw-signs "C:\Biblia descargas" --book 40,41 --hevc "C:\Biblia"`

<br/>

* Buscar el capítulo 90 del libro de Salmos en la carpeta `Biblia descargas` y cortarlos en la carpeta `Biblia`

    `python jw-signs "C:\Biblia descargas" --book 19 --chapter 90 --hevc "C:\Biblia"`

<br/>

* Cortar el video `nwt_19_Ps_SCH_10_r720P.mp4` en la carpeta `Biblia`

    `python jw-signs "C:\Biblia descargas\nwt_19_Ps_SCH_10_r720P.mp4" "C:\Biblia"`
