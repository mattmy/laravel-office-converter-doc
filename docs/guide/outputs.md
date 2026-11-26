# Retrieving and storing output

`convertTo()` returns a `ConvertedOffice` that you can use once. Call `output()` to read its contents or
`storeAs()` to save it.

## Read all bytes

```php
use Mattmy\OfficeConverter\Enums\Format;

$bytes = $document->convertTo(Format::PDF)->output();
```

`output()` rechecks the file before reading it. The complete binary string must fit in PHP memory.

## Stream to Laravel Storage

Use a Writer input such as DOCX for this example. The `filename` argument only names the saved file.

```php
use Mattmy\OfficeConverter\Enums\Format;

$storedPath = $document
    ->convertTo(Format::DOCX)
    ->storeAs(
        path: 'converted-documents',
        filename: 'quarterly-report.xlsx',
        disk: 's3',
    );
```

On success, `storeAs()` returns `converted-documents/quarterly-report.xlsx.docx`.

```php
storeAs(string $path, ?string $filename = null, ?string $disk = null): string|false
```

- `$path` is a relative directory on the selected disk. Use `''` for the disk root.
- `$filename` is optional. Pass a filename without directory separators.
- `$disk` selects a Laravel filesystem disk. `null` uses the default disk.

## Filename examples

`storeAs()` appends the target extension and preserves any other suffix. If the name already ends with the
target extension, `storeAs()` normalizes it to lowercase.

| Target | Supplied filename | Stored filename |
| --- | --- | --- |
| `Format::DOCX` | `report` | `report.docx` |
| `Format::DOCX` | `png-38.jpg` | `png-38.jpg.docx` |
| `Format::DOCX` | `report.DOCX` | `report.docx` |
| `Format::HTML` | `report.docx` | `report.docx.html` |
| `Format::JPEG` | `preview.jpeg` | `preview.jpeg.jpg` |

When `$filename` is omitted, the source filename is used without its final extension. If that name is unsafe
or unavailable, the package generates a name such as `converted-a1b2c3d4e5f60718`. The output extension is then appended.

## Safe destinations

Use `/` to separate directories and pass `''` for the disk root.
Trailing slashes are removed; the remaining path cannot contain empty, `.` or `..` segments, such as `a//b`.
Absolute paths, drive paths, backslashes, invalid UTF-8, and Unicode control characters (including NUL) are rejected.

Filenames cannot be empty, `.` or `..`, and cannot contain path separators, invalid UTF-8, or Unicode control characters.

`storeAs()` checks the destination first and throws `InvalidArgumentException` if it is invalid. It then
rechecks the output file before writing to Storage.

## Storage behavior

`storeAs()` uses the selected disk's overwrite behavior, returns `false` unchanged, and lets Storage or
Flysystem exceptions propagate. On success, it returns the stored path. The selected disk also determines
what happens to partially written files. The package does not provide atomic writes, rollback, or automatic retries.
Set any required Content-Type metadata in your application; the package does not set it or provide an output MIME type.

Both `output()` and `storeAs()` consume the result on the first call and clean up the temporary files, even if
validation, reading, or writing fails. To retry, create a new input and convert it again.
