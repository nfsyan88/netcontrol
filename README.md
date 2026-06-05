# NetControl

NetControl 是一个面向 Windows 的 EXE 联网控制工具。

它会为 `.exe` 文件添加资源管理器右键菜单，让你可以直接对指定程序执行 `禁止联网` 或 `恢复联网`，不需要手动打开 Windows 防火墙逐条配置。

## 功能特点

- 为 `.exe` 文件添加资源管理器右键菜单
- 一键禁止指定程序联网
- 一键恢复指定程序联网
- 基于 Windows 防火墙规则实现，不依赖常驻后台服务
- 提供操作记录窗口，查看历史状态与记录文件位置
- 仅在安装菜单、卸载菜单、切换联网状态时请求管理员权限
- 右键菜单状态图标使用 Windows 标准对话框图标

## 工作原理

NetControl 会为目标程序创建或删除它自己管理的 Windows 防火墙规则。

- 选择 `禁止联网` 时，会为该程序创建入站和出站阻止规则
- 选择 `恢复联网` 时，会删除 NetControl 为该程序创建的规则
- 每次操作都会写入本地记录，便于后续查看

## 项目结构

- `NetControlApp`
  WinForms 主程序，负责安装/卸载右键菜单、发起提权操作、显示操作记录。

- `NetControlShellExtension`
  资源管理器右键菜单扩展，负责为 `.exe` 文件提供菜单入口。

- `NetControl.Core`
  核心逻辑层，负责防火墙规则管理、记录存储、路径处理和注册表辅助逻辑。

## 运行环境

- Windows 10 / Windows 11
- .NET Framework 4.8
- 推荐使用 Visual Studio 2022 构建
- 如需本地编译，建议安装 .NET Framework 4.8 Developer Pack / Targeting Pack

## 构建方式

使用 Visual Studio 打开 `NetControl.sln`，选择 `Debug` 或 `Release` 进行构建。

本项目使用经典 `.csproj` + `.NET Framework 4.8` 方案，完整 Visual Studio 环境会比精简命令行环境更稳妥。

## 使用方式

1. 运行 `NetControlApp`
2. 点击 `安装菜单`
3. 在资源管理器中右键任意 `.exe` 文件
4. 选择 `禁止联网` 或 `恢复联网`
5. 在主程序中打开 `操作记录` 查看历史操作

## 操作记录

操作记录默认保存在：

`%LocalAppData%\NetControl\operation-records.json`

记录内容包括：

- 程序路径
- 程序文件名
- 当前操作结果
- 操作来源
- 操作时间

## 注意事项

- 本工具仅面向 `.exe` 文件
- 仅管理 NetControl 自己创建的防火墙规则
- 不负责修改第三方防火墙软件的策略
- 适合本地 Windows 桌面环境使用



`A Windows EXE network control tool that adds an Explorer context menu to block or restore internet access for specific programs.`

#
