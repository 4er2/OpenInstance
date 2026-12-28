![OpenInstance](https://github.com/4er2/OpenInstance/blob/main/OpenInstance.png)

# OpenInstance

OpenInstance is a Roblox instance serializer designed to save instance data and make it possible to recreate it later.

The project aims to provide a straightforward way for developers to serialize Roblox instances without having to manually collect and store their properties.

## Overview

OpenInstance is being developed as a general-purpose serialization tool for Roblox. Its focus is on making instance data easier to save, transfer, and reuse across projects.

The project is still in development, and its implementation and API are subject to change.

## Usage

The main interface is `Save`.

```lua
Save(workspace)
```

This is the planned basic usage. Additional arguments and behavior will be documented as the API takes shape.

## API

### `Save(instance)`

The main serialization entry point.

| Parameter | Description |
|---|---|
| `instance` | The Roblox instance to serialize. |

The exact return format and supported options are still being developed.

## Development

OpenInstance is an ongoing project. The serializer and its API are not finalized yet, so documentation will be updated as development progresses.

Contributions, suggestions, and bug reports are welcome.

## Contributing

If you want to contribute, you can:

- Report bugs or unexpected behavior.
- Suggest improvements or new features.
- Submit changes through pull requests.

Please keep contributions relevant to the project's goals and avoid introducing unrelated changes.

## License

See the [LICENSE](https://github.com/4er2/OpenInstance/blob/main/LICENSE) file for licensing information.
