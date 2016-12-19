Proposal for allowed MIME types in Morty.

## Basic HTML
* text/html
* application/xhtml+xml
* text/css

## Images
See http://iamajin.blogspot.fr/2014/11/when-gifs-serve-javascript.html

* image/gif
* image/png
* image/jpeg
* image/pjpeg
* image/gif
* image/tiff
* image/vnd.microsoft.icon

## Texts
force ```Content-Disposition: attachment;...``` for more safety 

* text/csv
* text/tab-separated-value
* text/plain

## Text / API
* application/json

## Documents
Security risk if it can be included in web page directly : force ```Content-Disposition: attachment;...```

* application/x-latex
* application/pdf
* application/vnd.oasis.opendocument.text
* application/vnd.oasis.opendocument.spreadsheet
* application/vnd.oasis.opendocument.presentation
* application/vnd.oasis.opendocument.graphics

## Fonts
Security risks but there is https://github.com/khaledhosny/ots (and http://stackoverflow.com/questions/1713214/how-to-use-c-in-go )

* application/font-otf
* application/font-ttf
* application/font-woff
* application/vnd.ms-fontobject

## Compressed archives
Security risk if it can be included in web page directly  : force ```Content-Disposition: attachment;...```
* application/zip
* application/gzip
* application/x-compressed
* application/x-gtar
* application/x-compress
* application/octet-stream