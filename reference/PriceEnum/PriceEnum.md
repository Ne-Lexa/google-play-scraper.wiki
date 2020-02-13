# The `Nelexa\GPlay\Enum\PriceEnum` class

## Introduction
Contains all valid values for the "price" parameter.

## Class synopsis
```php
Nelexa\GPlay\Enum\PriceEnum extends Nelexa\Enum {

    /* Methods */
    public static ALL ( void ) : Nelexa\GPlay\Enum\PriceEnum
    public static FREE ( void ) : Nelexa\GPlay\Enum\PriceEnum
    public static PAID ( void ) : Nelexa\GPlay\Enum\PriceEnum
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
* [Nelexa\GPlay\Enum\PriceEnum::ALL](PriceEnum%3A%3AALL) - Returns the value of the price parameter for all apps.
* [Nelexa\GPlay\Enum\PriceEnum::FREE](PriceEnum%3A%3AFREE) - Returns the value of the price parameter for free apps.
* [Nelexa\GPlay\Enum\PriceEnum::PAID](PriceEnum%3A%3APAID) - Returns the value of the price parameter for paid apps.
* [Nelexa\GPlay\Enum\PriceEnum::valueOf](PriceEnum%3A%3AvalueOf) - Returns the enum of the specified constant name.
* [Nelexa\GPlay\Enum\PriceEnum::name](PriceEnum%3A%3Aname) - Returns the name of this enum constant.
* [Nelexa\GPlay\Enum\PriceEnum::value](PriceEnum%3A%3Avalue) - Returns the scalar value of this enum constant.
* [Nelexa\GPlay\Enum\PriceEnum::values](PriceEnum%3A%3Avalues) - Returns an array containing the constants of this enum type, in the order they're declared.
* [Nelexa\GPlay\Enum\PriceEnum::containsKey](PriceEnum%3A%3AcontainsKey) - Checks whether the constant name is present in the enum.
* [Nelexa\GPlay\Enum\PriceEnum::containsValue](PriceEnum%3A%3AcontainsValue) - Checks if enum contains a passed value.
* [Nelexa\GPlay\Enum\PriceEnum::fromValue](PriceEnum%3A%3AfromValue) - Returns first enum of the specified constant value.
* [Nelexa\GPlay\Enum\PriceEnum::ordinal](PriceEnum%3A%3Aordinal) - Returns the ordinal of this enum constant.
* [Nelexa\GPlay\Enum\PriceEnum::__toString](PriceEnum%3A%3A__toString) - Returns the value of this enum constant, as contained in the declaration.


## Sample object content
```php
class Nelexa\GPlay\Enum\PriceEnum {
  -name(): string: "FREE"
  -value(): mixed: 1
  -ordinal(): int: 1
  -__toString(): string: "1"
}
```
