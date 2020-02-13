# The `Nelexa\GPlay\Model\ImageInfo` class

## Introduction
Contains information about the image.

## Class synopsis
```php
Nelexa\GPlay\Model\ImageInfo implements JsonSerializable {

    /* Methods */
    public __construct ( string $url , string $filename ) 
    public getUrl ( void ) : string
    public getFilename ( void ) : string
    public getMimeType ( void ) : string
    public getExtension ( void ) : string
    public getWidth ( void ) : int
    public getHeight ( void ) : int
    public getFilesize ( void ) : int
    public asArray ( void ) : array
    public jsonSerialize ( void ) : mixed
}
```

## Table of Contents
* [Nelexa\GPlay\Model\ImageInfo::__construct](ImageInfo%3A%3A__construct) - Creates an object with information about the image saved to disk.
* [Nelexa\GPlay\Model\ImageInfo::getUrl](ImageInfo%3A%3AgetUrl) - Returns the url of the image.
* [Nelexa\GPlay\Model\ImageInfo::getFilename](ImageInfo%3A%3AgetFilename) - Returns the path to save the image file.
* [Nelexa\GPlay\Model\ImageInfo::getMimeType](ImageInfo%3A%3AgetMimeType) - Returns the mime type of the image.
* [Nelexa\GPlay\Model\ImageInfo::getExtension](ImageInfo%3A%3AgetExtension) - Returns the image file extension.
* [Nelexa\GPlay\Model\ImageInfo::getWidth](ImageInfo%3A%3AgetWidth) - Returns the width of the image.
* [Nelexa\GPlay\Model\ImageInfo::getHeight](ImageInfo%3A%3AgetHeight) - Returns the height of the image.
* [Nelexa\GPlay\Model\ImageInfo::getFilesize](ImageInfo%3A%3AgetFilesize) - Returns the size of the image file.
* [Nelexa\GPlay\Model\ImageInfo::asArray](ImageInfo%3A%3AasArray) - Returns class properties as an array.
* [Nelexa\GPlay\Model\ImageInfo::jsonSerialize](ImageInfo%3A%3AjsonSerialize) - Specify data which should be serialized to JSON.


## Sample object content
```php
class Nelexa\GPlay\Model\ImageInfo {
  -getUrl(): string: "https://lh3.googleusercontent.com/lqmtZqtlXcModVqN_SYNpA70UAmZGFJ-aIOY2bQ8wdNvwF-hOYyKuUzFT8c6l5ymBjQ"
  -getFilename(): string: "/tmp/screenshot.png"
  -getMimeType(): string: "image/png"
  -getExtension(): string: "png"
  -getWidth(): int: 480
  -getHeight(): int: 320
  -getFilesize(): int: 376624
  -asArray(): array: …
  -jsonSerialize(): mixed: …
}
```
**Example result as `json`**
```php
<?php
echo json_encode($imageInfo, JSON_PRETTY_PRINT |  JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_LINE_TERMINATORS);
```
Output:
```json
{
    "url": "https://lh3.googleusercontent.com/lqmtZqtlXcModVqN_SYNpA70UAmZGFJ-aIOY2bQ8wdNvwF-hOYyKuUzFT8c6l5ymBjQ",
    "path": "/tmp/screenshot.png",
    "mimeType": "image/png",
    "extension": "png",
    "width": 480,
    "height": 320
}
```
