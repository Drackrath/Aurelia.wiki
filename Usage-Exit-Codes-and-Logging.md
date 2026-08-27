# Exit codes & logging

> Part of the **[Usage reference](Usage)**. · ← Previous: [Files & locations](Usage-Files-and-Locations)

- Commands return a non-zero exit code on failure, with an `Error:` message (and a
  `Caused by:` chain) on stderr.
- Increase verbosity with the `RUST_LOG` environment variable, e.g.:

  ```bash
  RUST_LOG=debug aurelia play 1245620
  ```
