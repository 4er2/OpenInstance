![OpenInstance](https://github.com/4er2/OpenInstance/blob/main/OpenInstance.png)

# OpenInstance

OpenInstance is a Roblox instance serializer designed to make saving and recreating instances easier for developers.

The project focuses on providing a simple interface for serializing instance data, allowing it to be stored and reused when needed.

## Overview

Serializing Roblox instances can involve handling a large amount of instance data and properties. OpenInstance aims to simplify that process through a single, accessible API.

The project is intended to be useful for developers working with Roblox instances, whether they're preserving objects, transferring data, or building tools that rely on serialized instances.

## Usage

OpenInstance exposes its main functionality through `getgenv().Save`.

```lua
local Save = getgenv().Save

Save(workspace)
```

You can also call it directly:

```lua
getgenv().Save(workspace)
```

## API

### `getgenv().Save(instance)`

The main entry point for OpenInstance.

| Parameter | Description |
|---|---|
| `instance` | The instance to pass to the serializer. |

The exact return format and additional arguments will be documented as the implementation develops.

## Development

OpenInstance is currently in development. Its implementation, API, and available functionality may change as the project progresses.

Documentation will be updated alongside development to reflect changes and additions.

## Contributing

Contributions and suggestions are welcome.

If you find an issue or have an idea for improving OpenInstance, feel free to open an issue or submit a pull request.

When contributing, try to keep changes focused on the project and include a description of what was changed.

## License

See the [LICENSE](https://github.com/4er2/OpenInstance/blob/main/LICENSE) file for licensing information.
