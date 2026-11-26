# Errors and troubleshooting

Catch `OfficeConverterException` for package errors. Invalid Storage destinations throw
`InvalidArgumentException`; Storage and Flysystem exceptions pass through unchanged.

## Handle conversion failures

```php
use Mattmy\OfficeConverter\Contracts\OfficeConverterException;
use Mattmy\OfficeConverter\Exceptions\UnsupportedConversion;
use Mattmy\OfficeConverter\Facades\Office;

try {
    $document = Office::fromUploadedFile($request->file('document'));
    $stored = $document->convertTo($format)->storeAs('converted');

    if ($stored === false) {
        return back()->withErrors(['storage' => 'The converted file could not be saved.']);
    }
} catch (UnsupportedConversion $exception) {
    return back()->withErrors(['format' => 'That output is not available for this input.']);
} catch (OfficeConverterException $exception) {
    report($exception);
}
```

Validate destinations supplied by users and handle `InvalidArgumentException` separately.

Show users a generic error. The package gives fixed messages for process failures and disables stdout and
stderr capture. The underlying exception may contain paths or command details, so check what your application logs.

## Exception categories

| Exception | Meaning |
| --- | --- |
| `EnvironmentUnavailable` | Configuration is invalid, or the configured executable cannot be found or started |
| `InvalidOfficeInput` | The source is missing, unreadable, an invalid upload, too large, or does not match an accepted format |
| `UnsupportedConversion` | The requested `Format` is unavailable for the input family |
| `ConversionFailed` | The process failed or timed out, or the package could not validate or read a single output file |
| `AlreadyConsumed` | A second `convertTo()` call, or a second use of a `ConvertedOffice` through `output()` or `storeAs()` |

`AlreadyConsumed` also extends `LogicException`.

## LibreOffice cannot be found

Confirm `soffice.com` on Windows or `soffice` elsewhere is on `PATH`, or set `LIBREOFFICE_BINARY` to an
absolute executable path.

## A supported format still fails

Try the same conversion with the configured LibreOffice executable and review the server error. Missing
filters or incompatible commands can cause `ConversionFailed`.

## HTML conversion fails with an image

HTML output must be a single file. If LibreOffice creates separate images or other supporting files,
the conversion fails. Choose PDF or another single-file format.

## Storage returns `false` or throws

Check the selected disk's settings, connection, and write permissions. To retry, create a new input and convert it again.
