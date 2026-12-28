![OpenInstance](https://github.com/4er2/OpenInstance/blob/main/OpenInstance.png)

# OpenInstance

OpenInstance is a Roblox instance serializer written in Luau. It saves game instances to Roblox XML (`.rbxlx`) and supports full game saves, model saves, and script extraction.

## Features

- Full game serialization
- Instance and model serialization
- Script extraction and decompilation
- Roblox XML (`.rbxlx`) output
- Roblox API property support
- ReflectionService support
- Hidden property reading
- Asset URI extraction
- Binary property serialization
- Instance reference preservation
- CollectionService tags
- Attribute serialization
- Player character filtering
- CoreScript filtering
- File streaming
- Serialization progress and logging
- Configurable hierarchy depth
- Clipboard support
- API dump caching

## Requirements

OpenInstance requires an executor with file system support.

| Function | Purpose |
|---|---|
| `writefile` | Writes output files |
| `appendfile` | Appends streamed output |
| `readfile` | Reads cached API information |
| `makefolder` | Creates output folders |
| `isfolder` | Checks whether a folder exists |
| `isfile` | Checks whether a file exists |
| `delfile` | Deletes existing files |
| `setclipboard` | Copies output to the clipboard |
| `getproperties` | Retrieves instance properties |
| `gethiddenproperty` | Reads hidden properties |
| `decompile` | Decompiles scripts |
| `getscriptbytecode` | Retrieves script bytecode |
| `gethui` | Retrieves the executor GUI parent |
| `protectgui` | Protects the status interface |

`writefile` is required unless a custom output callback is supplied.

Some functions are optional. Features that depend on them will be unavailable if the executor does not support them.

## Installation

1. Download `Serializer.lua` from the repository.
2. Execute it in a supported environment.
3. OpenInstance initializes and starts a full game save by default.

The default output directory is `LXSerializer`.

## Usage

The serializer is exposed through `getgenv().Fish`.

```lua
local Fish = getgenv().Fish
```

### Save a game

```lua
local Fish = getgenv().Fish

Fish.SavePlace("MyPlace")
```

### Save an instance

```lua
local Fish = getgenv().Fish

Fish.SaveInstance(workspace, "Workspace")
```

### Save scripts

```lua
local Fish = getgenv().Fish

Fish.SaveScripts(game, "Scripts")
```

Uses script mode with decompilation enabled.

### Save models

```lua
local Fish = getgenv().Fish

Fish.SaveModels(workspace, "Models")
```

Uses model mode with decompilation disabled.

## Serialization modes

| Mode | Description |
|---|---|
| `full` | Saves supported instances and their properties |
| `scripts` | Extracts Script, LocalScript, and ModuleScript instances |
| `models` | Saves non-script instances |

The default mode is `full`.

## Configuration

Configuration is supplied through `getgenv().LX_CONFIG` before execution.

```lua
getgenv().LX_CONFIG = {
    AutoRun = false,
    Mode = "full",
    Decompile = true,
    Depth = 100,
    OUT = "OpenInstance"
}
```

### Configuration options

| Option | Default | Description |
|---|---|---|
| `Decompile` | `true` | Decompiles supported scripts |
| `MaxThreads` | `6` | Maximum decompilation threads |
| `DecompileTimeout` | `10` | Decompilation timeout |
| `SaveBytecode` | `false` | Saves script bytecode |
| `RemovePlayerCharacters` | `true` | Removes player characters |
| `IncludeBackpack` | `true` | Includes backpack tools |
| `IgnoreDefaultProps` | `true` | Skips properties matching their defaults |
| `IgnoreNotArchivable` | `true` | Skips non-archivable instances |
| `UseGetProperties` | `true` | Uses `getproperties` |
| `FetchDocs` | `true` | Fetches Roblox API information |
| `APIProperties` | `true` | Enables API property support |
| `UseReflectionService` | `true` | Uses ReflectionService |
| `Mode` | `"full"` | Serialization mode |
| `Clipboard` | `false` | Enables clipboard output |
| `AvoidFileOverwrite` | `true` | Prevents overwriting existing files |
| `KillAllScripts` | `false` | Disables scripts before serialization |
| `Anonymous` | `false` | Enables anonymous output |
| `EmitTags` | `true` | Includes CollectionService tags |
| `EmitAttributes` | `false` | Includes instance attributes |
| `StripCharacters` | `true` | Filters character models |
| `StripCoreScripts` | `true` | Filters recognized CoreScripts |
| `Depth` | `100` | Maximum hierarchy depth |
| `Notify` | `true` | Enables notifications |
| `ShowStatus` | `true` | Displays serialization progress |
| `ReadMe` | `true` | Generates readme information |
| `StreamToFile` | `true` | Writes output in chunks |
| `StreamChunk` | `4194304` | Chunk size in bytes |
| `LogToFile` | `true` | Enables file logging |
| `AutoRun` | `true` | Starts a save automatically |
| `OUT` | `"LXSerializer"` | Output directory |

## Output

Files are written to the directory specified by `OUT`.

The default format is `.rbxlx`.

When `StreamToFile` is enabled, output is written in chunks using `StreamChunk`. Logging and generated readme information are controlled by their respective configuration options.

## Limitations

- Some Roblox properties cannot be accessed in every executor.
- Script decompilation depends on executor support.
- Server-side script source is generally unavailable to clients.
- Hidden properties require the appropriate executor functions.
- Binary property support depends on the available APIs.

## Credits

Based on the original serializer by Garfield Cat Presents.

