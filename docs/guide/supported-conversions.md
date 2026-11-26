# Supported conversions

The input format determines its family. `convertTo()` accepts only that family's listed output formats;
other combinations throw `UnsupportedConversion` before LibreOffice starts.

## Input-to-output list

Choose a `Format` from the same row as your `InputFormat`.

| Family | Inputs | Available outputs |
| --- | --- | --- |
| Writer | `ODT`, `DOC`, `DOCX`, `DOCM`, `RTF`, `TXT`, `HTML` | `PDF`, `ODT`, `DOCX`, `RTF`, `TXT`, `HTML` |
| Calc | `ODS`, `XLS`, `XLSX`, `XLSM`, `CSV` | `PDF`, `ODS`, `XLSX`, `CSV` |
| Impress | `ODP`, `PPT`, `PPTX`, `PPTM` | `PDF`, `ODP`, `PPTX` |
| Draw | `ODG`, `PDF`, `DXF`, `SVG`, `PNG`, `JPEG`, `WEBP` | `PDF`, `ODG`, `PNG`, `JPEG`, `SVG`, `WEBP` |

Converting to the same format is allowed, such as DOCX → DOCX. Input filename aliases `.htm` and `.jpeg`
resolve to `InputFormat::HTML` and `InputFormat::JPEG` respectively.

## Output extensions

The target `Format` sets the final extension. It uses the lowercase case name, with `.jpg` for `Format::JPEG`.

## Format-specific results

- CSV output uses UTF-8, commas as field separators, double quotes as text delimiters, and the first worksheet only.
- TXT output is UTF-8.
- HTML output must be a single file. Separate images or other supporting files make the conversion fail.
- PNG, JPEG, SVG, and WebP produce one image. LibreOffice chooses which page to export from a multi-page source.
- Convert a multi-page Draw or PDF source to PDF when every page must remain in one output.
- PDF input belongs to the Draw family. Converting it does not perform OCR or reconstruct editable document
  structure.

A successful conversion produces a single non-empty file that passes the size and format checks. Layout and
formatting can vary with the LibreOffice version, operating system, and installed fonts.

## HTML conversion samples

To compare HTML-to-DOCX and HTML-to-PDF output, clone the package repository and use the files in
`docx_tests/`. Composer packages and Git archives exclude this directory.
[HTML samples](https://github.com/mattmy/laravel-office-converter/tree/v0.2.4/docx_tests)
