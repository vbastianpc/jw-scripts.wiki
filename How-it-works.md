## What does it do?

1. Download publications and multimedia files from the site [JW.ORG](jw.org) recursively.

2. Cut sign language videos according to your bookmarks (using the software [ffmpeg](https://www.ffmpeg.org))


## How does it work?

The site [JW.ORG](jw.org) has a lot of publications and multimedia files in hundreds of languages. To obtain the download links, an official search engine is used that delivers the links and other additional information in `JSON` format.

For example, if we want to obtain the links for book number 40 (Matthew) of the Bible (nwt) in Chilean Sign Language (SCH), the url should be:

`https://apps.jw.org/GETPUBMEDIALINKS?output=json&alllangs=0&langwritten=SCH&txtCMSLang=SCH&pub=nwt&booknum=40`

On the other hand, if we would like to obtain the links of the category JW Broadcasting Monthly Programs in Spanish, the url should be:

`https://data.jw-api.org/mediator/v1/categories/S/StudioMonthlyPrograms`


### Is this legal?
Yes.

> You may not:
>
> * Create for distribution purposes, any software applications, tools, or techniques that are specifically made to collect, copy, download, extract, harvest, or scrape data, HTML, images, or text from this site. **(This does not prohibit the distribution of free, non-commercial applications designed to download electronic files such as EPUB, PDF, MP3, and MP4 files from public areas of this site.)**

[_Terms of Use_](https://www.jw.org/en/terms-of-use/) October 21, 2019