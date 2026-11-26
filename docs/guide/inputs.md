# Choosing an input

Every input method creates an `OfficeDocument` containing a snapshot of the accepted source. Later changes to
the original path or upload do not change that snapshot.

## Local absolute path

```php
use Mattmy\OfficeConverter\Facades\Office;

$document = Office::fromPath(storage_path('app/private/report.docx'));
```

The path must be absolute and identify a readable, non-symbolic-link regular file. Relative paths, URLs,
directories, Storage-relative paths, and Windows UNC paths are not accepted. Your application remains
responsible for authorizing which local paths a caller may request.

The package uses the final filename extension to select a format, then checks the contents before LibreOffice starts.
Extension matching is ASCII case-insensitive. `.htm` is accepted as HTML and `.jpeg` as JPEG.

## Raw bytes

```php
use Mattmy\OfficeConverter\Enums\InputFormat;
use Mattmy\OfficeConverter\Facades\Office;

$document = Office::fromContent($bytes, InputFormat::DOCX);
```

Pass the `InputFormat` that matches your bytes. PHP holds the entire `$bytes` string in memory.

## Laravel upload

```php
use Mattmy\OfficeConverter\Facades\Office;

$document = Office::fromUploadedFile($request->file('document'));
```

Validate that the request contains a valid, readable `UploadedFile` and enforce your application's authorization and
upload limits before calling `fromUploadedFile()`. The package uses the original filename extension and checks
the file contents. The browser's MIME type is ignored.

## Format checks

The same checks apply to all three input methods.

- TXT, CSV, HTML, and SVG must be valid UTF-8 throughout.
- For HTML, the package looks for an `html` opening tag or HTML doctype at the start of the file, skipping a
  UTF-8 BOM, whitespace, and leading comments. This is a check for an opening marker, not for valid HTML syntax.
- SVG must be well-formed XML with an `svg` root. A very large attribute can hit the XML parser's limit even
  when the file is below the configured size limit.
- For DOC, XLS, and PPT, the package checks the OLE signature. LibreOffice can still reject a file if its
  actual format differs from the declared format.

[Supported conversions](./supported-conversions)

## One conversion attempt

Call `convertTo()` once on an `OfficeDocument`. The first attempt consumes it even when the target is not
supported or LibreOffice fails:

```php
use Mattmy\OfficeConverter\Enums\Format;

$result = $document->convertTo(Format::PDF);
```

To retry or convert to another format, create a new input object.
