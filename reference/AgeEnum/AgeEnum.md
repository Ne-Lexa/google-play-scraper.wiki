# The `Nelexa\GPlay\Enum\AgeEnum` class

## Introduction
Contains all valid values for the age parameter.

## Class synopsis
```php
Nelexa\GPlay\Enum\AgeEnum extends Nelexa\Enum {

    /* Methods */
    public static FIVE_UNDER ( void ) : Nelexa\GPlay\Enum\AgeEnum
    public static SIX_EIGHT ( void ) : Nelexa\GPlay\Enum\AgeEnum
    public static NINE_UP ( void ) : Nelexa\GPlay\Enum\AgeEnum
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
* [Nelexa\GPlay\Enum\AgeEnum::FIVE_UNDER](AgeEnum%3A%3AFIVE_UNDER) - Returns the value of the age parameter for age 5 and under.
* [Nelexa\GPlay\Enum\AgeEnum::SIX_EIGHT](AgeEnum%3A%3ASIX_EIGHT) - Returns the value of the age parameter for age 6 - 8 years.
* [Nelexa\GPlay\Enum\AgeEnum::NINE_UP](AgeEnum%3A%3ANINE_UP) - Returns the value of the age parameter for ages 9 and up.
* [Nelexa\GPlay\Enum\AgeEnum::valueOf](AgeEnum%3A%3AvalueOf) - Returns the enum of the specified constant name.
* [Nelexa\GPlay\Enum\AgeEnum::name](AgeEnum%3A%3Aname) - Returns the name of this enum constant.
* [Nelexa\GPlay\Enum\AgeEnum::value](AgeEnum%3A%3Avalue) - Returns the scalar value of this enum constant.
* [Nelexa\GPlay\Enum\AgeEnum::values](AgeEnum%3A%3Avalues) - Returns an array containing the constants of this enum type, in the order they're declared.
* [Nelexa\GPlay\Enum\AgeEnum::containsKey](AgeEnum%3A%3AcontainsKey) - Checks whether the constant name is present in the enum.
* [Nelexa\GPlay\Enum\AgeEnum::containsValue](AgeEnum%3A%3AcontainsValue) - Checks if enum contains a passed value.
* [Nelexa\GPlay\Enum\AgeEnum::fromValue](AgeEnum%3A%3AfromValue) - Returns first enum of the specified constant value.
* [Nelexa\GPlay\Enum\AgeEnum::ordinal](AgeEnum%3A%3Aordinal) - Returns the ordinal of this enum constant.
* [Nelexa\GPlay\Enum\AgeEnum::__toString](AgeEnum%3A%3A__toString) - Returns the value of this enum constant, as contained in the declaration.


## Sample object content
```php
class Nelexa\GPlay\Enum\AgeEnum {
  -name(): string: "SIX_EIGHT"
  -value(): mixed: "AGE_RANGE2"
  -ordinal(): int: 1
  -__toString(): string: "AGE_RANGE2"
}
```
