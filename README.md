<p align="center">
    <img src="docs/stark-configuration-banner.png" alt="stark-configuration" width="600">
</p>

# StarkConfiguration

Swift library for JSONC config parsing and file watching on macOS.

## Requirements

- macOS 26 or later
- Swift 6.4 or later

## Installation

Add `stark-configuration` to your `Package.swift` dependencies and link `StarkConfiguration` to your target:

```swift
dependencies: [
  .package(url: "https://github.com/starkwm/stark-configuration.git", from: "0.0.3")
]
```

```swift
.product(name: "StarkConfiguration", package: "stark-configuration")
```

## Usage

### Read a configuration file

Define your configuration type, then normalise the file before decoding it:

```swift
import Foundation
import StarkConfiguration

struct Configuration: Decodable {
  var theme: String
}

let url = URL(fileURLWithPath: "config.jsonc")
let data = try Data(contentsOf: url)
let json = try JSONC.normalized(data)
let configuration = try JSONDecoder().decode(Configuration.self, from: json)
```

Pass `rejectingDuplicateKeys: true` to `JSONC.normalized` to reject duplicate keys. For plain JSON, use `try JSONC.rejectDuplicateKeys(data)`.

### Watch for changes

Create and keep the watcher on the main actor. Use the same file URL and handle reloads in the callback:

```swift
let watcher = ConfigurationWatcher(url: url) {
  print("Configuration changed")
}

watcher.start()
```

The watcher handles file replacement and creation. Changes in the parent directory can also trigger the callback. Call `watcher.stop()` before discarding it.

## Documentation

Browse the [documentation index](docs/index.md):

- [Getting started](docs/getting-started.md): requirements and installation.
- [Read JSONC](docs/api/jsonc.md): comments, trailing commas, and duplicate keys.
- [Handle JSONC errors](docs/api/jsonc-error.md): syntax diagnostics and error descriptions.
- [Watch configuration files](docs/api/configuration-watcher.md): file changes, reload callbacks, and watcher lifecycle.

## Development

```sh
make lint
make test
```

Run `make format` to format source files.

## License

BSD 3-Clause. See [LICENSE](LICENSE).
