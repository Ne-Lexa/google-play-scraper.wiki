# The `Nelexa\GPlay\Model\App` class

## Introduction
Contains basic information about the application from the Google Play store.

Some sections, such as search, similar applications, applications categories, etc. display
a list of applications with limited data. To get detailed information about the application,
you must call the appropriate method in the class [Nelexa\GPlay\GPlayApps](GPlayApps).

## Class synopsis
```php
Nelexa\GPlay\Model\App extends Nelexa\GPlay\Model\AppId implements JsonSerializable {

    /* Methods */
    public getId ( void ) : string
    public getLocale ( void ) : string
    public getCountry ( void ) : string
    public getUrl ( void ) : string
    public getFullUrl ( void ) : string
    public getName ( void ) : string
    public getSummary ( void ) : string | null
    public getDeveloper ( void ) : Nelexa\GPlay\Model\Developer
    public getIcon ( void ) : Nelexa\GPlay\Model\GoogleImage
    public getScore ( void ) : float
    public getPriceText ( void ) : string | null
    public isFree ( void ) : bool
    public asArray ( void ) : array
    public jsonSerialize ( void ) : mixed
}
```

## Table of Contents
* [Nelexa\GPlay\Model\App::getId](App%3A%3AgetId) - Returns the application ID (android package name).
* [Nelexa\GPlay\Model\App::getLocale](App%3A%3AgetLocale) - Returns the locale (site language) for which the information was received.
* [Nelexa\GPlay\Model\App::getCountry](App%3A%3AgetCountry) - Returns the country of the request for information about the application.
* [Nelexa\GPlay\Model\App::getUrl](App%3A%3AgetUrl) - Returns the URL of the application page in the Google Play store.
* [Nelexa\GPlay\Model\App::getFullUrl](App%3A%3AgetFullUrl) - Returns the full URL of the app's page on Google Play, specifying the locale and country of the request.
* [Nelexa\GPlay\Model\App::getName](App%3A%3AgetName) - Returns application name.
* [Nelexa\GPlay\Model\App::getSummary](App%3A%3AgetSummary) - Returns application summary.
* [Nelexa\GPlay\Model\App::getDeveloper](App%3A%3AgetDeveloper) - Returns application developer.
* [Nelexa\GPlay\Model\App::getIcon](App%3A%3AgetIcon) - Returns application icon.
* [Nelexa\GPlay\Model\App::getScore](App%3A%3AgetScore) - Returns application rating on a five-point scale.
* [Nelexa\GPlay\Model\App::getPriceText](App%3A%3AgetPriceText) - Returns the price of the application.
* [Nelexa\GPlay\Model\App::isFree](App%3A%3AisFree) - Checks that this application is free.
* [Nelexa\GPlay\Model\App::asArray](App%3A%3AasArray) - Returns class properties as an array.
* [Nelexa\GPlay\Model\App::jsonSerialize](App%3A%3AjsonSerialize) - Specify data which should be serialized to JSON.


## See Also
* [Nelexa\GPlay\Model\AppId](AppId) - Application ID, application locale and country.
* [Nelexa\GPlay\GPlayApps::search()](GPlayApps%3A%3Asearch) - Returns a list of applications from the Google Play store for a search query.
* [Nelexa\GPlay\GPlayApps::getSimilarApps()](GPlayApps%3A%3AgetSimilarApps) - Returns a list of similar applications in the Google Play store.
* [Nelexa\GPlay\GPlayApps::getDeveloperApps()](GPlayApps%3A%3AgetDeveloperApps) - Returns a list of developer applications in the Google Play store.
* [Nelexa\GPlay\GPlayApps::getTopApps()](GPlayApps%3A%3AgetTopApps) - Returns a list of applications with basic information from the category and collection of the Google Play store.
## Sample object content
```php
class Nelexa\GPlay\Model\App {
  -getId(): string: "jp.co.ofcr.cm00"
  -getLocale(): string: "en_US"
  -getCountry(): string: "us"
  -getUrl(): string: "https://play.google.com/store/apps/details?id=jp.co.ofcr.cm00"
  -getFullUrl(): string: "https://play.google.com/store/apps/details?id=jp.co.ofcr.cm00&hl=en_US&gl=us"
  -getName(): string: "Cooking Mama: Let's cook!"
  -getSummary(): ?string: "Make scrumptious food and serve it!"
  -getDeveloper(): Nelexa\GPlay\Model\Developer: {
    -getId(): string: "5667641639682181100"
    -getUrl(): string: "https://play.google.com/store/apps/dev?id=5667641639682181100"
    -getName(): string: "Office Create Corp."
    -getDescription(): ?string: null
    -getWebsite(): ?string: null
    -getIcon(): ?Nelexa\GPlay\Model\GoogleImage: null
    -getCover(): ?Nelexa\GPlay\Model\GoogleImage: null
    -getEmail(): ?string: null
    -getAddress(): ?string: null
    -asArray(): array: …
    -jsonSerialize(): mixed: …
  }
  -getIcon(): Nelexa\GPlay\Model\GoogleImage: {
    -getUrl(): string: "https://lh3.googleusercontent.com/51LDykvVt4B1EOfov5NmwGlHLbJ7kMd56kT7hcJb_-fUmgolJi8yJ4_mpaV8cijxSYw"
    -getOriginalSizeUrl(): string: "https://lh3.googleusercontent.com/51LDykvVt4B1EOfov5NmwGlHLbJ7kMd56kT7hcJb_-fUmgolJi8yJ4_mpaV8cijxSYw=s0"
    -getBinaryImageContent(): string: …
    -__toString(): string: "https://lh3.googleusercontent.com/51LDykvVt4B1EOfov5NmwGlHLbJ7kMd56kT7hcJb_-fUmgolJi8yJ4_mpaV8cijxSYw"
  }
  -getScore(): float: 4.365493
  -getPriceText(): ?string: null
  -isFree(): bool: true
  -asArray(): array: …
  -jsonSerialize(): mixed: …
}
```
**Example result as `json`**
```php
<?php
echo json_encode($app, JSON_PRETTY_PRINT |  JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_LINE_TERMINATORS);
```
Output:
```json
{
    "id": "jp.co.ofcr.cm00",
    "url": "https://play.google.com/store/apps/details?id=jp.co.ofcr.cm00",
    "locale": "en_US",
    "country": "us",
    "name": "Cooking Mama: Let's cook!",
    "summary": "Make scrumptious food and serve it!",
    "developer": {
        "id": "5667641639682181100",
        "url": "https://play.google.com/store/apps/dev?id=5667641639682181100",
        "name": "Office Create Corp.",
        "description": null,
        "website": null,
        "icon": null,
        "cover": null,
        "email": null,
        "address": null
    },
    "icon": "https://lh3.googleusercontent.com/51LDykvVt4B1EOfov5NmwGlHLbJ7kMd56kT7hcJb_-fUmgolJi8yJ4_mpaV8cijxSYw",
    "score": 4.365493,
    "priceText": null
}
```
