# The `Nelexa\GPlay\Model\Video` class

## Introduction
Contains promo video data.

## Class synopsis
```php
Nelexa\GPlay\Model\Video implements JsonSerializable {

    /* Methods */
    public __construct ( string $imageUrl , string $videoUrl ) 
    public getImageUrl ( void ) : string
    public getVideoUrl ( void ) : string
    public getYoutubeId ( void ) : string | null
    public asArray ( void ) : array
    public jsonSerialize ( void ) : mixed
}
```

## Table of Contents
* [Nelexa\GPlay\Model\Video::__construct](Video%3A%3A__construct) - Creates an object with information about the promo video for Android application.
* [Nelexa\GPlay\Model\Video::getImageUrl](Video%3A%3AgetImageUrl) - Returns the video thumbnail url.
* [Nelexa\GPlay\Model\Video::getVideoUrl](Video%3A%3AgetVideoUrl) - Returns the video url.
* [Nelexa\GPlay\Model\Video::getYoutubeId](Video%3A%3AgetYoutubeId) - Returns a YouTube id.
* [Nelexa\GPlay\Model\Video::asArray](Video%3A%3AasArray) - Returns class properties as an array.
* [Nelexa\GPlay\Model\Video::jsonSerialize](Video%3A%3AjsonSerialize) - Specify data which should be serialized to JSON.


## See Also
* [Nelexa\GPlay\GPlayApps::getAppsInfo()](GPlayApps%3A%3AgetAppsInfo) - Returns detailed information about many android packages.
* [Nelexa\GPlay\GPlayApps::getAppInLocales()](GPlayApps%3A%3AgetAppInLocales) - Returns detailed information about an application from the Google Play store for an array of locales.
* [Nelexa\GPlay\GPlayApps::getAppInfoForAvailableLocales()](GPlayApps%3A%3AgetAppInfoForAvailableLocales) - Returns detailed information about the application in all available locales.
## Sample object content
```php
class Nelexa\GPlay\Model\Video {
  -getImageUrl(): string: "https://i.ytimg.com/vi/CIyPDJYtVhw/hqdefault.jpg"
  -getVideoUrl(): string: "https://www.youtube.com/embed/CIyPDJYtVhw?ps=play&vq=large&rel=0&autohide=1&showinfo=0"
  -getYoutubeId(): ?string: "CIyPDJYtVhw"
  -asArray(): array: …
  -jsonSerialize(): mixed: …
}
```
**Example result as `json`**
```php
<?php
echo json_encode($video, JSON_PRETTY_PRINT |  JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_LINE_TERMINATORS);
```
Output:
```json
{
    "thumbUrl": "https://i.ytimg.com/vi/CIyPDJYtVhw/hqdefault.jpg",
    "videoUrl": "https://www.youtube.com/embed/CIyPDJYtVhw?ps=play&vq=large&rel=0&autohide=1&showinfo=0"
}
```
