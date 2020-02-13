# The `Nelexa\GPlay\Model\ReplyReview` class

## Introduction
Contains the developer’s reply to a review in the Google Play store.

## Class synopsis
```php
Nelexa\GPlay\Model\ReplyReview implements JsonSerializable {

    /* Methods */
    public __construct ( DateTimeInterface $date , string $text ) 
    public getDate ( void ) : DateTimeInterface
    public getText ( void ) : string
    public asArray ( void ) : array
    public jsonSerialize ( void ) : mixed
}
```

## Table of Contents
* [Nelexa\GPlay\Model\ReplyReview::__construct](ReplyReview%3A%3A__construct) - Creates an object with information about the developer’s response to a review of an application in the Google Play store.
* [Nelexa\GPlay\Model\ReplyReview::getDate](ReplyReview%3A%3AgetDate) - Returns reply date.
* [Nelexa\GPlay\Model\ReplyReview::getText](ReplyReview%3A%3AgetText) - Returns reply text.
* [Nelexa\GPlay\Model\ReplyReview::asArray](ReplyReview%3A%3AasArray) - Returns class properties as an array.
* [Nelexa\GPlay\Model\ReplyReview::jsonSerialize](ReplyReview%3A%3AjsonSerialize) - Specify data which should be serialized to JSON.


## See Also
* [Nelexa\GPlay\Model\Review](Review) - Contains review of application on Google Play store.
* [Nelexa\GPlay\GPlayApps::getReviews()](GPlayApps%3A%3AgetReviews) - Returns reviews of the Android app in the Google Play store.
## Sample object content
```php
class Nelexa\GPlay\Model\ReplyReview {
  -getDate(): DateTimeInterface: @1577245765 {
    date: 2019-12-25T03:49:25+00:00
  }
  -getText(): string: "Thanks for the comments! We try to take all users requests into account when we work on updates."
  -asArray(): array: …
  -jsonSerialize(): mixed: …
}
```
**Example result as `json`**
```php
<?php
echo json_encode($replyReview, JSON_PRETTY_PRINT |  JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_LINE_TERMINATORS);
```
Output:
```json
{
    "date": "2019-12-25T03:49:25+00:00",
    "timestamp": 1577245765,
    "text": "Thanks for the comments! We try to take all users requests into account when we work on updates."
}
```
