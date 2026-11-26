# Getting started

## Requirements

| Requirement | Supported versions or setup |
| --- | --- |
| PHP | PHP 8.2 or later in the 8.x series, with the DOM, XML, and ZIP extensions |
| Laravel | 12 (PHP 8.2+) or 13 (PHP 8.3+) |
| Operating system | Windows, Linux, or macOS |
| LibreOffice | Install separately and make the executable available on `PATH` or set `LIBREOFFICE_BINARY` |

Compatibility depends on whether your LibreOffice installation can complete the requested conversion.
There is no minimum version check.

## Install the package

```bash
composer require mattmy/laravel-office-converter
```

## Install LibreOffice

Use the commands below or download an installer from the
[LibreOffice website](https://www.libreoffice.org/download/).

### macOS

Install the [Homebrew LibreOffice cask](https://formulae.brew.sh/cask/libreoffice):

```bash
brew install --cask libreoffice
```

Without Homebrew, download the Apple Silicon or Intel `.dmg` from the LibreOffice website and move
LibreOffice to Applications as described in the official instructions.

If `soffice` is outside your application's `PATH`, set `LIBREOFFICE_BINARY` in `.env`. For an installation in
Applications, use `/Applications/LibreOffice.app/Contents/MacOS/soffice`.
[Homebrew cask definition](https://github.com/Homebrew/homebrew-cask/blob/HEAD/Casks/l/libreoffice.rb)

### Ubuntu and Debian

Install the distribution package:

```bash
sudo apt update
sudo apt install libreoffice
```

### RHEL and Fedora

Install from an enabled distribution repository when available:

```bash
sudo dnf install libreoffice
```

RHEL package availability depends on the release and enabled repositories. If unavailable, install the
`.rpm` packages using the [official instructions](https://www.libreoffice.org/installation-instructions/).

### Windows

Download the Windows installer from the LibreOffice website. If the executable is not on `PATH`, add its
path to `.env`. For a standard installation:

```dotenv
LIBREOFFICE_BINARY='C:\Program Files\LibreOffice\program\soffice.com'
```

Keep the single quotes so spaces and backslashes are read correctly. Adjust the path if you installed LibreOffice elsewhere.

## Configuration

The package looks for `soffice.com` on Windows and `soffice` elsewhere. If the executable is outside `PATH`,
set its path in `.env`.

```dotenv
LIBREOFFICE_BINARY=/usr/bin/soffice
```

Publish the config to change the timeout, size limits, or temporary directory. [Configuration](./configuration)

## Quick start

Pass a valid `UploadedFile` from your request to convert it to PDF and stream it to the default Storage disk.

```php
use Mattmy\OfficeConverter\Enums\Format;
use Mattmy\OfficeConverter\Facades\Office;

$path = Office::fromUploadedFile($request->file('document'))
    ->convertTo(Format::PDF)
    ->storeAs('converted-documents', 'report.pdf');
```

On success, `$path` is `converted-documents/report.pdf`. If the disk reports failure by returning `false`,
`storeAs()` passes that value through. [Storage behavior](./outputs#storage-behavior)

## Next steps

- [Choose an input source](./inputs).
- [Check supported conversions](./supported-conversions).
- [Read bytes or store the result](./outputs).
- [Handle errors](./errors-and-troubleshooting).
