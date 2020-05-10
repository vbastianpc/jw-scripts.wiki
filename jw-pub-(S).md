Descarga inteligente de publicaciones en formato pdf, mp3, epub, rtf, zip, m4v o mp4 del sitio [JW.ORG](jw.org).

¿Inteligente? Sí. Si tenías una publicación y la intentas descargar nuevamente, simplemente no se descargará. Y si tenías una versión antigua, será reemplazada por la nueva.


## Modo de empleo
Esta es la estructura del comando.

`python jw-pub <publicación> [opciones] <carpeta de destino>`

### `publicación`
Obligatorio. Código de la publicación, por ejemplo:

* `nwt` La Biblia. Traducción del Nuevo Mundo (edición del 2013).

* `ia` Ejemplos de fe

* `fg` Buenas noticias

* `wp201901` La Atalaya (ed. para el público) Núm. 1, 2019 (Enero)

* `w201909` La Atalaya (ed. estudio) Septiembre de 2019

* `g201903` ¡Despertad! Núm. 1, 2019 (Marzo)

* `osg` Canciones de JW Broadcasting


Puedes encontrar más códigos de publicaciones en [wol](wol.jw.org), la biblioteca en línea.


### Opciones

* `--type` Tipo formato. Opciones válidas:
    * `video` mp4, m4v. Valor por defecto.
    * `audio` mp3
    * `pdf` pdf
    * `epub+zip` epub
    * `rtf` Archivo de texto enriquecido
    * `zip` Esta opción es una caja de sorpresas. Puedes encontrar archivos de audio, video, epub, en braile, etc

* `--lang` Código del idioma. Si ingresas un código de idioma incorrecto, el programa te mostrará los idiomas válidos. Algunos ejemplos son:
    * `S` Español. Valor por defecto.
    * `E` Inglés
    * `F` Francés
    * `B` Checo
    * `I` Italiano
    * `T` Portugués (Brasil)
    * `SCH` Lengua de señas chilena
    * `ASL` Lenguaje de señas americana
    * `LSB` Lenguaje de señas brasileña
    * `ISL` Lenguaje de señas italiana

* `--no-download` No descarga nada. Sólo analiza las publicaciones elegidas

* `--quality` Tiene sentido si la usas en combinación con `--type video`
    * `720` Valor por defecto
    * `480` 
    * `360` 
    * `240` 


* `--book` Número de libro. Por defecto `0`. Si la usas en combinación con la Biblia (`nwt` o `bi12`), seleccionas un libro específico.

### Carpeta de destino

Obligatorio. Carpeta donde se descargarán las publicaciones. Arrastra la carpeta y suéltala en la ventana de comandos para que aparezca la ruta completa.


## Ejemplos

* Descargar todos los videos de la Biblia en lenguaje de señas chilena en calidad 720p.

    `python jw-pub nwt --lang SCH "C:\Mis Descargas"`

* Descargar los videos del libro de _Marcos_ en lenguaje de señas chilena en calidad 720p.

    `python jw-pub nwt --lang SCH --book 41 "C:\Mis Descargas"`

* Descargar el folleto _Buenas noticias_ en español en formato pdf.

    `python jw-pub fg --type pdf "C:\Mis Descargas"`

* Descargar los audios de la Atalaya (ed. estudio) de Octubre de 2019 en inglés.

    `python jw-pub w201910 --lang E --type audio "C:\Mis Descargas"`

