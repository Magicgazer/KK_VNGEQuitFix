# KK_VNGEQuitFix

English | [简体中文](README.zh-CN.md)

A small BepInEx plugin that fixes **CharaStudio hanging when you close the window** — without disabling VNGE.

## Features

- Fixes the "game freezes on exit, must be killed from Task Manager" issue
- Keeps VNGE / Unity Console fully working (no feature loss)
- Only touches the shutdown path; in-game behaviour is unchanged

## Why does it hang?

The VNGE console host (`Unity.Console.BepInEx.dll`) stops its IronPython REPL thread through `UC.UnityConsole.Abort()`. On this Unity/Mono build that call throws `System.DivideByZeroException` before it can inject the exit keys, so the REPL thread is never stopped and Mono waits for it forever when the game quits.

This plugin intercepts `ConsolePlugin.OnDisable`, injects `Ctrl+Z` + `Enter` itself, waits for the REPL thread to exit (normally within a few milliseconds) and then skips the broken shutdown code.

The console only treats a line as EOF when the **whole line** equals `Ctrl+Z`, so the plugin writes **two** `Ctrl+Z` + `Enter` pairs: the first ends the normal empty prompt, the second covers a half-typed line left in the console.

## Install

1. Download `KK_VNGEQuitFix.dll` from [Releases](https://github.com/Magicgazer/KK_VNGEQuitFix/releases/latest).
2. Copy it into `<GameDir>\BepInEx\plugins\`.
3. Make sure `Unity.Console.BepInEx.dll` (VNGE console) stays **enabled**.
4. Start the game, use VNGE as usual, and close the window — it exits normally.

## Verify

After a normal exit, `output_log.txt` in the game folder should contain:

```
[Info   :VNGE Quit Fix] hooked Unity.ConsoleK.BepInEx.ConsolePlugin::OnDisable
[Info   :VNGE Quit Fix] REPL thread exited in 0ms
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
