# API reference

## Imports

```php
use Illuminate\Http\UploadedFile;
use Mattmy\OfficeConverter\ConvertedOffice;
use Mattmy\OfficeConverter\Enums\Format;
use Mattmy\OfficeConverter\Enums\InputFormat;
use Mattmy\OfficeConverter\Facades\Office;
use Mattmy\OfficeConverter\OfficeDocument;
```

## Create an OfficeDocument

```php
Office::fromPath(string $path): OfficeDocument
Office::fromContent(string $content, InputFormat $format): OfficeDocument
Office::fromUploadedFile(UploadedFile $file): OfficeDocument
```

- `fromPath()` snapshots an absolute, readable, non-symbolic-link local file.
- `fromContent()` snapshots a binary string with the specified `InputFormat`.
- `fromUploadedFile()` snapshots a valid Laravel upload, using its original extension and checking its contents.

See the allowed input sources and their validation rules. [Choosing an input](./inputs)

## Convert an OfficeDocument

```php
$document->convertTo(Format $format): ConvertedOffice
```

Runs the conversion and returns its result. Each document allows one attempt, including failures.
Unsupported combinations throw `UnsupportedConversion` before LibreOffice starts.
See [Supported conversions](./supported-conversions) for all `Format` cases and allowed inputs.

## Retrieve or store a ConvertedOffice

```php
$converted->output(): string
$converted->storeAs(
    string $path,
    ?string $filename = null,
    ?string $disk = null,
): string|false
```

- `output()` returns the complete file as a binary string.
- `storeAs()` streams to a Laravel Storage disk and returns the stored path or `false`.

Call either `output()` or `storeAs()` once. Both methods consume the result on success or failure and clean
its temporary conversion files. See [Retrieving and storing output](./outputs).

## Exceptions

The following classes live in `Mattmy\OfficeConverter\Exceptions` and implement
`Mattmy\OfficeConverter\Contracts\OfficeConverterException`.

- `EnvironmentUnavailable`
- `InvalidOfficeInput`
- `UnsupportedConversion`
- `ConversionFailed`
- `AlreadyConsumed`

Invalid Storage destinations throw PHP's `InvalidArgumentException`. Storage and Flysystem exceptions pass
through unchanged. [Errors and troubleshooting](./errors-and-troubleshooting)

## Laravel configuration

The config file is `config/office-converter.php`. Publish it with the `office-converter-config` tag.
`LIBREOFFICE_BINARY` overrides the executable path. See [Configuration](./configuration) for all keys and defaults.
