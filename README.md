# @std/log — Logging Facade for Zeta

Auto-converted from [log](https://crates.io/crates/log) v0.4.29 via [Dark Factory](https://github.com/murphsicles/dark-factory).

## Usage

```zeta
use @std/log::{info, warn, error, debug, trace};

info!("Application started on port {}", port);
warn!("Disk space low: {}%", usage);
error!("Connection failed: {}", err);
```

## Features

- Five log levels: Error, Warn, Info, Debug, Trace
- `log!`, `error!`, `warn!`, `info!`, `debug!`, `trace!` macros
- `log_enabled!` for compile-time level checks
- `Log` trait for custom logger implementations
- `Record`, `Metadata`, `Level`, `LevelFilter` types
- Key-value structured logging (`kv` module)

## License

MIT
