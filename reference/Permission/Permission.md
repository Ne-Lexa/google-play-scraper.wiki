# The `Nelexa\GPlay\Model\Permission` class

## Introduction
Contains information about application permissions.

## Class synopsis
```php
Nelexa\GPlay\Model\Permission implements JsonSerializable {

    /* Methods */
    public __construct ( string $label , Nelexa\GPlay\Model\GoogleImage $icon , string[] $permissions ) 
    public getLabel ( void ) : string
    public getIcon ( void ) : Nelexa\GPlay\Model\GoogleImage
    public getPermissions ( void ) : string[]
    public asArray ( void ) : array
    public jsonSerialize ( void ) : mixed
}
```

## Table of Contents
* [Nelexa\GPlay\Model\Permission::__construct](Permission%3A%3A__construct) - Permission constructor.
* [Nelexa\GPlay\Model\Permission::getLabel](Permission%3A%3AgetLabel)
* [Nelexa\GPlay\Model\Permission::getIcon](Permission%3A%3AgetIcon)
* [Nelexa\GPlay\Model\Permission::getPermissions](Permission%3A%3AgetPermissions)
* [Nelexa\GPlay\Model\Permission::asArray](Permission%3A%3AasArray) - Returns class properties as an array.
* [Nelexa\GPlay\Model\Permission::jsonSerialize](Permission%3A%3AjsonSerialize) - Specify data which should be serialized to JSON.


## Sample object content
```php
class Nelexa\GPlay\Model\Permission {
  -getLabel(): string: "Other"
  -getIcon(): Nelexa\GPlay\Model\GoogleImage: {
    -getUrl(): string: "https://lh3.googleusercontent.com/pkKXoPl5q7n8T0s7KREtdvUZn1PLRgx-Ox0t4tkO8af4JpgGbyAxLBTsvEKKBCjwBACQsZisSYNmHPGbBA"
    -getOriginalSizeUrl(): string: "https://lh3.googleusercontent.com/pkKXoPl5q7n8T0s7KREtdvUZn1PLRgx-Ox0t4tkO8af4JpgGbyAxLBTsvEKKBCjwBACQsZisSYNmHPGbBA=s0"
    -getBinaryImageContent(): string: …
    -__toString(): string: "https://lh3.googleusercontent.com/pkKXoPl5q7n8T0s7KREtdvUZn1PLRgx-Ox0t4tkO8af4JpgGbyAxLBTsvEKKBCjwBACQsZisSYNmHPGbBA"
  }
  -getPermissions(): array: array:6 [
    0 => "receive data from Internet"
    1 => "view network connections"
    …
  ]
  -asArray(): array: …
  -jsonSerialize(): mixed: …
}
```
**Example result as `json`**
```php
<?php
echo json_encode($permission, JSON_PRETTY_PRINT |  JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_LINE_TERMINATORS);
```
Output:
```json
{
    "label": "Other",
    "icon": "https://lh3.googleusercontent.com/pkKXoPl5q7n8T0s7KREtdvUZn1PLRgx-Ox0t4tkO8af4JpgGbyAxLBTsvEKKBCjwBACQsZisSYNmHPGbBA",
    "permissions": [
        "receive data from Internet",
        "view network connections",
        "control vibration",
        "full network access",
        "prevent device from sleeping",
        "Google Play license check"
    ]
}
```
