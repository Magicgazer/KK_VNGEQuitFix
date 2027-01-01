# KK_VNGEQuitFix

English | [简体中文](README.zh-CN.md)

A small BepInEx plugin that fixes **CharaStudio hanging when you close the window** — without disabling VNGE.

## Features

- Fixes the "game freezes on exit, must be killed from Task Manager" issue
- Does not affect VNGE's in-game features

## Why does it hang?

The VNGE console host (`Unity.Console.BepInEx.dll`) stops its IronPython REPL thread through `UC.UnityConsole.Abort()`. On this Unity/Mono build that call throws `System.DivideByZeroException` before it can inject the exit keys, so the REPL thread stays blocked in `ReadConsoleInput` and Mono waits for it forever when the game quits.

This plugin intercepts `ConsolePlugin.OnDisable`, injects `Ctrl+Z` + `Enter` itself, waits for the REPL thread to exit and then skips the broken shutdown code.

## Install

1. Download `KK_VNGEQuitFix.dll` from [Releases](https://github.com/Magicgazer/KK_VNGEQuitFix/releases/latest).
2. Copy it into `<GameDir>\BepInEx\plugins`.
3. Start the game, use VNGE as usual, and close the window — it exits normally.

## Verify

After a normal exit, `output_log.txt` in the game folder should contain:

```
[Info   :VNGE Quit Fix] hooked Unity.ConsoleK.BepInEx.ConsolePlugin::OnDisable
[Info   :VNGE Quit Fix] REPL thread exited
```

## Uninstall

Delete `<GameDir>\BepInEx\plugins\KK_VNGEQuitFix.dll`.

## Build

Requirements: .NET SDK and NuGet access.

1. Rename `Directory.Build.props.template` to `Directory.Build.props` in the project directory and set the value of `GameDir` to your game root.

2. Build in the project directory:

   ```
   dotnet build -c Release
   ```

The `Deploy` target automatically copies the DLL to `<GameDir>\BepInEx\plugins`.

## License

MIT — see [LICENSE](LICENSE).
