# jeroFoodDrink1x1

Server mod for SPT (Single Player Tarkov) that resizes food and drink items to `1x1`.

## Requirements

- SPT 5.0.x (EFT `1.3.5.1`)

## Installation

1. Build the project or download the latest release (`v3.0.0`)
2. Copy `jeroFoodDrink1x1.dll` and the `config/` folder to `SPT_Runtime/user/mods/jero-jeroFoodDrink1x1/` in your SPT folder
3. Start the SPT server

## Configuration

- `config/config.json`: list of `TargetParentIds` to resize (defaults to Drink `5448e8d64bdc2dce718b4568` and Food `5448e8d04bdc2ddf718b4569`)
- `config/exclude.json`: list of `ExcludeItemIds` that should keep their original size

Items larger than `1x1` matching `TargetParentIds` (and not listed in `ExcludeItemIds`) are resized to `1x1` on server startup (`OnLoadOrder.PostLoad + 10`).

## Build

Requires the [.NET 10 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0).

```powershell
dotnet build -c Release
```

Output: `bin/Release/jeroFoodDrink1x1/`.

## License

MIT

## Author

jero
