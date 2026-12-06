# Known Issues

## Current Offline Limitations

- The npm script uses POSIX shell syntax (`export`), so it does not run unchanged in Windows Command Prompt or PowerShell.
- The current output-directory code references the time formatter without calling it, so the generated directory name contains the formatter's function text instead of a timestamp.
- Downloads are started asynchronously without being awaited by the top-level command, so completion and failures are not reliably reported.
- Multiple configured groups write to the same output directory and may overwrite colliding paths.

## Security Warning

The CLI currently sets `NODE_TLS_REJECT_UNAUTHORIZED=0` for every command. This disables Node.js TLS certificate verification for requests made by the process. Run the toolkit only in an environment where this behavior is acceptable, and do not treat successful requests as proof that a server's certificate chain is trusted.
