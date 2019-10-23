Intelligent download of publications in pdf, mp3, epub, rtf, zip, m4v or mp4 format from the site [JW.ORG](jw.org).

If you already had downloaded publications, they are not downloaded again. If you have an old version of the publication, it is replaced by the new one.


## How to use

`python jw-pub <pub> [options] <destination folder>`

In some versions of macOS you must replace `python` with` python3`

### `pub`
Required. Publication code, for example:

* `ia` Examples of faith

* `fg` Good news

* `wp201901` The Watchtower (ed. for the public) No. 1, 2019 (January)

* `w201909` The Watchtower (studio ed.) September 2019

* `g201903` Awake! No. 1, 2019 (March)

You can find more publication codes at [WOL](https://wol.jw.org)


### Options

* `--type` Format type. Valid options:
    * `video` mp4, m4v. Default value.
    * `audio` mp3
    * `pdf` pdf
    * `epub + zip` epub
    * `rtf` Rich text file
    * `zip` This option is a box of surprises. You can find audio, video, epub, braile, etc. files

* `--lang` Language code. If you enter an incorrect language code, the program will show you the valid languages. Some examples are:
    * `S` Spanish. Default value.
    * `E` English
    * `F` French
    * `B` Czech
    * `I` Italian
    * `T` Portuguese (Brazil)
    * `SCH` Chilean Sign Language
    * `ASL` American Sign Language
    * `LSB` Brazilian Sign Language
    * `ISL` Italian Sign Language

* `--no-download` Do not download anything. Only analyze the chosen publications

* `--quality` It makes sense if you use it in combination with` --type video`
    * `720` Default value
    * `480`
    * `360`
    * `240`

* `--book` Book number. Default `0`. If you use it in combination with the Bible (`nwt` or` bi12`), you select a specific book.

### Destination folder

Required. At the end of everything you must indicate the folder where the publications will be downloaded. It is recommended to enter the path in quotes `" "`. If you are on Windows, you will find the path in the address bar of the open folder. If you are in macOS, select the folder and press `Cmd ⌘` +` Alt ⌥` + `C` to copy the path. If you want to choose the same folder where `jw-scripts-master` is located, just type` .`


## Examples

* Download all the videos of the Bible in Chilean sign language in 720p quality.

    `python jw-pub nwt --lang SCH "C:\My Downloads\"`

* Download videos from the _Marcos_ book in Chilean sign language in 720p quality.

    `python jw-pub nwt --lang SCH --book 41 "C:\My Downloads\"`

* Download the brochure _Good news_ in Spanish in pdf format.

    `python jw-pub fg --type pdf "C:\My Downloads\"`

* Download the Watchtower audios (studio ed.) Of October 2019 in English.

    `python jw-pub w201910 --lang E --type audio "C:\My Downloads\"`