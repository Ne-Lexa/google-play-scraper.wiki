# The `Nelexa\GPlay\Model\Review` class

## Introduction
Contains review of application on Google Play store.

## Class synopsis
```php
Nelexa\GPlay\Model\Review implements JsonSerializable {

    /* Methods */
    public __construct ( string $id , string $url , string $userName , string $text , Nelexa\GPlay\Model\GoogleImage $avatar , DateTimeInterface | null $date , int $score [, int $likeCount = 0 ] [, Nelexa\GPlay\Model\ReplyReview | null $reply = null ] ) 
    public getId ( void ) : string
    public getUrl ( void ) : string
    public getUserName ( void ) : string
    public getText ( void ) : string
    public getAvatar ( void ) : Nelexa\GPlay\Model\GoogleImage
    public getDate ( void ) : DateTimeInterface | null
    public getScore ( void ) : int
    public getCountLikes ( void ) : int
    public getReply ( void ) : Nelexa\GPlay\Model\ReplyReview | null
    public asArray ( void ) : array
    public jsonSerialize ( void ) : mixed
}
```

## Table of Contents
* [Nelexa\GPlay\Model\Review::__construct](Review%3A%3A__construct) - Creates an Android app review object in the Google Play store.
* [Nelexa\GPlay\Model\Review::getId](Review%3A%3AgetId) - Returns review id.
* [Nelexa\GPlay\Model\Review::getUrl](Review%3A%3AgetUrl) - Returns a review url.
* [Nelexa\GPlay\Model\Review::getUserName](Review%3A%3AgetUserName) - Returns the username of the review author.
* [Nelexa\GPlay\Model\Review::getText](Review%3A%3AgetText) - Returns the text of the review.
* [Nelexa\GPlay\Model\Review::getAvatar](Review%3A%3AgetAvatar) - Returns the user's avatar.
* [Nelexa\GPlay\Model\Review::getDate](Review%3A%3AgetDate) - Returns the date of the review.
* [Nelexa\GPlay\Model\Review::getScore](Review%3A%3AgetScore) - Returns a review rating.
* [Nelexa\GPlay\Model\Review::getCountLikes](Review%3A%3AgetCountLikes) - Returns the count of likes of the review.
* [Nelexa\GPlay\Model\Review::getReply](Review%3A%3AgetReply) - Returns a reply of the review.
* [Nelexa\GPlay\Model\Review::asArray](Review%3A%3AasArray) - Returns class properties as an array.
* [Nelexa\GPlay\Model\Review::jsonSerialize](Review%3A%3AjsonSerialize) - Specify data which should be serialized to JSON.


## See Also
* [Nelexa\GPlay\GPlayApps::getReviews()](GPlayApps%3A%3AgetReviews) - Returns reviews of the Android app in the Google Play store.
* [Nelexa\GPlay\GPlayApps::getAppsInfo()](GPlayApps%3A%3AgetAppsInfo) - Returns detailed information about many android packages.
## Sample object content
```php
class Nelexa\GPlay\Model\Review {
  -getId(): string: "gp:AOqpTOFMuTsTnZti1d87RNpcr8D5P9sPIHSHBRqvjzn9XcMZa3aPM9aSKHS7M9TeTNaBV31mwVSfWqGzkPf5ig"
  -getUrl(): string: "https://play.google.com/store/apps/details?id=ru.yandex.yandexnavi&reviewId=gp%3AAOqpTOFMuTsTnZti1d87RNpcr8D5P9sPIHSHBRqvjzn9XcMZa3aPM9aSKHS7M9TeTNaBV…"
  -getUserName(): string: "İsa Taşkıran"
  -getText(): string: "FIX BACK THE ALTERNATIVE WAYS SELECTION BAR TO THE TOP!!!"
  -getAvatar(): Nelexa\GPlay\Model\GoogleImage: {
    -getUrl(): string: "https://lh3.googleusercontent.com/a-/AAuE7mCjFq2H6NFxtPvKODd_UHR1WE8xV1bzCoOeRUdQ3g=s64"
    -getOriginalSizeUrl(): string: "https://lh3.googleusercontent.com/a-/AAuE7mCjFq2H6NFxtPvKODd_UHR1WE8xV1bzCoOeRUdQ3g=s0"
    -getBinaryImageContent(): string: …
    -__toString(): string: "https://lh3.googleusercontent.com/a-/AAuE7mCjFq2H6NFxtPvKODd_UHR1WE8xV1bzCoOeRUdQ3g=s64"
  }
  -getDate(): ?DateTimeInterface: @1577024013 {
    date: 2019-12-22T14:13:33+00:00
  }
  -getScore(): int: 4
  -getCountLikes(): int: 5
  -getReply(): ?Nelexa\GPlay\Model\ReplyReview: {
    -getDate(): DateTimeInterface: @1577245765 {
      date: 2019-12-25T03:49:25+00:00
    }
    -getText(): string: "Thanks for the comments! We try to take all users requests into account when we work on updates."
    -asArray(): array: …
    -jsonSerialize(): mixed: …
  }
  -asArray(): array: …
  -jsonSerialize(): mixed: …
}
```
**Example result as `json`**
```php
<?php
echo json_encode($review, JSON_PRETTY_PRINT |  JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_LINE_TERMINATORS);
```
Output:
```json
{
    "id": "gp:AOqpTOFMuTsTnZti1d87RNpcr8D5P9sPIHSHBRqvjzn9XcMZa3aPM9aSKHS7M9TeTNaBV31mwVSfWqGzkPf5ig",
    "url": "https://play.google.com/store/apps/details?id=ru.yandex.yandexnavi&reviewId=gp%3AAOqpTOFMuTsTnZti1d87RNpcr8D5P9sPIHSHBRqvjzn9XcMZa3aPM9aSKHS7M9TeTNaBV31mwVSfWqGzkPf5ig",
    "userName": "İsa Taşkıran",
    "text": "FIX BACK THE ALTERNATIVE WAYS SELECTION BAR TO THE TOP!!!",
    "avatar": "https://lh3.googleusercontent.com/a-/AAuE7mCjFq2H6NFxtPvKODd_UHR1WE8xV1bzCoOeRUdQ3g=s64",
    "date": "2019-12-22T14:13:33+00:00",
    "timestamp": 1577024013,
    "score": 4,
    "countLikes": 5,
    "reply": {
        "date": "2019-12-25T03:49:25+00:00",
        "timestamp": 1577245765,
        "text": "Thanks for the comments! We try to take all users requests into account when we work on updates."
    }
}
```
