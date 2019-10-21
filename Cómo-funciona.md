## ¿Qué es lo que hace?

1. Descarga publicaciones y archivos multimedia del sitio [jw.org](jw.org) recursivamente.

2. Corta videos de lengua de señas según sus marcadores (utilizando el software [ffmpeg](https://www.ffmpeg.org))


## ¿Cómo funciona?

El sitio [jw.org](jw.org) tiene un montón de publicaciones y archivos multimedia en cientos de idiomas. Para obtener los enlaces de descarga, se utiliza un buscador oficial que entrega los enlaces y otra información adicional en formato `JSON`.

Por ejemplo, si queremos obtener los enlaces para el libro número 40 (Mateo) de la Biblia (nwt) en lengua de señas chilena (SCH), la url debería ser:

`https://apps.jw.org/GETPUBMEDIALINKS?output=json&alllangs=0&langwritten=SCH&txtCMSLang=SCH&pub=nwt&booknum=40`


Por otro lado, si quisiéramos obtener los enlaces de la categoría Programas Mensuales de JW Broadcasting en español, la url debe ser:

`https://data.jw-api.org/mediator/v1/categories/S/StudioMonthlyPrograms`


## ¿Es legal?

Sí.

> Sin embargo, debe sujetarse a las siguientes restricciones:
>
> * Crear programas o herramientas informáticos o desarrollar técnicas para recopilar, copiar, descargar o extraer datos, páginas HTML, imágenes o textos de este sitio a fin de distribuirlos. **(No está prohibida la distribución de aplicaciones gratuitas y no comerciales diseñadas para descargar archivos electrónicos —como archivos EPUB, PDF, MP3 y MP4— de las secciones públicas de este sitio)**.

[https://www.jw.org/es/condiciones-de-uso/](https://www.jw.org/es/condiciones-de-uso/) (21 de Octubre de 2019)