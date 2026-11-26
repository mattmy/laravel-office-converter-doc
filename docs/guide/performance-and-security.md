# Performance and security

## Execution environment

Conversions run synchronously, starting the configured executable each time. The package validates input and
output, applies a timeout, and cleans its temporary files. Your application manages sandboxing, LibreOffice
profiles, macro policies, network permissions, and operating-system resource limits.

The timeout stops the process the package started. Your environment is responsible for any child processes.

## Memory and temporary disk

- Every source is copied to a separate temporary workspace.
- `fromContent()` takes a complete string in PHP memory. `output()` loads the complete output into memory.
- If you only need to save the result, `storeAs()` streams it without loading the complete output into memory.
- `max_output_bytes` is checked after conversion, so it does not limit disk use while LibreOffice runs.

Plan memory, temporary disk space, and process capacity around your document sizes and concurrent conversions.

## Limits of format validation

The package checks basic file structure. Apply your own security controls to untrusted files.
Test representative files before deployment to check how LibreOffice handles the layouts, fonts, formulas,
and other content your application needs to preserve.

## Paths and privacy

Pass only local paths your application has authorized. Review exception details before logging them, since
they may contain private paths. Apply your application's access and retention policies to stored conversions.
