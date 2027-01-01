# KK_VNGEQuitFix

[English](README.md) | 简体中文

一个小巧的 BepInEx 插件，用于修复 **CharaStudio 关闭窗口时卡死**的问题，同时**完整保留 VNGE**。

## 功能

- 修复"关游戏卡住、只能结束进程"的问题
- VNGE / Unity Console 保持启用，游戏内功能不受影响
- 只接管退出流程，不改变游戏内行为

## 为什么会卡死？

VNGE 的控制台宿主（`Unity.Console.BepInEx.dll`）通过 `UC.UnityConsole.Abort()` 结束 IronPython REPL 线程。在当前这套 Unity/Mono 上，这个调用会先抛出 `System.DivideByZeroException`，导致退出按键没有注入、REPL 线程一直阻塞在 `ReadConsoleInput`，Mono 退出时便会永远等待它。

本插件会在 `ConsolePlugin.OnDisable` 之前介入：自己注入 `Ctrl+Z` + 回车，等待 REPL 线程退出（通常几毫秒内），然后跳过有 bug 的原始关停代码。

VNGE 控制台只有在**整行**等于 `Ctrl+Z` 时才把它当作 EOF，所以插件会写入**两组** `Ctrl+Z` + 回车：第一组结束正常的空提示行，第二组处理控制台里残留的半行输入。

## 安装

1. 从 [Releases](https://github.com/Magicgazer/KK_VNGEQuitFix/releases/latest) 下载 `KK_VNGEQuitFix.dll`。
2. 放进 `<GameDir>\BepInEx\plugins`。
3. 确认 `Unity.Console.BepInEx.dll`（VNGE 控制台）保持**启用**。
4. 启动游戏，正常使用 VNGE，关闭窗口即可正常退出。

## 验证

正常退出后，游戏目录下的 `output_log.txt` 里应包含：

```
[Info   :VNGE Quit Fix] hooked Unity.ConsoleK.BepInEx.ConsolePlugin::OnDisable
[Info   :VNGE Quit Fix] REPL thread exited in 0ms
```

## 卸载

删除 `<GameDir>\BepInEx\plugins\KK_VNGEQuitFix.dll`。

## 构建

需要 .NET SDK 和 NuGet 网络访问。

1. 将项目目录下的 `Directory.Build.props.template` 改名为 `Directory.Build.props`，并把 `GameDir` 的值改为你的游戏根目录。

2. 在项目目录执行：

   ```
   dotnet build -c Release
   ```

`Deploy` 目标会自动把 DLL 复制到 `<GameDir>\BepInEx\plugins`。

## 许可

MIT，详见 [LICENSE](LICENSE)。
