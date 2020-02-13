# The `Nelexa\GPlay\Exception\GooglePlayException` class

## Introduction
Exception thrown if there is an error accessing the Google Play server.

## Class synopsis
```php
Nelexa\GPlay\Exception\GooglePlayException extends Exception implements Throwable {

    /* Methods */
    public __construct ( [ string $message = "" ] [, int $code = 0 ] [, Throwable $previous = null ] ) 
    public __wakeup ( void ) 
    final public getMessage ( void ) 
    final public getCode ( void ) 
    final public getFile ( void ) 
    final public getLine ( void ) 
    final public getTrace ( void ) 
    final public getPrevious ( void ) 
    final public getTraceAsString ( void ) 
    public __toString ( void ) 
    public setUrl ( string $url ) : Nelexa\GPlay\Exception\GooglePlayException
    public getUrl ( void ) : string | null
    public getResponse ( void ) : responseInterface | null
}
```

## Table of Contents
* [Nelexa\GPlay\Exception\GooglePlayException::__construct](GooglePlayException%3A%3A__construct) - Construct the GooglePlayException.
* [Nelexa\GPlay\Exception\GooglePlayException::__wakeup](GooglePlayException%3A%3A__wakeup)
* [Nelexa\GPlay\Exception\GooglePlayException::getMessage](GooglePlayException%3A%3AgetMessage)
* [Nelexa\GPlay\Exception\GooglePlayException::getCode](GooglePlayException%3A%3AgetCode)
* [Nelexa\GPlay\Exception\GooglePlayException::getFile](GooglePlayException%3A%3AgetFile)
* [Nelexa\GPlay\Exception\GooglePlayException::getLine](GooglePlayException%3A%3AgetLine)
* [Nelexa\GPlay\Exception\GooglePlayException::getTrace](GooglePlayException%3A%3AgetTrace)
* [Nelexa\GPlay\Exception\GooglePlayException::getPrevious](GooglePlayException%3A%3AgetPrevious)
* [Nelexa\GPlay\Exception\GooglePlayException::getTraceAsString](GooglePlayException%3A%3AgetTraceAsString)
* [Nelexa\GPlay\Exception\GooglePlayException::__toString](GooglePlayException%3A%3A__toString)
* [Nelexa\GPlay\Exception\GooglePlayException::setUrl](GooglePlayException%3A%3AsetUrl) - Set the URL associated with the exception.
* [Nelexa\GPlay\Exception\GooglePlayException::getUrl](GooglePlayException%3A%3AgetUrl) - Returns the URL with which the exception is associated.
* [Nelexa\GPlay\Exception\GooglePlayException::getResponse](GooglePlayException%3A%3AgetResponse) - Returns an HTTP response if present.


## Sample object content
```php
class Nelexa\GPlay\Exception\GooglePlayException {
  -getMessage(): mixed: """
    Client error: `GET https://play.google.com/store/apps/details?id=com.invalid.app.test&hl=en_US&gl=us` resulted in a `404 Not Found` response:\n
    <!DOCTYP…
    """
  -getCode(): mixed: 1
  -getFile(): mixed: …
  -getLine(): mixed: 225
  -getTrace(): mixed: …
  -getTraceAsString(): mixed: …
  -getUrl(): ?string: "https://play.google.com/store/apps/details?id=com.invalid.app.test&hl=en_US&gl=us"
  -getResponse(): ?responseInterface: …
}
```
