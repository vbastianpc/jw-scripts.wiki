Descarga inteligente de la sección [VIDEOS](https://www.jw.org/es/biblioteca/videos/) del sitio [JW.ORG](jw.org) (Antiguamente esta sección se encontraba en el sitio [tv.jw.org](https://tv.jw.org))

## Modo de empleo
`python jwb [opciones] <carpeta de destino>`

En algunas versiones de macOS debes reemplazar `python` por `python3`

### `opciones`
* `--category` Nombre de la(s) categoría(s) o subcategoría(s). Sepáralas con una coma `,` en caso de elegir más de una. Algunos ejemplos:
    * `VODChildren` Toda la categoría Niños
    * `ChildrenWhiteboard` La Pizarra Animada. Esta es una subcategoría de la categoría niños.
    * `VODStudio` Toda la categoría JW Broadcasting
    * `StudioMonthlyPrograms` Programas Mensuales
    * `StudioTalks` Discursos
    * `VideoOnDemand` Todas las categorías. Valor por defecto

    Puedes ir a la sección [VIDEOS](https://www.jw.org/es/biblioteca/videos/) y hacer click en una categoría. En la barra de direcciones de tu navegador verás el nombre de la categoría principal. Si ahora haces click en una video, en la barra de direcciones verás el nombre de la subcategoría.

* `--exclude` Excluye categoría. Sepáralas con una coma `,` en caso de excluir más de una.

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

* `--quality` Calidad del video
    * `720` Valor por defecto
    * `480` 
    * `360` 
    * `240` 

* `--since` Buscar videos más nuevos que la fecha indicada. Formato de fecha `YYYY-MM-DD` 

* `--subtitles-only` Busca sólo el archivo de subtítulo, si está disponible.

* `--burned-subtitles` Preferencia a videos con subtítulos _quemados_. (Antiguamente se hacían videos así. Ahora los subtítulos vienen _adjuntos_ en el video, permitiendo activarlos o desactivarlos)

* `--latest` Busca el video más reciente de la(s) categoría(s) seleccionada(s).

* `--no-download` No descarga nada. Simplemente muestra en pantalla los videos encontrados. Útil para hacer test de pruebas. 

* `--limit-rate` Velocidad límite de descarga. Por defecto tiene un valor bajo para no sobrecargar los servidores `1M` (1 megabyte). `0` para no fijar un límite. Escribe un número seguido del sufijo correspondiente.
    * `K` kilobyte
    * `M` megabyte

### Carpeta de destino
Obligatorio. Al final de todo debes indicar la carpeta donde se descargarán las publicaciones. Se recomienda escribir la ruta entre comillas `""`. Si estás en Windows, encontrarás la ruta en la barra de direcciones de la carpeta abierta. Si estás en macOS, selecciona la carpeta y presiona `Cmd ⌘` + `Alt ⌥` + `C` para copiar la ruta. Si quieres elegir la misma carpeta donde se encuentra `jw-scripts-master`, tan solo escribe `.`


## Ejemplos

* Descargar todos los videos de Programas Mensuales desde Enero de 2019 en español.

    `python jwb --since 2019-01-01 --category StudioMonthlyPrograms "C:\Mis Descargas\"`

* Descargar todos los videos de la categoría Niños excluyendo los de la subcategoría La Pizarra Animada en checo.

    `python jwb  --lang B  --category VODChildren --exclude ChildrenWhiteboard "C:\Mis Descargas\"`

* Descargar sólo los subtítulos la categoría Discursos
    
    `python jwb --category StudioTalks --subtitles-only "C:\Mis Descargas\"`

* Mostrar el listado de videos de la Asamblea de 2018

    `python jwb --category 2018Convention --no-download .`