# The `Nelexa\GPlay\Enum\SortEnum` class

## Introduction
Contains all valid values for the "sort" parameter.

## Class synopsis
```php
Nelexa\GPlay\Enum\SortEnum extends Nelexa\Enum {

    /* Methods */
    public static HELPFULNESS ( void ) : Nelexa\GPlay\Enum\SortEnum
    public static NEWEST ( void ) : Nelexa\GPlay\Enum\SortEnum
    public static RATING ( void ) : Nelexa\GPlay\Enum\SortEnum
    final public static valueOf ( string $name ) : static
    final public name ( void ) : string
    final public value ( void ) : string | int | float | bool | array | null
    final public static values ( void ) : static[]
    final public static containsKey ( string $name ) : bool
    final public static containsValue ( string | int | float | bool | array | null $value [, bool $strict = true ] ) : bool
    final public static fromValue ( string | int | float | bool | array | null $value ) : static
    final public ordinal ( void ) : int
    public __toString ( void ) : string
}
```

## Table of Contents
* [Nelexa\GPlay\Enum\SortEnum::HELPFULNESS](SortEnum%3A%3AHELPFULNESS) - Returns the value of the sorting of reviews by helpfulness.
* [Nelexa\GPlay\Enum\SortEnum::NEWEST](SortEnum%3A%3ANEWEST) - Returns the value of the sorting of reviews by newest.
* [Nelexa\GPlay\Enum\SortEnum::RATING](SortEnum%3A%3ARATING) - Returns the value of the sorting of reviews by rating.
* [Nelexa\GPlay\Enum\SortEnum::valueOf](SortEnum%3A%3AvalueOf) - Returns the enum of the specified constant name.
* [Nelexa\GPlay\Enum\SortEnum::name](SortEnum%3A%3Aname) - Returns the name of this enum constant.
* [Nelexa\GPlay\Enum\SortEnum::value](SortEnum%3A%3Avalue) - Returns the scalar value of this enum constant.
* [Nelexa\GPlay\Enum\SortEnum::values](SortEnum%3A%3Avalues) - Returns an array containing the constants of this enum type, in the order they're declared.
* [Nelexa\GPlay\Enum\SortEnum::containsKey](SortEnum%3A%3AcontainsKey) - Checks whether the constant name is present in the enum.
* [Nelexa\GPlay\Enum\SortEnum::containsValue](SortEnum%3A%3AcontainsValue) - Checks if enum contains a passed value.
* [Nelexa\GPlay\Enum\SortEnum::fromValue](SortEnum%3A%3AfromValue) - Returns first enum of the specified constant value.
* [Nelexa\GPlay\Enum\SortEnum::ordinal](SortEnum%3A%3Aordinal) - Returns the ordinal of this enum constant.
* [Nelexa\GPlay\Enum\SortEnum::__toString](SortEnum%3A%3A__toString) - Returns the value of this enum constant, as contained in the declaration.


## Sample object content
```php
class Nelexa\GPlay\Enum\SortEnum {
  -name(): string: "RATING"
  -value(): mixed: 3
  -ordinal(): int: 2
  -__toString(): string: "3"
}
```
