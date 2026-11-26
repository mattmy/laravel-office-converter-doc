# Configuration

The defaults work when LibreOffice is on `PATH`. Otherwise, set its path in `.env`:

```dotenv
LIBREOFFICE_BINARY=/usr/bin/soffice
```

## Publish the config

To change the limits or temporary directory, publish `config/office-converter.php`:

```bash
php artisan vendor:publish --tag=office-converter-config
```

## Settings

| Config key | Environment variable | Default | Effect |
| --- | --- | --- | --- |
| `binary` | `LIBREOFFICE_BINARY` | `soffice.com` on Windows; `soffice` elsewhere | Executable used for each conversion |
| `timeout` | — | `60` seconds | Maximum time for one conversion process |
| `max_input_bytes` | — | 100 MiB | Maximum accepted input snapshot size |
| `max_output_bytes` | — | 200 MiB | Maximum accepted completed artifact size |
| `temporary_directory` | — | `storage/framework/laravel-office-converter` | Parent directory for temporary conversion files |

`binary` must be a non-empty string. `timeout` must be a finite positive integer or float. Both size limits
take positive integers in bytes and apply to the whole file, including HTML and SVG. Use an absolute local
path for the temporary directory. The package must be able to create it if needed and write to it.

The package reads and validates settings when it creates an `OfficeDocument`. Invalid values throw
`EnvironmentUnavailable`. Each document keeps those settings for its conversion. If you use Laravel
`config:cache`, rebuild the cache after changing the config or `LIBREOFFICE_BINARY`.

The output size limit applies after the process exits, so temporary disk usage during conversion can exceed it.

## Executable scope

`LIBREOFFICE_BINARY` can point to LibreOffice or a compatible executable. The timeout covers the process
the package directly manages. [Performance and security](./performance-and-security)
