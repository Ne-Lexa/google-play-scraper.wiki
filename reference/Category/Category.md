# The `Nelexa\GPlay\Model\Category` class

## Introduction
Contains application category information in the Google Play store.

## Class synopsis
```php
Nelexa\GPlay\Model\Category implements JsonSerializable {

    /* Methods */
    public __construct ( string $id , string $name ) 
    public getId ( void ) : string
    public getName ( void ) : string
    public isGamesCategory ( void ) : bool
    public isFamilyCategory ( void ) : bool
    public isApplicationCategory ( void ) : bool
    public asArray ( void ) : array
    public jsonSerialize ( void ) : mixed
}
```

## Table of Contents
* [Nelexa\GPlay\Model\Category::__construct](Category%3A%3A__construct) - Creates an object with application category information.
* [Nelexa\GPlay\Model\Category::getId](Category%3A%3AgetId) - Returns category id.
* [Nelexa\GPlay\Model\Category::getName](Category%3A%3AgetName) - Returns category name.
* [Nelexa\GPlay\Model\Category::isGamesCategory](Category%3A%3AisGamesCategory) - Checks if a category is a category with games.
* [Nelexa\GPlay\Model\Category::isFamilyCategory](Category%3A%3AisFamilyCategory) - Checks if a category is a family category.
* [Nelexa\GPlay\Model\Category::isApplicationCategory](Category%3A%3AisApplicationCategory) - Checks whether a category is a category with applications.
* [Nelexa\GPlay\Model\Category::asArray](Category%3A%3AasArray) - Returns class properties as an array.
* [Nelexa\GPlay\Model\Category::jsonSerialize](Category%3A%3AjsonSerialize) - Specify data which should be serialized to JSON.


## See Also
* [Nelexa\GPlay\GPlayApps::getCategories()](GPlayApps%3A%3AgetCategories) - Returns an array of application categories from the Google Play store.
* [Nelexa\GPlay\GPlayApps::getCategoriesForLocales()](GPlayApps%3A%3AgetCategoriesForLocales) - Returns an array of application categories from the Google Play store for the locale array.
* [Nelexa\GPlay\GPlayApps::getCategoriesForAvailableLocales()](GPlayApps%3A%3AgetCategoriesForAvailableLocales) - Returns an array of categories from the Google Play store for all available locales.
## Sample object content
```php
class Nelexa\GPlay\Model\Category {
  -getId(): string: "BUSINESS"
  -getName(): string: "Business"
  -isGamesCategory(): bool: false
  -isFamilyCategory(): bool: false
  -isApplicationCategory(): bool: true
  -asArray(): array: …
  -jsonSerialize(): mixed: …
}
```
**Example result as `json`**
```php
<?php
echo json_encode($category, JSON_PRETTY_PRINT |  JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_LINE_TERMINATORS);
```
Output:
```json
{
    "id": "BUSINESS",
    "name": "Business"
}
```
