# NetStatusSharp

[中文说明](README.md)

NetStatusSharp is a lightweight Windows network connection monitor for inspecting and filtering local IPv4 and IPv6 TCP and UDP connections by process.

![NetStatusSharp light interface](docs/screenshot.png)

## Features

- View process name, PID, address family, local endpoint, remote endpoint, and TCP state
- Filter by process name, PID, local port, remote port, protocol, IP version, and TCP state
- IPv6 endpoints are shown as `[address]:port`, and the IP column distinguishes IPv4 from IPv6
- Light, high-DPI WPF interface with row virtualization, column sorting, and multi-row copy
- Column headers show ascending and descending sort indicators, and columns can be resized by dragging
- Column widths are remembered and restored on the next launch (`%APPDATA%\NetStatusSharp\layout.json`)
- Asynchronous, cancellable refreshes that keep the interface responsive
- The refresh button turns into "stop" in place while a scan runs, so the header area never flickers
- Resolve each PID only once per refresh and filter connections before loading process metadata
- Optional five-second automatic refresh with result count, duration, and update time

## Keyboard shortcuts

- `F5`: refresh
- `Enter`: apply text-box filters
- `Esc`: cancel the active refresh
- `Ctrl+L`: clear filters
- `Ctrl+C`: copy selected connections

## Solution layout

- `NetStatusSharp/`: .NET 8 WPF application, MVVM, theme, and connection query service
- `NetStatusAPI/`: wrapper for the native Windows TCP and UDP connection tables
- `NetStatusSharp.sln`: Visual Studio solution

## Technical details

- Target framework: `.NET 8 (net8.0-windows)`
- UI: `WPF`
- Native APIs: `GetExtendedTcpTable` and `GetExtendedUdpTable`, including `AF_INET6`
- Current connection scope: IPv4 and IPv6
- Platform: Windows 10 or later

## Build and run

Use Visual Studio 2022 with the .NET desktop development workload or the .NET 8 SDK.

```powershell
dotnet build .\NetStatusSharp.sln -c Release
dotnet run --project .\NetStatusSharp\NetStatusSharp.csproj -c Release
```

The regular build requires the .NET 8 Desktop Runtime. To create a self-contained single-file build:

```powershell
dotnet publish .\NetStatusSharp\NetStatusSharp.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true
```

The GitHub Release workflow automatically creates a self-contained `win-x64` archive.

## License

This project is licensed under the [Selective Freedom License (SFL) v2.0](https://github.com/bighamx/MIT-NoHuawei). See the [LICENSE](LICENSE) file.

<!-- sfl-2.0-license -->
## License / 许可证

Original work owned by this project's copyright holders is licensed under [Selective Freedom License (SFL) v2.0](LICENSE). Third-party code, assets, dependencies, and submodules retain their respective licenses and notices.

本项目版权所有者拥有并有权授权的原创内容采用 SFL v2.0；第三方代码、素材、依赖及子模块继续遵循各自许可证与版权声明。

SFL v2.0 excludes Huawei and Anthropic as defined in LICENSE and requires downstream preservation of those exclusions. Combining MITNC-1.0 material requires retaining its license and notices as well (Section 4.4). Earlier copies keep their original grants.

SFL v2.0 排除 LICENSE 定义的华为与 Anthropic，并要求下游保留排除条款。与 MITNC-1.0 材料组合时，还须保留其许可证和声明（第 4.4 节）；旧副本此前已获授的许可不受影响。
