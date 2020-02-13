# Nelexa\GPlay\GPlayApps::saveGoogleImages
`Nelexa\GPlay\GPlayApps::saveGoogleImages` — Asynchronously saves images from googleusercontent.com and similar URLs to disk.

## Description
```php
Nelexa\GPlay\GPlayApps::saveGoogleImages ( Nelexa\GPlay\Model\GoogleImage[] $images , callable $destPathCallback [, bool $overwrite = false ] ) : Nelexa\GPlay\Model\ImageInfo[]
```
Before use, you can set the parameters of the width-height of images.

Example:
```php
$gplay->saveGoogleImages(
$images,
static function (\Nelexa\GPlay\Model\GoogleImage $image): string {
$hash = $image->getHashUrl($hashAlgo = 'md5', $parts = 2, $partLength = 2);
return 'path/to/screenshots/' . $hash . '.{ext}';
},
$overwrite = false
);
```

[Nelexa\GPlay\Model\GoogleImage](GoogleImage) object is
passed and you must return the full
output. path to save this file.

## Parameters
* **$images** ([Nelexa\GPlay\Model\GoogleImage](GoogleImage)[])  
array of [Nelexa\GPlay\Model\GoogleImage](GoogleImage) objects
* **$destPathCallback** (callable)  
The function to which the
* **$overwrite** (bool)  
overwrite files if exists

## Return Values
returns an array with information about saved images

## Examples
**Example 1 - Asynchronously save images**
```php
$app = $gplay->getAppInfo(new \Nelexa\GPlay\Model\AppId('com.rovio.angrybirds', 'ru'));
$screenshots = $app->getScreenshots();

// download and save images
$imageInfos = $gplay
    ->setConcurrency(10)
    ->saveGoogleImages($screenshots, static function (Nelexa\GPlay\Model\GoogleImage $image) {
        // set width or height 700px
        $image->setSize(700);
        $hash = $image->getHashUrl($hashAlgo = 'md5', $parts = 2, $partLength = 2);

        return 'screenshots/' . $hash . '.{ext}';
    })
;
```
<details>
  <summary>Results</summary>

```php
array:15 [
    0 => class Nelexa\GPlay\Model\ImageInfo {
      -getUrl(): string: "https://lh3.googleusercontent.com/NDrRfjlbFwrrGQAOkW5WoemB8QrBS6lp8c1C3gmXJXIITHBDS5LBnk5ypXySwudJiFQ=s700"
      -getFilename(): string: "screenshots/fc/c6/fcc6eb96e7090020bc3bb5e0bc8bd810.png"
      -getMimeType(): string: "image/png"
      -getExtension(): string: "png"
      -getWidth(): int: 394
      -getHeight(): int: 700
      -getFilesize(): int: 342036
      -asArray(): array: …
      -jsonSerialize(): mixed: …
    }
    1 => class Nelexa\GPlay\Model\ImageInfo {
      -getUrl(): string: "https://lh3.googleusercontent.com/APOh41DcYeFCRukZMmrvpmdKXurhhPhHKm8Pv-iezGxAWCiHPMEBwYZrgPItsy9ZpfQ=s700"
      -getFilename(): string: "screenshots/d7/49/d749ba30b0c9214b77eb4103b20082f9.png"
      -getMimeType(): string: "image/png"
      -getExtension(): string: "png"
      -getWidth(): int: 394
      -getHeight(): int: 700
      -getFilesize(): int: 328205
      -asArray(): array: …
      -jsonSerialize(): mixed: …
    }
    …
  ]
```

</details>

**Example 2 - Save one image**
```php
$app = $gplay->getAppInfo(new \Nelexa\GPlay\Model\AppId('com.rovio.angrybirds', 'ru'));

$imageInfo = $app->getIcon()
    ->setWidth(300)
    ->saveAs('icons/' . $app->getId() . '.{ext}')
;
```
<details>
  <summary>Results</summary>

```php
class Nelexa\GPlay\Model\ImageInfo {
  -getUrl(): string: "https://lh3.googleusercontent.com/iOi6YJxQwMenT5UQWGPWTrFMQFm68IC4uKlFtARveZzVD5lTZ7fC47_rnnF7Tk48DpY=w300"
  -getFilename(): string: "icons/com.rovio.angrybirds.png"
  -getMimeType(): string: "image/png"
  -getExtension(): string: "png"
  -getWidth(): int: 300
  -getHeight(): int: 300
  -getFilesize(): int: 59706
  -asArray(): array: …
  -jsonSerialize(): mixed: …
}
```

</details>

## See Also
* [Nelexa\GPlay\Model\GoogleImage](GoogleImage) - Contains a link to the image, allows you to customize its size and download it.
* [Nelexa\GPlay\Model\ImageInfo](ImageInfo) - Contains information about the image.
