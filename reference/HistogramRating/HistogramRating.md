# The `Nelexa\GPlay\Model\HistogramRating` class

## Introduction
Contains application rating data as data for histogram creation.

## Class synopsis
```php
Nelexa\GPlay\Model\HistogramRating implements JsonSerializable {

    /* Methods */
    public __construct ( int $fiveStars , int $fourStars , int $threeStars , int $twoStars , int $oneStar ) 
    public getFiveStars ( void ) : int
    public getFourStars ( void ) : int
    public getThreeStars ( void ) : int
    public getTwoStars ( void ) : int
    public getOneStar ( void ) : int
    public asArray ( void ) : array
    public jsonSerialize ( void ) : mixed
}
```

## Table of Contents
* [Nelexa\GPlay\Model\HistogramRating::__construct](HistogramRating%3A%3A__construct) - Creates an object with information about the rating of Android applications from the Google Play store.
* [Nelexa\GPlay\Model\HistogramRating::getFiveStars](HistogramRating%3A%3AgetFiveStars) - Returns the five-star rating of the application.
* [Nelexa\GPlay\Model\HistogramRating::getFourStars](HistogramRating%3A%3AgetFourStars) - Returns the four-star rating of the application.
* [Nelexa\GPlay\Model\HistogramRating::getThreeStars](HistogramRating%3A%3AgetThreeStars) - Returns the three-star rating of the application.
* [Nelexa\GPlay\Model\HistogramRating::getTwoStars](HistogramRating%3A%3AgetTwoStars) - Returns the two-star rating of the application.
* [Nelexa\GPlay\Model\HistogramRating::getOneStar](HistogramRating%3A%3AgetOneStar) - Returns the one-star rating of the application.
* [Nelexa\GPlay\Model\HistogramRating::asArray](HistogramRating%3A%3AasArray) - Returns class properties as an array.
* [Nelexa\GPlay\Model\HistogramRating::jsonSerialize](HistogramRating%3A%3AjsonSerialize) - Specify data which should be serialized to JSON.


## See Also
* [Nelexa\GPlay\GPlayApps::getAppsInfo()](GPlayApps%3A%3AgetAppsInfo) - Returns detailed information about many android packages.
* [Nelexa\GPlay\GPlayApps::getAppInLocales()](GPlayApps%3A%3AgetAppInLocales) - Returns detailed information about an application from the Google Play store for an array of locales.
* [Nelexa\GPlay\GPlayApps::getAppInfoForAvailableLocales()](GPlayApps%3A%3AgetAppInfoForAvailableLocales) - Returns detailed information about the application in all available locales.
## Sample object content
```php
class Nelexa\GPlay\Model\HistogramRating {
  -getFiveStars(): int: 476356
  -getFourStars(): int: 69027
  -getThreeStars(): int: 39210
  -getTwoStars(): int: 20212
  -getOneStar(): int: 52197
  -asArray(): array: …
  -jsonSerialize(): mixed: …
}
```
**Example result as `json`**
```php
<?php
echo json_encode($histogramRating, JSON_PRETTY_PRINT |  JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_LINE_TERMINATORS);
```
Output:
```json
{
    "five": 476356,
    "four": 476356,
    "three": 39210,
    "two": 20212,
    "one": 52197
}
```
