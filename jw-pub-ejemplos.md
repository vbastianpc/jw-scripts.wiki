Descarga publicaciones en formato pdf, mp3, epub, jwpub, rtf, zip, m4v o mp4 del sitio [JW.ORG](jw.org)


## Modo de empleo

`python jw-pub [pub] [opciones] [carpeta de destino]`

### `pub`
Obligatorio. Código de la publicación, por ejemplo:

`ia` Ejemplos de fe

`fg` Buenas noticias

`wp201901` La Atalaya (ed. para el público) Núm. 1, 2019 (Enero)

`w201909` La Atalaya (ed. estudio) Septiembre de 2019

`g201903` ¡Despertad! Núm. 1, 2019 (Marzo)

Puedes encontrar más códigos de publicaciones en [WOL](wol.jw.org)


### Opciones

Opcional.

* `--type` Tipo formato. Opciones válidas:

    `video` mp4, m4v

    `audio` mp3

    `pdf` pdf

    `epub` epub

`python jw-pub nwt --lang SCH --type video "C:\Mis Descargas\"`

`python jw-pub bh --lang S --type pdf "C:\Mis Descargas\"`

`python jw-pub w201910 --lang E --type pdf "C:\Mis Descargas\"`



--lang [código del idioma]

--type [tipo de contenido]

--download

--quality [calidad del video]

--book [libro de la Biblia]

