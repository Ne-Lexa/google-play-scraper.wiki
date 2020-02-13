# The `Nelexa\GPlay\Model\AppId` class

## Introduction
Contains the application ID, as well as the locale and country for which the information was or will be obtained.

This class is the base class for [Nelexa\GPlay\Model\App](App) and [Nelexa\GPlay\Model\AppInfo](AppInfo).

## Class synopsis
```php
Nelexa\GPlay\Model\AppId {

    /* Methods */
    public __construct ( string $id [, string $locale = "en_US" ] [, string $country = "us" ] ) 
    public getId ( void ) : string
    public getLocale ( void ) : string
    public getCountry ( void ) : string
    public getUrl ( void ) : string
    public getFullUrl ( void ) : string
}
```

## Table of Contents
* [Nelexa\GPlay\Model\AppId::__construct](AppId%3A%3A__construct) - Creates an \Nelexa\GPlay\Model\AppId object.
* [Nelexa\GPlay\Model\AppId::getId](AppId%3A%3AgetId) - Returns the application ID (android package name).
* [Nelexa\GPlay\Model\AppId::getLocale](AppId%3A%3AgetLocale) - Returns the locale (site language) for which the information was received.
* [Nelexa\GPlay\Model\AppId::getCountry](AppId%3A%3AgetCountry) - Returns the country of the request for information about the application.
* [Nelexa\GPlay\Model\AppId::getUrl](AppId%3A%3AgetUrl) - Returns the URL of the application page in the Google Play store.
* [Nelexa\GPlay\Model\AppId::getFullUrl](AppId%3A%3AgetFullUrl) - Returns the full URL of the app's page on Google Play, specifying the locale and country of the request.


## See Also
* [Nelexa\GPlay\Model\App](App) - Contains basic information about the application from the Google Play store.
* [Nelexa\GPlay\Model\AppInfo](AppInfo) - Contains detailed information about the application from the Google Play store.
## Sample object content
```php
class Nelexa\GPlay\Model\AppId {
  -getId(): string: "jp.co.ofcr.cm00"
  -getLocale(): string: "en_US"
  -getCountry(): string: "us"
  -getUrl(): string: "https://play.google.com/store/apps/details?id=jp.co.ofcr.cm00"
  -getFullUrl(): string: "https://play.google.com/store/apps/details?id=jp.co.ofcr.cm00&hl=en_US&gl=us"
}
```
