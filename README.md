# SheraBoard

SheraBoard 是一款 Windows 本地剪贴板历史工具。复制过的文字、链接、代码、图片和文件，都可以搜索、预览、固定，并一键放回系统剪贴板。

![SheraBoard 界面概览](docs/images/sheraboard-overview.png)

## 下载

正式版本在 [GitHub Releases](https://github.com/silver-zzZ/SheraBoard/releases/latest) 下载。

- 普通用户推荐从 Releases 下载带 exe 的发布包。
- 推荐下载：`SheraBoard-*-win-x64-standalone.zip`，解压后运行 `SheraBoard.exe`。
- 单文件版：`SheraBoard-*-win-x64-standalone.exe`，内置 .NET 运行时，下载后直接运行。
- 小体积版：`SheraBoard-*-win-x64-framework-dependent.zip`，需要先安装 [.NET 8 Windows Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/8.0)。

### 校验下载包（可选）

如果该版本提供 `SHA256SUMS.txt`，可以在运行程序前核对下载文件。在下载目录打开 PowerShell，把下面的文件名替换为实际下载的文件名：

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\你的发布包文件名.zip"
```

把输出的 `Hash` 和同版本 `SHA256SUMS.txt` 中**同名文件**的值比较。若不同，先不要运行，回到该版本的 Releases 页面重新下载。单文件 `.exe` 也可用同一方法校验。

## 能做什么

- 自动记录文字、富文本、图片、文件/文件夹复制列表。
- 使用 `Win+V` 打开 SheraBoard 主窗口，快速找回刚才复制过的内容。
- 支持关键词搜索、日期筛选、类型筛选、来源应用筛选。
- 支持链接、代码、图片、文件等常用内容快速过滤。
- 鼠标悬停即可预览完整文字、文件列表和图片内容。
- 支持固定常用记录，双击或右键恢复到系统剪贴板。
- 支持开机启动、复制后隐藏窗口、忽略指定进程、容量上限和本机数据位置设置。
- 历史记录默认保存在本机。剪贴板载荷使用 Windows 用户级加密；用于搜索和展示的预览文字和元数据保存在本地 SQLite 中，详见[数据存储说明](docs/DATA_STORAGE.md)。

## 界面预览

### 主窗口

搜索、筛选、固定、删除和恢复都在主窗口完成。

![SheraBoard 主窗口](docs/images/sheraboard-main.png)

### 悬停预览

鼠标放到记录上，右侧会显示完整内容。不用先恢复到剪贴板，也不用打开额外窗口。

![文字预览](docs/images/sheraboard-preview-text.png)

![文件预览](docs/images/sheraboard-preview-files.png)

![图片预览](docs/images/sheraboard-preview-image.png)

### 设置

开机启动、备用快捷键、容量上限、忽略进程和数据位置都在设置页里。

![SheraBoard 设置](docs/images/sheraboard-settings.png)

## 使用

1. 从 [Releases](https://github.com/silver-zzZ/SheraBoard/releases/latest) 下载发布包。
2. 解压发布包。
3. 运行 `SheraBoard.exe`。
4. 使用 `Win+V` 打开 SheraBoard 主窗口，或从托盘图标打开主窗口。
5. 在设置页调整开机启动、保留空间、忽略进程和存储位置。

注意：SheraBoard 运行时会接管 `Win+V`，因此 Windows 原生剪贴板历史面板不会响应这个快捷键。设置页里的备用快捷键默认是 `Ctrl+Alt+V`，可作为额外打开方式。

默认数据目录：

```text
%LOCALAPPDATA%\SheraBoard
```

更多使用细节见 [docs/USAGE.md](docs/USAGE.md)，数据路径和开机启动规则见 [docs/DATA_STORAGE.md](docs/DATA_STORAGE.md)。

### 第一次运行：验证能否找回一条记录

1. 确认系统托盘里有 SheraBoard 图标，再从记事本复制一段无敏感信息的测试文字。
2. 按 `Win+V` 打开历史列表，搜索刚复制的文字并双击该记录。
3. 回到记事本按 `Ctrl+V`，确认粘贴的是刚才的文字。

若 `Win+V` 没打开 SheraBoard，先从托盘打开主窗口，再尝试设置里显示的备用快捷键。若能打开但看不到新记录，检查是否暂停了捕获、是否设置了类型或来源筛选，以及复制文字的应用是否在忽略列表里。

## 开发

开发环境要求：

- Windows 10/11
- Visual Studio 2022
- Visual Studio 安装“.NET 桌面开发”工作负载
- .NET 8 SDK

技术栈：.NET 8 + WPF。

```powershell
dotnet restore SheraBoard.sln
dotnet build SheraBoard.sln
dotnet test SheraBoard.sln
dotnet run --project src/SheraBoard.App/SheraBoard.App.csproj
```

## 贡献

欢迎提交 issue 和 pull request。提交前请至少运行：

```powershell
dotnet test SheraBoard.sln
```

维护者发布流程见 [docs/RELEASING.md](docs/RELEASING.md)。

## 许可证

SheraBoard 使用 MIT License，见 [LICENSE](LICENSE)。
