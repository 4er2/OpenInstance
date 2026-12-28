![OpenInstance](https://github.com/4er2/OpenInstance/blob/main/OpenInstance.png)

# OpenInstance

OpenInstance is a Roblox instance serializer designed to save game content and export it into Roblox XML files (`.rbxlx`)

It supports full game serialization, script extraction, and model serialization, with additional handling for properties, references, asset IDs, tags, binary data, and script decompilation

The project is built to handle large instance hierarchies while keeping the serialization process organized and configurable

## Features

- Full game serialization
- Individual instance and model serialization
- Script extraction with optional decompilation
- Roblox XML output (`.rbxlx`)
- Property serialization using Roblox API information
- ReflectionService property support
- Hidden property reading when supported by the executor
- Asset URI extraction
- Binary property serialization
- Instance reference preservation
- CollectionService tag support
- Optional attribute serialization
- Automatic player character filtering
- Optional CoreScript filtering
- Streaming output for large files
- Progress display and logging
- Configurable serialization depth
- Optional clipboard support
- Automatic API dump caching

## Requirements

OpenInstance requires an executor with file system support

The following functions are used when available

| Function | Purpose |
|---|---|
| `writefile` | Writes serialized output |
| `appendfile` | Streams large output files |
| `readfile` | Reads cached API information |
| `makefolder` | Creates the output directory |
| `isfolder` | Checks whether the output directory exists |
| `isfile` | Checks whether cached files exist |
| `delfile` | Handles existing files when overwrite protection is disabled |
| `setclipboard` | Clipboard support |
| `getproperties` | Retrieves instance properties |
| `gethiddenproperty` | Reads hidden properties |
| `decompile` | Decompiles supported scripts |
| `getscriptbytecode` | Retrieves script bytecode |
| `gethui` | Provides a GUI parent |
| `protectgui` | Protects the status interface |

`writefile` is required unless a custom callback is provided

Some features depend on executor-specific functions and may be unavailable in certain environments

## Installation

1. Download the OpenInstance source
2. Execute the script in your supported environment
3. The serializer will initialize its required services
4. By default, the script automatically starts a full game save

The default output folder is `LXSerializer`

## Usage

OpenInstance exposes its library through the global environment

```lua
local Fish = getgenv().Fish
```

### Save an entire game

```lua
local Fish = getgenv().Fish

Fish.SavePlace("MyPlace")
```

### Save a specific instance

```lua
local Fish = getgenv().Fish

Fish.SaveInstance(workspace, "Workspace")
```

### Save scripts

```lua
local Fish = getgenv().Fish

Fish.SaveScripts(game, "Scripts")
```

This uses script mode and enables decompilation

### Save models

```lua
local Fish = getgenv().Fish

Fish.SaveModels(workspace, "Models")
```

This uses model mode and disables decompilation

## Serialization Modes

OpenInstance provides three serialization modes

| Mode | Description |
|---|---|
| `full` | Serializes supported instances and their properties |
| `scripts` | Extracts Script, LocalScript, and ModuleScript instances |
| `models` | Serializes non-script instances |

The default mode is `full`

## Configuration

Configuration can be supplied through `getgenv().LX_CONFIG` before executing the script

```lua
getgenv().LX_CONFIG = {
    AutoRun = false,
    Mode = "full",
    Decompile = true,
    Depth = 100,
    OUT = "OpenInstance"
}
```

### Available Options

| Option | Default | Description |
|---|---|---|
| `Decompile` | `true` | Attempts to decompile supported scripts |
| `MaxThreads` | `6` | Maximum decompilation thread setting |
| `DecompileTimeout` | `10` | Decompilation timeout |
| `SaveBytecode` | `false` | Controls bytecode saving |
| `RemovePlayerCharacters` | `true` | Removes player characters from the save |
| `IncludeBackpack` | `true` | Includes backpack tools |
| `IgnoreDefaultProps` | `true` | Skips properties matching their defaults |
| `IgnoreNotArchivable` | `true` | Skips instances that are not archivable |
| `UseGetProperties` | `true` | Uses the executor property retrieval function |
| `FetchDocs` | `true` | Fetches Roblox API information |
| `APIProperties` | `true` | Enables API property support |
| `UseReflectionService` | `true` | Uses ReflectionService when available |
| `Mode` | `"full"` | Selects the serialization mode |
| `Clipboard` | `false` | Enables clipboard output |
| `AvoidFileOverwrite` | `true` | Prevents automatic deletion of existing files |
| `KillAllScripts` | `false` | Disables scripts before serialization |
| `Anonymous` | `false` | Enables anonymous output settings |
| `EmitTags` | `true` | Includes CollectionService tags |
| `EmitAttributes` | `false` | Includes instance attributes |
| `StripCharacters` | `true` | Filters character models |
| `StripCoreScripts` | `true` | Filters recognized CoreScripts |
| `Depth` | `100` | Maximum hierarchy traversal depth |
| `Notify` | `true` | Enables notifications |
| `ShowStatus` | `true` | Displays serialization progress |
| `ReadMe` | `true` | Enables generated readme information |
| `StreamToFile` | `true` | Writes output in chunks |
| `StreamChunk` | `4194304` | Streaming chunk size in bytes |
| `LogToFile` | `true` | Enables file logging |
| `AutoRun` | `true` | Automatically starts a game save |
| `OUT` | `"LXSerializer"` | Output directory |

## Output

Serialized files are saved in the configured output directory

The default output format is Roblox XML (`.rbxlx`)

When streaming is enabled, the serializer writes the output in chunks rather than keeping the entire serialized result in memory

The serializer can also generate supporting readme information and log files depending on the selected configuration

## Limitations

Not every Roblox property can be accessed or serialized in every environment

Script decompilation depends on executor support and cannot guarantee recovery of every script

Server-side script source is generally unavailable to clients, so server scripts may be saved without their original source

Hidden properties, API information, and certain binary properties also depend on the available executor functions and Roblox environment

The final result may differ depending on executor capabilities and the contents of the game being serialized

## Contributing

Contributions, bug reports, and suggestions are welcome

If you find an issue or have an improvement in mind, feel free to open an issue or submit a pull request

Please preserve the original project credits when modifying or redistributing the source

## Credits

OpenInstance is based on the original serializer source by Garfield Cat Presents

Credit to the original project and its contributors for the work that made this release possible

---

**OpenInstance** · Serializer Suite in LuaU
